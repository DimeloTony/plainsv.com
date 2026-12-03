<script lang="ts">
	import { useCompCtx } from "./ctx.svelte.js";
	import type { CrosshairProps } from "./index.js";
	const { variant, size, rounded, tag, class: className, ...props }: CrosshairProps = $props();
	const ctx = useCompCtx();
	const price = $derived(ctx.yToPrice(ctx.crosshairY));
	const priceText = $derived(ctx.formatPriceValue(price));
	// A boxed price axis centers its tags, so the crosshair's price tag centers with them.
	const axisVariant = $derived(ctx.priceAxisPart?.variant ?? "default");
	const isBoxedAxis = $derived(axisVariant === "secondary" || axisVariant === "outline" || axisVariant === "card");
</script>

<!-- Crosshair tags: the price under the pointer on the price axis, and the hovered candle's time on the time axis; the lines sit in the plot's SVG. -->
{#if ctx.timeTag}
	<div class={["candlestickChartCrosshair", className]} aria-hidden="true" data-variant={variant} data-size={size} data-rounded={rounded} style:--candlestick-chart-crosshair-axis-x="{ctx.priceAxisX}px" style:--candlestick-chart-crosshair-axis-width="{ctx.priceAxisWidth}px" style:--candlestick-chart-crosshair-y="{ctx.crosshairY}px" style:--candlestick-chart-crosshair-time-x="{ctx.timeTag.x}px" style:--candlestick-chart-crosshair-time-y="{ctx.plotBottom + 2}px" {...props}>
		{#if ctx.priceAxis}
			<span class="candlestickChartCrosshairTag" data-axis="price" data-side={ctx.priceAxis} data-boxed={isBoxedAxis || undefined} data-custom={tag ? "" : undefined}>
				{#if tag}
					{@render tag({ axis: "price", text: priceText, price })}
				{:else}
					{priceText}
				{/if}
			</span>
		{/if}
		<!-- The time tag reports its drawn width, so the chart keeps it inside the plot and hides the time labels under it. -->
		<span class="candlestickChartCrosshairTag" data-axis="time" data-custom={tag ? "" : undefined} bind:offsetWidth={ctx.timeTagWidth}>
			{#if tag}
				{@render tag({ axis: "time", text: ctx.timeTag.text, index: ctx.activeIndex })}
			{:else}
				{ctx.timeTag.text}
			{/if}
		</span>
	</div>
{/if}

<style>
	/* Layer over the plot that places the tags and lets the pointer through */
	.candlestickChartCrosshair {
		--candlestick-chart-crosshair-radius: var(--radius-xs);
		position: absolute;
		inset: 0;
		pointer-events: none;
		font-variant-numeric: tabular-nums;
		white-space: nowrap;
	}

	/* Inverted tag, so it reads over the axis labels it covers */
	.candlestickChartCrosshairTag {
		display: flex;
		position: absolute;
		align-items: center;
		box-sizing: border-box;
		border-radius: var(--candlestick-chart-crosshair-radius);
		background-color: var(--foreground);
		padding: 0 0.3125rem; /* 5px */
		height: calc(1em + 0.3125rem); /* text + 5px */
		color: var(--background);
	}

	/* Price tag against the plot, on the price axis side */
	.candlestickChartCrosshairTag[data-axis="price"] {
		top: var(--candlestick-chart-crosshair-y);
		translate: 0 -50%;
	}

	.candlestickChartCrosshairTag[data-axis="price"][data-side="right"] {
		left: calc(var(--candlestick-chart-crosshair-axis-x) + 1px);
	}

	.candlestickChartCrosshairTag[data-axis="price"][data-side="left"] {
		right: calc(100% - var(--candlestick-chart-crosshair-axis-x) + 1px);
	}

	/* Centered in a boxed price axis, which starts a step away from the plot */
	.candlestickChartCrosshairTag[data-axis="price"][data-boxed][data-side="right"] {
		left: calc(var(--candlestick-chart-crosshair-axis-x) + (var(--candlestick-chart-crosshair-axis-width) + var(--spacing-xs)) / 2);
		translate: -50% -50%;
	}

	.candlestickChartCrosshairTag[data-axis="price"][data-boxed][data-side="left"] {
		right: auto;
		left: calc((var(--candlestick-chart-crosshair-axis-width) - var(--spacing-xs)) / 2);
		translate: -50% -50%;
	}

	/* Time tag just under the plot, kept inside it by the chart */
	.candlestickChartCrosshairTag[data-axis="time"] {
		top: var(--candlestick-chart-crosshair-time-y);
		left: var(--candlestick-chart-crosshair-time-x);
	}

	/* A custom `tag` snippet draws its own box */
	.candlestickChartCrosshairTag[data-custom] {
		background: none;
		padding: 0;
		height: auto;
		color: inherit;
	}

	/* =============== Sizes =============== */

	/* Each size sets the tag text and radius */

	/* Large */
	.candlestickChartCrosshair[data-size="lg"] {
		--candlestick-chart-crosshair-radius: var(--radius-md);
		font-size: var(--text-sm);
		line-height: var(--line-height-sm);
	}

	/* Medium */
	.candlestickChartCrosshair[data-size="md"] {
		--candlestick-chart-crosshair-radius: var(--radius-sm);
		font-size: var(--text-xs);
		line-height: var(--line-height-xs);
	}

	/* Small */
	.candlestickChartCrosshair[data-size="sm"] {
		--candlestick-chart-crosshair-radius: var(--radius-xs);
		font-size: var(--text-xs);
		line-height: var(--line-height-xs);
	}

	/* Extra small */
	.candlestickChartCrosshair[data-size="xs"] {
		--candlestick-chart-crosshair-radius: var(--radius-xs);
		font-size: var(--text-xs);
		line-height: var(--line-height-xs);
	}

	/* =============== Rounded =============== */

	/* Overrides the size radius with this exact value */
	.candlestickChartCrosshair[data-rounded="xs"] {
		--candlestick-chart-crosshair-radius: var(--radius-xs);
	}

	.candlestickChartCrosshair[data-rounded="sm"] {
		--candlestick-chart-crosshair-radius: var(--radius-sm);
	}

	.candlestickChartCrosshair[data-rounded="md"] {
		--candlestick-chart-crosshair-radius: var(--radius-md);
	}

	.candlestickChartCrosshair[data-rounded="lg"] {
		--candlestick-chart-crosshair-radius: var(--radius-lg);
	}

	.candlestickChartCrosshair[data-rounded="xl"] {
		--candlestick-chart-crosshair-radius: var(--radius-xl);
	}

	.candlestickChartCrosshair[data-rounded="2xl"] {
		--candlestick-chart-crosshair-radius: var(--radius-2xl);
	}

	.candlestickChartCrosshair[data-rounded="3xl"] {
		--candlestick-chart-crosshair-radius: var(--radius-3xl);
	}

	.candlestickChartCrosshair[data-rounded="4xl"] {
		--candlestick-chart-crosshair-radius: var(--radius-4xl);
	}

	.candlestickChartCrosshair[data-rounded="pill"] {
		--candlestick-chart-crosshair-radius: var(--radius-pill);
	}
</style>
