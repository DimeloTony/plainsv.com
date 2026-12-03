<script lang="ts">
	import { CandlestickChart, CandlestickChartInfo, CandlestickChartTooltip } from "#lib/components/ui/candlestick-chart/index.js";
	import { daily } from "../data.js";
</script>

<!-- Price axis on the left, so the right edge stays clear for the latest candles. -->
<CandlestickChart data={daily} priceAxis="left" size="sm" class="demoHalf">
	<CandlestickChartTooltip />
</CandlestickChart>
<!-- No price axis, so the candles run to the right edge; the info and tooltip still read the prices. -->
<CandlestickChart data={daily} priceAxis={false} size="sm" class="demoHalf">
	<CandlestickChartInfo />
	<CandlestickChartTooltip ohlc={false} />
</CandlestickChart>
