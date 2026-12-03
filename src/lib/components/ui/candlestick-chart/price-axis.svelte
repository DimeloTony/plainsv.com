<script lang="ts">
	import { useCompCtx } from "./ctx.svelte.js";
	import type { PriceAxisProps } from "./index.js";
	const props: PriceAxisProps = $props();
	const ctx = useCompCtx();
	// Hand the settings to the chart during setup, so its first render, on the server too, already uses them.
	ctx.priceAxisPart = props;

	// Return to the default look once the part leaves the chart's children.
	$effect(() => () => {
		if (ctx.priceAxisPart === props) ctx.priceAxisPart = null;
	});
</script>

<!-- Settings only: the chart draws the price axis in its own layer, so it lines up with the plot. -->
