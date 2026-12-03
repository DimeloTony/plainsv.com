<script lang="ts">
	import { CandlestickChart, CandlestickChartCrosshair, CandlestickChartPriceAxis, CandlestickChartTimeAxis, CandlestickChartTooltip } from "#lib/components/ui/candlestick-chart/index.js";
	import { intraday, levels } from "../data.js";
</script>

<!-- Filled, rounded axes with a dashed crosshair and pill tags. -->
<CandlestickChart data={intraday} {levels} volume={false} size="sm" class="demoHalf">
	<CandlestickChartPriceAxis variant="secondary" rounded="lg" />
	<CandlestickChartTimeAxis variant="secondary" rounded="lg" />
	<CandlestickChartCrosshair variant="dashed" rounded="pill" />
	<CandlestickChartTooltip />
</CandlestickChart>
<!-- A bordered, rounded column on the left, bare time labels, and a dotted crosshair. -->
<CandlestickChart data={intraday} {levels} volume={false} size="sm" class="demoHalf">
	<CandlestickChartPriceAxis side="left" variant="outline" rounded="xl" size="xs" />
	<CandlestickChartTimeAxis variant="ghost" />
	<CandlestickChartCrosshair variant="dotted" />
	<CandlestickChartTooltip />
</CandlestickChart>
