<script lang="ts">
    import { droppable, type DragDropState } from "@thisux/sveltednd";
    import ItemComponent from "./Item.svelte";

    type Item = {
        id: string;
        label: string;
    };

    type Page = {
        id: string;
        label: string;
        items: Item[];
    };

    let {
        page,
        moveItem,
    }: {
        page: Page;
        moveItem: (item: Item, pageId: string, index: number) => void;
    } = $props();

    function handleDrop(state: DragDropState<Item>) {
        const [pageId, index] = state.targetContainer!.split(":");
        moveItem(state.draggedItem!, pageId, parseInt(index));
    }
</script>

<section>
    <h2>{page.label}</h2>

    {#each page.items as item, index (item.id)}
        <ItemComponent {item} {index} pageId={page.id} onDrop={handleDrop} />
    {:else}
        <div
            class="empty"
            use:droppable={{
                container: `${page.id}:0`,
                callbacks: { onDrop: handleDrop },
            }}
        >
            empty
        </div>
    {/each}
</section>

<style>
    section {
        width: 220px;
        min-height: 240px;
        padding: 8px;
        border: 1px solid black;
    }

    h2 {
        margin: 0 0 8px;
        font-size: 16px;
    }

    .empty {
        display: grid;
        height: 80px;
        place-items: center;
        border: 1px dashed black;
    }
</style>
