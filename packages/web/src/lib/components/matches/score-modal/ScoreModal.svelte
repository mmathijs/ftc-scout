<script lang="ts" module>
    type OpenMap = Writable<Record<string, boolean>>;
    export const SM_OPEN_SECTIONS = {} as Record<Season, OpenMap>;
    for (let season of ALL_SEASONS) {
        SM_OPEN_SECTIONS[season] = writable({});
    }
</script>

<script lang="ts">
    import type { FullMatchFragment } from "../../../graphql/generated/graphql-operations";
    import Modal from "../../Modal.svelte";
    import type { RemoteScoresTy, TradScoresTy } from "../MatchScore.svelte";
    import RemoteScores from "./RemoteScores.svelte";
    import TradScores from "./TradScores.svelte";
    import EpaPredictionSection from "./EpaPredictionSection.svelte";
    import { writable, type Writable } from "svelte/store";
    import { ALL_SEASONS, type Season } from "@ftc-scout/common";

    interface Props {
        shown?: boolean;
        match?: FullMatchFragment | null;
        onclose?: (() => void) | undefined;
    }

    let { shown = $bindable(false), match = null, onclose }: Props = $props();

    let scores = $derived(match?.scores);
    let matchDescription = $derived(match?.description);
    let level = $derived(match?.tournamentLevel);

    let trad = $derived(scores != null && "red" in scores ? (scores as TradScoresTy) : null);
    let remote = $derived(scores != null && !("red" in scores) ? (scores as RemoteScoresTy) : null);
</script>

{#if match && matchDescription && (scores || match.epaPrediction)}
    <Modal
        bind:shown
        titleText="Match {match.description}"
        close={() => {
            shown = false;
            onclose?.();
        }}
    >
        <div class="content">
            {#if trad}
                <TradScores scores={trad} {matchDescription} teams={match.teams} {level} />

                {#if match.epaPrediction}
                    <EpaPredictionSection
                        epaPrediction={match.epaPrediction}
                        actualRed={trad.red.totalPoints}
                        actualBlue={trad.blue.totalPoints}
                    />
                {/if}
            {:else if remote}
                <RemoteScores
                    scores={remote}
                    {matchDescription}
                    teams={match.teams}
                    teamNumber={match.teams[0].teamNumber}
                />
            {:else if match.epaPrediction}
                <EpaPredictionSection epaPrediction={match.epaPrediction} />
            {/if}
        </div>
    </Modal>
{/if}

<style>
    .content {
        width: 540px;
        max-width: 100%;
        margin: 0 auto;
    }
</style>
