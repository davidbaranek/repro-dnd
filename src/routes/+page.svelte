<script lang="ts">
	import Page from './Page.svelte';

	type Item = {
		id: string;
		label: string;
	};

	type Page = {
		id: string;
		label: string;
		items: Item[];
	};

	let pages = $state<Page[]>([
		{
			id: 'page-a',
			label: 'Page A',
			items: [
				{ id: 'a-1', label: 'A 1' },
				{ id: 'a-2', label: 'A 2' },
				{ id: 'a-3', label: 'A 3' }
			]
		},
		{
			id: 'page-b',
			label: 'Page B',
			items: [{ id: 'b-1', label: 'B 1' }]
		},
		{
			id: 'page-c',
			label: 'Page C',
			items: []
		}
	]);

	function moveItem(item: Item, targetPageId: string, targetIndex: number) {
		const sourcePage = pages.find((page) => page.items.some(({ id }) => id === item.id))!;
		const targetPage = pages.find(({ id }) => id === targetPageId)!;

		sourcePage.items = sourcePage.items.filter(({ id }) => id !== item.id);
		targetPage.items = [
			...targetPage.items.slice(0, targetIndex),
			item,
			...targetPage.items.slice(targetIndex)
		];

		pages = [...pages];
	}
</script>

<div class="board">
	{#each pages as page (page.id)}
		<Page {page} {moveItem} />
	{/each}
</div>

<style>
	:global(body) {
		margin: 0;
		font-family: system-ui, sans-serif;
	}

	.board {
		display: flex;
		gap: 16px;
		padding: 16px;
	}
</style>
