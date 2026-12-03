<svelte:options namespace="svg" />

<script lang="ts">
	import { useCompCtx } from "./ctx.svelte.js";
	const ctx = useCompCtx();
	const plotRight = $derived(ctx.marginLeft + ctx.plotWidth);
	const x = $derived(ctx.x(ctx.activeIndex));
	const y = $derived(ctx.crosshairY);
</script>

<!-- Crosshair lines: a vertical line snapped to the candle and a horizontal line at the pointer; the crosshair view draws their tags. -->
{#if ctx.timeTag}
	<g class="candlestickChartCrosshairLines" data-variant={ctx.crosshairPart?.variant ?? "default"}>
		<line x1={x} x2={x} y1={ctx.marginTop} y2={ctx.plotBottom} />
		<line x1={ctx.marginLeft} x2={plotRight} y1={y} y2={y} />
	</g>
{/if}

<style>
	/* Recessive hairlines */
	.candlestickChartCrosshairLines line {
		shape-rendering: crispEdges;
		stroke: color-mix(in oklab, var(--muted-foreground) 60%, transparent);
		stroke-width: 1px;
	}

	/* =============== Variants =============== */

	.candlestickChartCrosshairLines[data-variant="dashed"] line {
		stroke-dasharray: 4 3;
	}

	.candlestickChartCrosshairLines[data-variant="dotted"] line {
		stroke-dasharray: 1 3;
	}
</style>
