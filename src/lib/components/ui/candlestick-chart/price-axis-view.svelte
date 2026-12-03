<script lang="ts">
	import { useCompCtx } from "./ctx.svelte.js";
	import type { PriceAxisProps } from "./index.js";
	const { side, variant = "default", size, rounded, tick, tag, class: className, ...props }: PriceAxisProps = $props();
	const ctx = useCompCtx();
	// How fast a vertical drag stretches the price axis, per pixel.
	const STRETCH_SPEED = 0.01;
	// Where the drag started and the stretch it started from.
	let drag: { y: number; stretch: number } | null = null;

	/** Whether a price label sits under a tag, so the tag can cover it cleanly. */
	function isPriceCovered(y: number) {
		return ctx.priceTagYs.some((tagY) => Math.abs(tagY - y) < ctx.priceTagHeight);
	}

	/** Starts stretching, and keeps the press from panning the plot underneath. */
	const handlePointerDown = (e: PointerEvent & { currentTarget: EventTarget & HTMLDivElement }) => {
		e.stopPropagation();
		// If a mouse button other than the main one was pressed: ignore it.
		if (e.pointerType === "mouse" && e.button !== 0) return;
		e.currentTarget.setPointerCapture(e.pointerId);
		drag = { y: e.clientY, stretch: ctx.priceStretch };
	};

	/** Stretches the prices while dragging up and squashes them while dragging down. */
	const handlePointerMove = (e: PointerEvent) => {
		// If no drag is running: the pointer only hovers.
		if (!drag) return;
		ctx.setPriceStretch(drag.stretch * Math.exp((drag.y - e.clientY) * STRETCH_SPEED));
	};

	/** Ends the stretch. */
	const handlePointerUp = () => {
		drag = null;
	};

	/** Fits and centers the prices on the candles on screen again, without resetting the plot's zoom. */
	const handleDoubleClick = (e: MouseEvent) => {
		e.stopPropagation();
		ctx.resetPriceScale();
	};
</script>

