<script lang="ts" module>
    export const SHOW_MATCH_SCORE = {};
    export type ShowMatchFn = (match: FullMatchFragment) => void;
    export const SHOW_MATCH_VIDEO = {};
    export type ShowMatchVideoFn = (match: FullMatchFragment) => void;
    export const SHOW_EVENT_HAS_VIDEOS = {};

    const BREAK_THRESHOLD_MS = 15 * 60 * 1000;

    export function getDelayForMatches(
        sortedSection: {
            id: number;
            scores?: any;
            actualStartTime?: string;
            scheduledStartTime?: string;
        }[]
    ): Map<number, number> {
        const result = new Map<number, number>();

        let lastPlayedIdx = -1;
        let delayMs = 0;
        for (let i = sortedSection.length - 1; i >= 0; i--) {
            const m = sortedSection[i];
            if (m.scores && m.actualStartTime && m.scheduledStartTime) {
                lastPlayedIdx = i;
                delayMs =
                    new Date(m.actualStartTime).getTime() -
                    new Date(m.scheduledStartTime).getTime();
                break;
            }
        }
        if (lastPlayedIdx === -1) return result;

        for (let i = lastPlayedIdx + 1; i < sortedSection.length; i++) {
            const prev = sortedSection[i - 1];
            const curr = sortedSection[i];
            if (curr.scheduledStartTime && prev.scheduledStartTime) {
                const gap =
                    new Date(curr.scheduledStartTime).getTime() -
                    new Date(prev.scheduledStartTime).getTime();
                if (gap > BREAK_THRESHOLD_MS) break;
            }
            if (!curr.scores) result.set(curr.id, delayMs);
        }

        return result;
    }
</script>

<script lang="ts">
    import { groupBy } from "@ftc-scout/common";
    import {
        TournamentLevel,
        type FullMatchFragment,
    } from "../../graphql/generated/graphql-operations";
    import { matchSorter } from "../../util/sorters";
    import RemoteMatchTableHeader from "./RemoteMatchTableHeader.svelte";
    import SectionRow from "./SectionRow.svelte";
    import TradMatchRow from "./TradMatchRow.svelte";
    import TradMatchTableHeader from "./TradMatchTableHeader.svelte";
    import RemoteMatches from "./RemoteMatches.svelte";
    import { page } from "$app/stores";
    import ScoreModal from "./score-modal/ScoreModal.svelte";
    import VideoModal from "./VideoModal.svelte";
    import { setContext, untrack } from "svelte";
    import { toStore } from "svelte/store";
    import { setTableId } from "./headers";
    import { queryParam } from "../../util/search-params/search-params";
    import { faHeart, faHeartBroken } from "@fortawesome/free-solid-svg-icons";
    import { faHeart as faHeartOutline } from "@fortawesome/free-regular-svg-icons";
    import Fa from "$lib/components/ui/Fa.svelte";

    interface Props {
        matches: FullMatchFragment[];
        event: {
            season: number;
            code: string;
            started: boolean;
            published: boolean;
            timezone: string;
            remote: boolean;
        };
        focusedTeam?: number | null;
        showNonPenaltyScores?: boolean;
        showHeartLegend?: boolean;
        overrideTeamCount?: number | null;
    }

    let {
        matches,
        event,
        focusedTeam = null,
        showNonPenaltyScores = false,
        showHeartLegend = true,
        overrideTeamCount = null,
    }: Props = $props();

    let timeZone = $derived(event.timezone);
    let remote = $derived(event.remote);
    let eventCode = $derived(event.code);
    let season = $derived(event.season);

    let quals = $derived(
        matches.filter((m) => m.tournamentLevel == TournamentLevel.Quals).sort(matchSorter)
    );
    let semis = $derived(matches.filter((m) => m.tournamentLevel == TournamentLevel.Semis));
    let finals = $derived(
        matches.filter((m) => m.tournamentLevel == TournamentLevel.Finals).sort(matchSorter)
    );
    let doubleElim = $derived(
        matches.filter((m) => m.tournamentLevel == TournamentLevel.DoubleElim)
    );
    let roundRobin = $derived(
        matches.filter((m) => m.tournamentLevel == TournamentLevel.RoundRobin)
    );
    let hasAnyVideos = $derived(matches.some((m) => ((m as any).videos ?? []).length > 0));

    let qualsDelays = $derived(getDelayForMatches(quals));
    let finalsDelays = $derived(getDelayForMatches(finals));
    let doubleElimDelays = $derived(getDelayForMatches(doubleElim));
    let semisDelays = $derived(getDelayForMatches(semis));
    let roundRobinDelays = $derived(getDelayForMatches(roundRobin));

    let activeDelayMs = $derived(
        (() => {
            for (const map of [
                qualsDelays,
                finalsDelays,
                doubleElimDelays,
                semisDelays,
                roundRobinDelays,
            ]) {
                if (map.size > 0) return map.values().next().value as number;
            }
            return null;
        })()
    );

    function formatDelay(ms: number): string {
        const mins = Math.round(Math.abs(ms) / 60000);
        if (mins === 0) return "On schedule";
        return ms > 0 ? `~${mins} min behind schedule` : `~${mins} min ahead of schedule`;
    }

    let showPredicted = $state(true);

    let hasPlayoffs = $derived(finals.length > 0 || semis.length > 0 || doubleElim.length > 0);

    let soloMatches = $derived(groupBy(matches, (m) => m.id - (m.id % 1000)));

    let anySurrogate = $derived(matches.some((m) => m.teams.some((t) => t.surrogate)));
    let anyDq = $derived(matches.some((m) => m.teams.some((t) => t.dq)));

    let teamCount = $derived(
        new Set(matches.flatMap((m) => m.teams.map((t) => t.teamNumber))).size
    );
    function allianceCountFromTeams(teamCount: number): number {
        if (teamCount <= 0) return 0;
        if (teamCount <= 10) return 2;
        if (teamCount <= 20) return 4;
        if (teamCount <= 40) return 6;
        if (teamCount <= 80) return 8;
        return 16;
    }
    let allianceCount = $derived(
        eventCode === "FPEEUR" ? 16 : allianceCountFromTeams(overrideTeamCount ?? teamCount)
    );

    //TODO MAKE THIS DYNAMIC SOMEHOW, the 1 is for team page, keep that
    let roundRobinAllianceCount = $derived(false ? 1 : 6);

    let modalShown = $state(false);
    let modalMatch: FullMatchFragment | null = $state(null);
    let videoModalShown = $state(false);
    let videoModalMatch: FullMatchFragment | null = $state(null);

    function show(match: FullMatchFragment) {
        modalMatch = match;
        $modalMatchId = [match.eventCode, match.id];
        modalShown = true;
    }

    function showVideo(match: FullMatchFragment) {
        videoModalMatch = match;
        videoModalShown = true;
    }

    setContext(SHOW_MATCH_SCORE, show);
    setContext(SHOW_MATCH_VIDEO, showVideo);
    setContext(
        SHOW_EVENT_HAS_VIDEOS,
        toStore(() => hasAnyVideos)
    );

    const tableId = setTableId(
        untrack(() => event.season),
        untrack(() => event.code)
    );

    let modalMatchId = queryParam<[string, number] | null>("scores", {
        encode: (m) => (m ? `${m[0]}-${m[1]}` : null),
        decode: (s) => {
            if (s == null) return null;
            let parts = s.split("-");
            return [parts[0], +parts[1]];
        },
        pushState: false,
    });
    // A link to a match's scores opens them once, when the page loads.
    untrack(() => {
        if ($modalMatchId?.[0] == event.code) {
            let m = matches.find((m) => $modalMatchId?.[1] == m.id);
            if (m) show(m);
        }
    });
