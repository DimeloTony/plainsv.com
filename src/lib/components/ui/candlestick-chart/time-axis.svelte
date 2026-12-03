<script lang="ts">
	import { useCompCtx } from "./ctx.svelte.js";
	import type { TimeAxisProps } from "./index.js";
	const props: TimeAxisProps = $props();
	const ctx = useCompCtx();
	// Hand the settings to the chart during setup, so its first render, on the server too, already uses them.
	ctx.timeAxisPart = props;

	// Return to the default look once the part leaves the chart's children.
	$effect(() => () => {
		if (ctx.timeAxisPart === props) ctx.timeAxisPart = null;
	});
</script>

<!-- Settings only: the chart draws the time axis in its own layer, so it lines up with the plot. -->
