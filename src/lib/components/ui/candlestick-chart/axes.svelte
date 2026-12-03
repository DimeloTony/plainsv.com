<svelte:options namespace="svg" />

<script lang="ts">
	import { useCompCtx } from "./ctx.svelte.js";
	const ctx = useCompCtx();
	const plotRight = $derived(ctx.marginLeft + ctx.plotWidth);
</script>

<!-- Gridlines only; the price and time axis views draw the labels and the axis lines. -->
{#if ctx.grid}
	<!-- Price gridlines at each price label. -->
	<g class="candlestickChartGrid">
		{#each ctx.priceTicks as tick (tick)}
			{@const y = ctx.priceToY(tick)}
			<line x1={ctx.marginLeft} x2={plotRight} y1={y} y2={y} />
		{/each}
	</g>

	<!-- Time gridlines through both panes, on calendar boundaries. -->
	<g class="candlestickChartGrid">
		{#each ctx.timeTicks as tick (tick.index)}
			{@const x = ctx.x(tick.index)}
			<line x1={x} x2={x} y1={ctx.marginTop} y2={ctx.plotBottom} />
		{/each}
	</g>
{/if}

<!-- Volume pane top edge. -->
{#if ctx.showVolume && ctx.volumeHeight > 0}
	<g class="candlestickChartGrid">
		<line x1={ctx.marginLeft} x2={plotRight} y1={ctx.volumeTop} y2={ctx.volumeTop} />
	</g>
{/if}

<style>
	/* Recessive hairline grid */
	.candlestickChartGrid line {
		shape-rendering: crispEdges;
		stroke: color-mix(in oklab, var(--border) 70%, transparent);
		stroke-width: 1px;
	}
</style>