</script>

<ScoreModal bind:shown={modalShown} match={modalMatch} onclose={() => ($modalMatchId = null)} />

<VideoModal bind:shown={videoModalShown} match={videoModalMatch} />

{#if activeDelayMs !== null && !remote}
    <div class="delay-bar">
        <div class={["delay-status", { late: activeDelayMs > 0, early: activeDelayMs < 0 }]}>
            <span class="delay-dot"></span>
            {formatDelay(activeDelayMs)}
        </div>
        <label class="predicted-toggle">
            <input type="checkbox" bind:checked={showPredicted} />
            Show predicted times
        </label>
    </div>
{/if}

<table class={{ remote }}>
    {#if remote}
        <RemoteMatchTableHeader />
    {:else}
        <TradMatchTableHeader />
    {/if}

    <tbody>
        {#if matches.some((m) => !!m.teams)}
            {#if event.remote}
                {#each Object.values(soloMatches).filter( (ms) => ms.some((m) => m.scores) ) as matches, i}
                    <RemoteMatches
                        {matches}
                        {eventCode}
                        {season}
                        {timeZone}
                        {focusedTeam}
                        zebraStripe={i % 2 == 1}
                    />
                {/each}
            {:else}
                {#if doubleElim.length}
                    <SectionRow name={"Playoffs"} id="{tableId}-playoffs" />
                {/if}
                {#each doubleElim as match, i}
                    <TradMatchRow
                        section="{tableId}-playoffs"
                        {match}
                        {eventCode}
                        {season}
                        {timeZone}
                        {focusedTeam}
                        zebraStripe={i % 2 == 1}
                        {allianceCount}
                        {showNonPenaltyScores}
                        delayMs={showPredicted ? (doubleElimDelays.get(match.id) ?? null) : null}
                    />
                {/each}
                {#if finals.length}
                    <SectionRow name={"Finals"} id="{tableId}-finals" />
                {/if}
                {#each finals as match, i}
                    <TradMatchRow
                        section="{tableId}-finals"
                        {match}
                        {eventCode}
                        {season}
                        {timeZone}
                        {focusedTeam}
                        zebraStripe={i % 2 == 1}
                        {showNonPenaltyScores}
                        delayMs={showPredicted ? (finalsDelays.get(match.id) ?? null) : null}
                    />
                {/each}
                {#if roundRobin.length}
                    <SectionRow name={"Round Robin"} id="{tableId}-round-robin" />
                {/if}
                <!--TODO Make teamcount alliance count or something-->
                {#each roundRobin as match, i}
                    <TradMatchRow
                        section="{tableId}-round-robin"
                        {match}
                        {eventCode}
                        {season}
                        {timeZone}
                        {focusedTeam}
                        allianceCount={roundRobinAllianceCount}
                        zebraStripe={i % 2 == 1}
                        {showNonPenaltyScores}
                        delayMs={showPredicted ? (roundRobinDelays.get(match.id) ?? null) : null}
                    />
                {/each}
                {#if semis.length}
                    <SectionRow name={"Semifinals"} id="{tableId}-semis" />
                {/if}
                {#each semis as match, i}
                    <TradMatchRow
                        section="{tableId}-semis"
                        {match}
                        {eventCode}
                        {season}
                        {timeZone}
                        {focusedTeam}
                        zebraStripe={i % 2 == 1}
                        {showNonPenaltyScores}
                        delayMs={showPredicted ? (semisDelays.get(match.id) ?? null) : null}
                    />
                {/each}
                {#if quals.length && hasPlayoffs}
                    <SectionRow name={"Qualification Matches"} id="{tableId}-quals" />
                {/if}
                {#key hasPlayoffs}
                    {#each quals as match, i}
                        <TradMatchRow
                            section={hasPlayoffs ? `${tableId}-quals` : null}
                            {match}
                            {eventCode}
                            {season}
                            {timeZone}
                            {focusedTeam}
                            zebraStripe={i % 2 == 1}
                            {showNonPenaltyScores}
                            delayMs={showPredicted ? (qualsDelays.get(match.id) ?? null) : null}
                        />
                    {/each}
                {/key}
            {/if}
        {:else if !event.started}
            <tr class="info">
                <td>This event has not yet begun.</td>
            </tr>
        {:else if event.published && $page.route.id?.startsWith("/teams")}
            <tr class="info">
                <td> This team did not play any matches at this event. </td>
            </tr>
        {:else}
            <tr class="info">
                <td> Matches have not yet been reported for this event. </td>
            </tr>
        {/if}
    </tbody>
</table>

{#if (anySurrogate || anyDq) && !event.remote}
    <div style:margin-top="var(--sm-gap)">
        {#if anySurrogate}
            <div>* Surrogate</div>
        {/if}
        {#if anyDq}
            <div style:text-decoration="line-through">Disqualified or No Show</div>
        {/if}
    </div>
{/if}

{#if showHeartLegend && doubleElim.length > 0}
    <div style:margin-top="var(--md-gap)" style="display: flex; gap: var(--vl-gap)">
        <div>
            <Fa icon={faHeart} style="color: var(--red-team-color)" />
            Elimination Remaining
        </div>
        <div>
            <Fa icon={faHeartBroken} style="color: var(--grayed-out-text-color)" />
            Lost This Match
        </div>
        <div>
            <Fa icon={faHeartOutline} style="color: var(--grayed-out-text-color)" />
            Lost Previous Match
        </div>
    </div>
{/if}

<style>
    table {
        display: block;

        border: 1px solid var(--sep-color);
        border-radius: 8px;
    }

    tbody {
        display: block;
    }

    table tbody :global(tr:last-child) {
        border-bottom-left-radius: 7px;
        border-bottom-right-radius: 7px;
    }

    table tbody :global(tr:last-child) :global(td:first-child) {
        border-bottom-left-radius: 7px;
    }

    table tbody :global(tr:last-child) :global(td:last-child) {
        border-bottom-right-radius: 7px;
    }

    .info {
        display: flex;
        align-items: center;
        justify-content: center;

        padding: var(--lg-pad);
    }

    .info td {
        display: block;
    }

    .delay-bar {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: var(--md-gap);
        padding: 0 var(--md-pad);
        margin-bottom: var(--sm-gap);
    }

    .delay-status {
        display: flex;
        align-items: center;
        gap: var(--sm-gap);
        font-weight: 600;
        color: var(--grayed-out-text-color);
    }

    .delay-status.late {
        color: #c87000;
    }

    .delay-status.early {
        color: #2e7d32;
    }

    :global(body.dark) .delay-status.late {
        color: #ffb74d;
    }

    :global(body.dark) .delay-status.early {
        color: #81c784;
    }

    .delay-dot {
        width: 8px;
        height: 8px;
        border-radius: 50%;
        background: currentColor;
        flex-shrink: 0;
    }

    .predicted-toggle {
        display: flex;
        align-items: center;
        gap: var(--sm-gap);
        cursor: pointer;
        color: var(--grayed-out-text-color);
        font-size: 0.9em;
        white-space: nowrap;
    }

    .predicted-toggle input {
        width: 1.2em;
        height: 1.2em;
        cursor: pointer;
    }
</style>
