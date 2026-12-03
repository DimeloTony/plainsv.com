<script lang="ts">
	import { useCompCtx } from "./ctx.svelte.js";
	import type { CrosshairProps } from "./index.js";
	const props: CrosshairProps = $props();
	const ctx = useCompCtx();
	// Hand the settings to the chart during setup, so its first render, on the server too, already uses them.
	ctx.crosshairPart = props;

	// Return to the default look once the part leaves the chart's children.
	$effect(() => () => {
		if (ctx.crosshairPart === props) ctx.crosshairPart = null;
	});
</script>

<!-- Settings only: the chart draws the crosshair tags in its own layer, so it lines up with the plot. -->