<!-- Price axis column beside the plot: price labels, the volume pane's highest value, and the tags of running levels, open positions, and the last price. -->
<!-- Drag it up or down to stretch prices, and double-click to fit and center them again; the plot's keyboard and table already read every price, so it stays out of the accessibility tree. -->
<!-- svelte-ignore a11y_no_static_element_interactions -->
<div class={["candlestickChartPriceAxis", className]} aria-hidden="true" data-side={side ?? ctx.priceAxis} data-variant={variant} data-size={size} data-rounded={rounded} style:--candlestick-chart-price-axis-left="{ctx.priceAxis === 'left' ? 0 : ctx.priceAxisX}px" style:--candlestick-chart-price-axis-width="{ctx.priceAxisWidth}px" style:--candlestick-chart-price-axis-height="{ctx.height}px" style:--candlestick-chart-price-axis-line-top="{ctx.marginTop}px" style:--candlestick-chart-price-axis-line-length="{ctx.panesHeight}px" onpointerdown={handlePointerDown} onpointermove={handlePointerMove} onpointerup={handlePointerUp} onpointercancel={handlePointerUp} ondblclick={handleDoubleClick} {...props}>
	<!-- Price labels, hidden under a tag so the tag reads cleanly. -->
	{#each ctx.priceTicks as price (price)}
		{@const y = ctx.priceToY(price)}
		{#if !isPriceCovered(y)}
			{@const text = ctx.formatPriceValue(price)}
			<span class="candlestickChartPriceAxisTick" data-custom={tick ? "" : undefined} style:--candlestick-chart-price-axis-y="{y}px">
				{#if tick}
					{@render tick({ price, text })}
				{:else}
					{text}
				{/if}
			</span>
		{/if}
	{/each}

	<!-- Highest volume on screen, at the top of the volume pane. -->
	{#if ctx.showVolume && ctx.volumeHeight > 0}
		<span class="candlestickChartPriceAxisTick" data-volume style:--candlestick-chart-price-axis-y="{ctx.volumeTop}px">{ctx.formatVolumeValue(ctx.maxVolume)}</span>
	{/if}

	<!-- Tags for running levels, open position lines, and the last price, outlined in their color. -->
	{#each ctx.levelTags as level (level.position)}
		{@const kind = level.isLast ? "last" : level.isPosition ? "position" : "level"}
		<span class="candlestickChartPriceAxisTag" data-kind={kind} data-custom={tag ? "" : undefined} style:--candlestick-chart-series-color={level.color} style:--candlestick-chart-price-axis-y="{level.tagY}px">
			{#if tag}
				{@render tag({ kind, price: level.price, text: level.text, color: level.color, placement: level.placement })}
			{:else}
				{level.text}
			{/if}
		</span>
	{/each}
</div>

<style>
	/* Column beside the plot, the chart's full height, so a boxed column ends level with the time axis; its labels center on their prices */
	.candlestickChartPriceAxis {
		--candlestick-chart-price-axis-radius: var(--candlestick-chart-radius);
		--candlestick-chart-price-axis-tag-radius: var(--radius-xs);
		position: absolute;
		top: 0;
		left: var(--candlestick-chart-price-axis-left);
		cursor: ns-resize;
		box-sizing: border-box;
		width: var(--candlestick-chart-price-axis-width);
		height: var(--candlestick-chart-price-axis-height);
		touch-action: none;
		color: var(--muted-foreground);
		font-variant-numeric: tabular-nums;
		white-space: nowrap;
	}

	/* Price label, starting a step away from the plot */
	.candlestickChartPriceAxisTick {
		position: absolute;
		top: var(--candlestick-chart-price-axis-y);
		left: var(--spacing-sm);
		translate: 0 -50%;
	}

	.candlestickChartPriceAxis[data-side="left"] .candlestickChartPriceAxisTick {
		right: var(--spacing-sm);
		left: auto;
	}

	/* The volume label hangs from the top of the volume pane */
	.candlestickChartPriceAxisTick[data-volume] {
		translate: none;
	}

	/* Tag against the plot, just past the axis line, outlined in its level color; its height matches the spacing the chart stacks tags by */
	.candlestickChartPriceAxisTag {
		display: flex;
		position: absolute;
		top: var(--candlestick-chart-price-axis-y);
		left: 1px;
		align-items: center;
		translate: 0 -50%;
		box-sizing: border-box;
		border: 1px solid var(--candlestick-chart-series-color);
		border-radius: var(--candlestick-chart-price-axis-tag-radius);
		background-color: var(--popover);
		padding: 0 0.3125rem; /* 5px */
		height: calc(1em + 0.3125rem); /* text + 5px */
		color: var(--popover-foreground);
	}

	.candlestickChartPriceAxis[data-side="left"] .candlestickChartPriceAxisTag {
		right: 1px;
		left: auto;
	}

	/* A custom `tag` snippet draws its own box */
	.candlestickChartPriceAxisTag[data-custom] {
		border: none;
		background: none;
		padding: 0;
		height: auto;
	}

	/* =============== Variants =============== */

	/* Bare labels with a line along the plot, as tall as the panes */
	.candlestickChartPriceAxis[data-variant="default"]::before {
		position: absolute;
		top: var(--candlestick-chart-price-axis-line-top);
		left: 0;
		border-left: 1px solid var(--border);
		height: var(--candlestick-chart-price-axis-line-length);
		content: "";
	}

	.candlestickChartPriceAxis[data-variant="default"][data-side="left"]::before {
		right: 0;
		left: auto;
	}

	/* Boxed variants are panels a step away from the plot, so candles never run into them */
	.candlestickChartPriceAxis:is([data-variant="secondary"], [data-variant="outline"], [data-variant="card"]) {
		border-radius: var(--candlestick-chart-price-axis-radius);
		width: calc(var(--candlestick-chart-price-axis-width) - var(--spacing-xs));
	}

	.candlestickChartPriceAxis:is([data-variant="secondary"], [data-variant="outline"], [data-variant="card"])[data-side="right"] {
		left: calc(var(--candlestick-chart-price-axis-left) + var(--spacing-xs));
	}

	/* Boxed variants center their labels and tags in the column, so the box reads balanced on either side */
	.candlestickChartPriceAxis:is([data-variant="secondary"], [data-variant="outline"], [data-variant="card"]) :is(.candlestickChartPriceAxisTick, .candlestickChartPriceAxisTag) {
		right: auto;
		left: 50%;
		translate: -50% -50%;
	}

	.candlestickChartPriceAxis:is([data-variant="secondary"], [data-variant="outline"], [data-variant="card"]) .candlestickChartPriceAxisTick[data-volume] {
		translate: -50% 0;
	}

	/* Filled column in the secondary color */
	.candlestickChartPriceAxis[data-variant="secondary"] {
		background-color: var(--secondary);
		color: var(--secondary-foreground);
	}

	/* Bordered column on the page background; an inset ring instead of a border, so the labels keep their exact heights */
	.candlestickChartPriceAxis[data-variant="outline"] {
		box-shadow: inset 0 0 0 1px var(--border);
		background-color: var(--background);
	}

	/* Blurred see-through column, so candles panned under it stay faintly visible */
	.candlestickChartPriceAxis[data-variant="card"] {
		backdrop-filter: blur(4px);
		background-color: color-mix(in oklab, var(--background) 75%, transparent);
	}

	/* =============== Sizes =============== */

	/* Each size sets the label text, the column radius, and one step smaller for its tags */

	/* Large */
	.candlestickChartPriceAxis[data-size="lg"] {
		--candlestick-chart-price-axis-radius: var(--radius-lg);
		--candlestick-chart-price-axis-tag-radius: var(--radius-md);
		font-size: var(--text-sm);
		line-height: var(--line-height-sm);
	}

	/* Medium */
	.candlestickChartPriceAxis[data-size="md"] {
		--candlestick-chart-price-axis-radius: var(--radius-md);
		--candlestick-chart-price-axis-tag-radius: var(--radius-sm);
		font-size: var(--text-xs);
		line-height: var(--line-height-xs);
	}

	/* Small */
	.candlestickChartPriceAxis[data-size="sm"] {
		--candlestick-chart-price-axis-radius: var(--radius-sm);
		--candlestick-chart-price-axis-tag-radius: var(--radius-xs);
		font-size: var(--text-xs);
		line-height: var(--line-height-xs);
	}

	/* Extra small */
	.candlestickChartPriceAxis[data-size="xs"] {
		--candlestick-chart-price-axis-radius: var(--radius-xs);
		--candlestick-chart-price-axis-tag-radius: var(--radius-xs);
		font-size: var(--text-xs);
		line-height: var(--line-height-xs);
	}

	/* =============== Rounded =============== */

	/* Overrides the size radius with exact values; the column rounds in the boxed variants and its tags one step smaller */
	.candlestickChartPriceAxis[data-rounded="xs"] {
		--candlestick-chart-price-axis-radius: var(--radius-xs);
		--candlestick-chart-price-axis-tag-radius: var(--radius-xs);
	}

	.candlestickChartPriceAxis[data-rounded="sm"] {
		--candlestick-chart-price-axis-radius: var(--radius-sm);
		--candlestick-chart-price-axis-tag-radius: var(--radius-xs);
	}

	.candlestickChartPriceAxis[data-rounded="md"] {
		--candlestick-chart-price-axis-radius: var(--radius-md);
		--candlestick-chart-price-axis-tag-radius: var(--radius-sm);
	}

	.candlestickChartPriceAxis[data-rounded="lg"] {
		--candlestick-chart-price-axis-radius: var(--radius-lg);
		--candlestick-chart-price-axis-tag-radius: var(--radius-md);
	}

	.candlestickChartPriceAxis[data-rounded="xl"] {
		--candlestick-chart-price-axis-radius: var(--radius-xl);
		--candlestick-chart-price-axis-tag-radius: var(--radius-lg);
	}

	.candlestickChartPriceAxis[data-rounded="2xl"] {
		--candlestick-chart-price-axis-radius: var(--radius-2xl);
		--candlestick-chart-price-axis-tag-radius: var(--radius-xl);
	}

	.candlestickChartPriceAxis[data-rounded="3xl"] {
		--candlestick-chart-price-axis-radius: var(--radius-3xl);
		--candlestick-chart-price-axis-tag-radius: var(--radius-2xl);
	}

	.candlestickChartPriceAxis[data-rounded="4xl"] {
		--candlestick-chart-price-axis-radius: var(--radius-4xl);
		--candlestick-chart-price-axis-tag-radius: var(--radius-3xl);
	}

	/* A pill column keeps pill tags */
	.candlestickChartPriceAxis[data-rounded="pill"] {
		--candlestick-chart-price-axis-radius: var(--radius-pill);
		--candlestick-chart-price-axis-tag-radius: var(--radius-pill);
	}
</style>
