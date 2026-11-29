<!--
  Konfigurator: the reusable 3D product configurator component.
  3D view (orbit, zoom, pan), option panel, camera views, playable strings,
  exploded view, stickers, price + build sheet, share link and screenshot.
  Usage: <Konfigurator model="./models/FlyingV.glb" />
-->
<script>
	import { Canvas } from '@threlte/core';
	import { ACESFilmicToneMapping, WebGLRenderer } from 'three';
	import { fade, fly } from 'svelte/transition';
	import Scene from './scene/Scene.svelte';
	import Loader from './ui/Loader.svelte';
	import TopBar from './ui/TopBar.svelte';
	import Panel from './ui/Panel.svelte';
	import Summary from './ui/Summary.svelte';
	import { config, ui, decode } from './config.svelte.js';
	import { actions, interaction } from './bus.svelte.js';

	let { model = './models/FlyingV.glb' } = $props();

	const NAMES = ['e', 'B', 'G', 'D', 'A', 'E'];

	// restore a shared build from the URL
	if (location.hash.startsWith('#b=')) {
		const c = decode(location.hash);
		if (c) {
			Object.assign(config, c);
			ui.mode = 'build';
		}
	}

	// keyboard: 1-6 pluck, S strum, X exploded view
	function onkey(e) {
		if (ui.mode !== 'build' || ui.summary) return;
		if (e.target?.tagName === 'INPUT') return;
		const n = Number(e.key);
		if (n >= 1 && n <= 6) actions.pluck(n - 1);
		if (e.key === 's' || e.key === 'S') actions.strum();
		if (e.key === 'x' || e.key === 'X') {
			ui.explode = !ui.explode;
			ui.view = ui.explode ? 'explode' : 'full';
		}
	}

	function createRenderer(canvas) {
		const r = new WebGLRenderer({
			canvas,
			antialias: true,
			alpha: true,
			preserveDrawingBuffer: true,
			powerPreference: 'high-performance'
		});
		r.toneMappingExposure = 0.95;
		return r;
	}
</script>

<svelte:window onkeydown={onkey} />

<!-- backgrounds cross-fade between studio and stage -->
<div
	class={[
		'fixed inset-0 z-0 transition-opacity duration-900 bg-studio',
		ui.scene !== 'studio' && 'opacity-0'
	]}
></div>
<div
	class={[
		'fixed inset-0 z-0 transition-opacity duration-900 bg-stage',
		ui.scene !== 'stage' && 'opacity-0'
	]}
></div>

<div class="fixed inset-0 z-[2]">
	<Canvas toneMapping={ACESFilmicToneMapping} dpr={[1, 2]} {createRenderer}>
		<Scene {model} />
	</Canvas>
</div>

{#if ui.mode === 'build'}
	<div transition:fade={{ duration: 300 }}>
		<TopBar />
		<Panel />

		<div class="fixed bottom-4 left-4 z-[9] max-[900px]:hidden" aria-label="Play the strings">
			<div class="flex w-max gap-1 rounded-2xl glass p-[5px]">
				{#each NAMES as n, i (i)}
					<button
						class={[
							'size-[38px] rounded-[11px] font-display font-semibold hover:bg-plush',
							interaction.hoverString === i ? 'bg-plush' : 'bg-velvet-2'
						]}
						onclick={() => actions.pluck(i)}
						title="String {i + 1} (key {i + 1})"
					>
						{n}
					</button>
				{/each}
				<button
					class="h-[38px] rounded-[11px] bg-velvet-2 px-3.5 hover:bg-plush"
					onclick={() => actions.strum()}
					title="Strum (key S)"
				>
					Strum
				</button>
			</div>
			<p class="mt-2 ml-1 max-w-[22rem] text-sm text-dust">
				{#if ui.explode}Every part, pulled apart. Press X or click Exploded view to put it back
					together.
				{:else if config.tail === 'vib'}Click a string, then drag the vibrato arm down to bend it.
				{:else}Click the strings or press 1 to 6 on your keyboard.{/if}
			</p>
		</div>
	</div>
{/if}

<Summary />
<Loader />

{#if ui.toast}
	<div
		class="fixed bottom-7 left-1/2 z-40 -translate-x-1/2 rounded-full bg-bone px-4 py-3 font-semibold text-case"
		role="status"
		transition:fly={{ y: 16, duration: 200 }}
	>
		{ui.toast}
	</div>
{/if}
