<script>
	import { fade, fly } from 'svelte/transition';
	import Konfigurator from '#lib/Konfigurator.svelte';
	import { ui, euro, BASE_PRICE } from '#lib/config.svelte.js';
</script>

<!-- giant wordmark sits between the background and the 3D canvas -->
{#if ui.mode === 'hero'}
	<div
		class="pointer-events-none fixed inset-0 z-[1] flex items-center justify-center gap-[0.05em] font-display text-[clamp(5rem,21vw,22rem)] leading-[0.8] font-extrabold tracking-[-0.04em] text-transparent select-none [-webkit-text-stroke:2px_rgb(243_234_219/0.22)] max-[900px]:items-start max-[900px]:pt-[22vh] max-[900px]:text-[27vw]"
		aria-hidden="true"
		transition:fade={{ duration: 500 }}
	>
		<span>Flying</span><span class="text-plush/90 [-webkit-text-stroke:0]">V</span>
	</div>
{/if}

<Konfigurator model="./models/FlyingV.glb" />

{#if ui.mode === 'hero' && ui.loaded}
	<section
		class="pointer-events-none fixed inset-0 z-[5] *:pointer-events-auto max-[900px]:after:absolute max-[900px]:after:inset-[45%_0_0] max-[900px]:after:-z-10 max-[900px]:after:bg-linear-to-b max-[900px]:after:from-transparent max-[900px]:after:to-case/90 max-[900px]:after:content-['']"
		transition:fade={{ duration: 400 }}
	>
		<div
			class="absolute top-[26px] left-8 flex items-center gap-2 font-display font-bold tracking-wide"
		>
			<svg viewBox="0 0 32 32" class="w-[22px] fill-plush" aria-hidden="true">
				<path d="M16 30 L3 3 L11 3 L16 16 L21 3 L29 3 Z" />
			</svg>
			NOVA Guitars
		</div>

		<div
			class="absolute bottom-10 left-8 max-w-[30rem] max-[900px]:right-5 max-[900px]:bottom-7 max-[900px]:left-5"
			in:fly={{ y: 24, duration: 700, delay: 250 }}
		>
			<h1
				class="mb-3.5 font-display text-[clamp(2rem,3.6vw,3.4rem)] leading-[1.02] font-bold tracking-[-0.02em] text-balance"
			>
				Build your own Flying V.
			</h1>
			<p class="mb-6 max-w-[26rem] text-[1.05rem] text-dust">
				From the 1958 Korina original to a modern, sharper wing. Choose the finish, hardware,
				pickups, headstock and the shape of the body itself, then play it right here.
			</p>
			<div class="flex items-center gap-5">
				<button
					class="rounded-full bg-plush px-6 py-4 text-[1.05rem] font-bold text-white shadow-[0_10px_30px_-10px_rgb(224_53_143/0.7)] hover:brightness-110"
					onclick={() => (ui.mode = 'build')}
				>
					Start building
				</button>
				<span class="font-display text-korina">from {euro(BASE_PRICE)}</span>
			</div>
		</div>

		<ul class="absolute right-8 bottom-11 grid gap-2.5 text-right text-dust max-[900px]:hidden">
			<li><b class="mr-1.5 font-display text-xl text-bone">24.75"</b> scale</li>
			<li><b class="mr-1.5 font-display text-xl text-bone">22</b> frets</li>
			<li><b class="mr-1.5 font-display text-xl text-bone">2</b> humbuckers</li>
		</ul>
	</section>
{/if}
