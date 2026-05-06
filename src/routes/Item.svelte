<script lang="ts">
	import { draggable, droppable, type DragDropState } from '@thisux/sveltednd';

	type Item = {
		id: string;
		label: string;
	};

	let {
		item,
		index,
		pageId,
		onDrop
	}: {
		item: Item;
		index: number;
		pageId: string;
		onDrop: (state: DragDropState<Item>) => void;
	} = $props();
</script>

<div
	use:droppable={{
		container: `${pageId}:${index}`,
		callbacks: { onDrop }
	}}
>
	<div
		class="item"
		use:draggable={{
			container: `${pageId}:${index}`,
			dragData: item
		}}
	>
		{item.label}
	</div>
</div>

<style>
	.item {
		margin-bottom: 8px;
		padding: 12px;
		border: 1px solid black;
		cursor: move;
	}

	:global(.dragging) {
		opacity: 0.5;
	}

	:global(.drag-over) {
		outline: 1px dashed red;
	}
</style>
