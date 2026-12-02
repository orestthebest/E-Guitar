<script>
	import './layout.css';

	let { children } = $props();
</script>

<svelte:head>
	<title>NOVA Flying V builder</title>
	<meta
		name="description"
		content="Build your own Flying V in 3D: finish, hardware, pickups, body shape and headstock."
	/>
</svelte:head>

{@render children()}
