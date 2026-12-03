<script lang="ts">
	import { useCompCtx } from "./ctx.svelte.js";
	import type { TimeAxisProps } from "./index.js";
	const { variant = "default", size, rounded, tick, class: className, ...props }: TimeAxisProps = $props();
	const ctx = useCompCtx();
	// Space in pixels kept clear around the crosshair's time tag.
	const TAG_CLEARANCE = 4;

	/** Whether a time label sits under the crosshair's time tag, so the tag can cover it cleanly. */
	function isTimeCovered(x: number, label: string) {
		const tag = ctx.timeTag;
		const halfWidth = ctx.measureText([label], ctx.timeFontSize) / 2 + TAG_CLEARANCE;
		return !!tag && x + halfWidth > tag.x && x - halfWidth < tag.x + tag.width;
	}
</script>

<!-- Time axis row under both panes, with labels on calendar boundaries; the plot's keyboard and table already read every time, so it stays out of the accessibility tree. -->
<div class={["candlestickChartTimeAxis", className]} aria-hidden="true" data-variant={variant} data-size={size} data-rounded={rounded} style:--candlestick-chart-time-axis-top="{ctx.plotBottom}px" style:--candlestick-chart-time-axis-left="{ctx.marginLeft}px" style:--candlestick-chart-time-axis-width="{ctx.plotWidth}px" style:--candlestick-chart-time-axis-height="{ctx.timeAxisHeight}px" {...props}>
	{#each ctx.timeTicks as item (item.index)}
		{@const x = ctx.x(item.index)}
		{#if !isTimeCovered(x, item.label)}
			<span class="candlestickChartTimeAxisTick" style:--candlestick-chart-time-axis-x="{x - ctx.marginLeft}px">
				{#if tick}
					{@render tick({ time: item.time, index: item.index, text: item.label })}
				{:else}
					{item.label}
				{/if}
			</span>
		{/if}
	{/each}
</div>

<style>
	/* Row under the plot; its labels center on their candles */
	.candlestickChartTimeAxis {
		--candlestick-chart-time-axis-radius: var(--candlestick-chart-radius);
		position: absolute;
		top: var(--candlestick-chart-time-axis-top);
		left: var(--candlestick-chart-time-axis-left);
		box-sizing: border-box;
		width: var(--candlestick-chart-time-axis-width);
		height: var(--candlestick-chart-time-axis-height);
		color: var(--muted-foreground);
		font-variant-numeric: tabular-nums;
		white-space: nowrap;
	}

	/* Time label, a step under the plot */
	.candlestickChartTimeAxisTick {
		position: absolute;
		top: var(--spacing-sm);
		left: var(--candlestick-chart-time-axis-x);
		translate: -50% 0;
	}

	/* =============== Variants =============== */

	/* Bare labels with a line under the plot */
	.candlestickChartTimeAxis[data-variant="default"] {
		border-top: 1px solid var(--border);
	}

	/* Boxed variants are panels a step under the plot, ending level with a boxed price axis */
	.candlestickChartTimeAxis:is([data-variant="secondary"], [data-variant="outline"], [data-variant="card"]) {
		top: calc(var(--candlestick-chart-time-axis-top) + var(--spacing-xs));
		border-radius: var(--candlestick-chart-time-axis-radius);
		height: calc(var(--candlestick-chart-time-axis-height) - var(--spacing-xs));
	}

	/* Boxed variants center their labels in the row's height */
	.candlestickChartTimeAxis:is([data-variant="secondary"], [data-variant="outline"], [data-variant="card"]) .candlestickChartTimeAxisTick {
		top: 50%;
		translate: -50% -50%;
	}

	/* Filled row in the secondary color */
	.candlestickChartTimeAxis[data-variant="secondary"] {
		background-color: var(--secondary);
		color: var(--secondary-foreground);
	}

	/* Bordered row on the page background; an inset ring instead of a border, so the labels stay centered */
	.candlestickChartTimeAxis[data-variant="outline"] {
		box-shadow: inset 0 0 0 1px var(--border);
		background-color: var(--background);
	}

	/* Blurred see-through row */
	.candlestickChartTimeAxis[data-variant="card"] {
		backdrop-filter: blur(4px);
		background-color: color-mix(in oklab, var(--background) 75%, transparent);
	}

	/* =============== Sizes =============== */

	/* Each size sets the label text and the radius the boxed variants use */

	/* Large */
	.candlestickChartTimeAxis[data-size="lg"] {
		--candlestick-chart-time-axis-radius: var(--radius-lg);
		font-size: var(--text-sm);
		line-height: var(--line-height-sm);
	}

	/* Medium */
	.candlestickChartTimeAxis[data-size="md"] {
		--candlestick-chart-time-axis-radius: var(--radius-md);
		font-size: var(--text-xs);
		line-height: var(--line-height-xs);
	}

	/* Small */
	.candlestickChartTimeAxis[data-size="sm"] {
		--candlestick-chart-time-axis-radius: var(--radius-sm);
		font-size: var(--text-xs);
		line-height: var(--line-height-xs);
	}

	/* Extra small */
	.candlestickChartTimeAxis[data-size="xs"] {
		--candlestick-chart-time-axis-radius: var(--radius-xs);
		font-size: var(--text-xs);
		line-height: var(--line-height-xs);
	}

	/* =============== Rounded =============== */

	/* Overrides the size radius with this exact value; it shows on the boxed variants */
	.candlestickChartTimeAxis[data-rounded="xs"] {
		--candlestick-chart-time-axis-radius: var(--radius-xs);
	}

	.candlestickChartTimeAxis[data-rounded="sm"] {
		--candlestick-chart-time-axis-radius: var(--radius-sm);
	}

	.candlestickChartTimeAxis[data-rounded="md"] {
		--candlestick-chart-time-axis-radius: var(--radius-md);
	}

	.candlestickChartTimeAxis[data-rounded="lg"] {
		--candlestick-chart-time-axis-radius: var(--radius-lg);
	}

	.candlestickChartTimeAxis[data-rounded="xl"] {
		--candlestick-chart-time-axis-radius: var(--radius-xl);
	}

	.candlestickChartTimeAxis[data-rounded="2xl"] {
		--candlestick-chart-time-axis-radius: var(--radius-2xl);
	}

	.candlestickChartTimeAxis[data-rounded="3xl"] {
		--candlestick-chart-time-axis-radius: var(--radius-3xl);
	}

	.candlestickChartTimeAxis[data-rounded="4xl"] {
		--candlestick-chart-time-axis-radius: var(--radius-4xl);
	}

	.candlestickChartTimeAxis[data-rounded="pill"] {
		--candlestick-chart-time-axis-radius: var(--radius-pill);
	}
</style>
