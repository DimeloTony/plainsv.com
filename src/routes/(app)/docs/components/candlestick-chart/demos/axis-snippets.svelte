<script lang="ts">
	import { CandlestickChart, CandlestickChartCrosshair, CandlestickChartPriceAxis, CandlestickChartTimeAxis, CandlestickChartTooltip } from "#lib/components/ui/candlestick-chart/index.js";
	import { daily } from "../data.js";
</script>

<!-- Custom labels and tags: bold prices, a filled last price tag, highlighted month starts, and an outlined crosshair tag. -->
<CandlestickChart data={daily} size="sm" class="demoChart">
	<CandlestickChartPriceAxis>
		{#snippet tick({ text })}
			<span class="priceTick">{text}</span>
		{/snippet}
		{#snippet tag({ kind, text, color })}
			<span class="priceTag" style:background-color={color}>{kind === "last" ? "●" : ""} {text}</span>
		{/snippet}
	</CandlestickChartPriceAxis>
	<CandlestickChartTimeAxis>
		{#snippet tick({ time, text })}
			<span class={time.getDate() <= 3 ? "monthStart" : undefined}>{text}</span>
		{/snippet}
	</CandlestickChartTimeAxis>
	<CandlestickChartCrosshair>
		{#snippet tag({ text })}
			<span class="crosshairTag">{text}</span>
		{/snippet}
	</CandlestickChartCrosshair>
	<CandlestickChartTooltip />
</CandlestickChart>

<style>
	/* Price labels in the main text color */
	.priceTick {
		color: var(--foreground);
		font-weight: 600;
	}

	/* Filled tag in the level color */
	.priceTag {
		border-radius: var(--radius-pill);
		padding: 0 var(--spacing-xs);
		color: var(--background);
	}

	/* Month starts stand out from the other dates */
	.monthStart {
		color: var(--foreground);
		font-weight: 600;
	}

	/* Outlined tag on the page background */
	.crosshairTag {
		border: 1px solid var(--ring);
		border-radius: var(--radius-sm);
		background-color: var(--background);
		padding: 0 var(--spacing-xs);
		color: var(--foreground);
	}
</style>
