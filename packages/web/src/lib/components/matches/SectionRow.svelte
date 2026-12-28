<script lang="ts">
    import { getContext } from "svelte";
    import { readable, type Readable } from "svelte/store";
    import { SHOW_EVENT_HAS_VIDEOS } from "./MatchTable.svelte";

    interface Props {
        name: string;
        id: string;
    }

    let { name, id }: Props = $props();

    const hasVideos =
        getContext<Readable<boolean> | undefined>(SHOW_EVENT_HAS_VIDEOS) ?? readable(false);
    let eventHasVideos = $derived($hasVideos);
</script>

<tr class={{ eventHasVideos }}>
    <td></td>
    <td class="red"></td>
    <td class="blue"></td>
    <th class="name" {id}> <span>{name}</span> </th>
</tr>

<style>
    tr {
        display: grid;
        grid-template-columns: 10.75em 1fr 1fr;
        height: calc(var(--xl-gap) * 1.5);
    }

    tr.eventHasVideos {
        grid-template-columns: calc(2.4rem + 10.75em) 1fr 1fr;
    }

    @media (max-width: 1000px) {
        tr {
            grid-template-columns: 9.75em 1fr 1fr;
        }

        tr.eventHasVideos {
            grid-template-columns: calc(1.8rem + 9.75em) 1fr 1fr;
        }
    }

    td,
    th {
        display: block;
    }

    .red {
        background: var(--red-team-bg-color);
        grid-row: 1 / 1;
        grid-column: 2 / 3;
    }
    .blue {
        background: var(--blue-team-bg-color);
        grid-row: 1 / 1;
        grid-column: 3 / 4;
    }
    .name {
        font-weight: normal;
        display: flex;
        align-items: center;
        justify-content: center;

        grid-row: 1 / 1;
        grid-column: 2 / 4;
    }
    .name span {
        background: var(--fg-color);
        padding: var(--sm-pad);
        border-radius: 8px;
    }
</style>
