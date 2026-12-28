<script lang="ts">
	import { resolve } from '$app/paths';
	import avatar from '#lib/assets/125743117.webp';

	interface DependencyCredit {
		name: string;
		role: string;
		description: string;
		license: string;
		url: string;
	}

	const developer = {
		description:
			'Most of the code in the project you see here was written by AI, my role was limited to auditing the generated code, spotting mistakes, fixing errors, debugging and ensuring that the code functions as intended according to the initial requirements.',
		ctaText: 'See me more here ↓',
		avatarUrl: avatar,
		websiteUrl: 'https://bagassatriapambudi.github.io/'
	};

	const dependencies: DependencyCredit[] = [
		{
			name: 'FFmpeg.wasm',
			role: 'Client-Side Media Engine',
			description:
				'WebAssembly build of FFmpeg running locally inside Web Workers via @ffmpeg/ffmpeg, @ffmpeg/core-mt (multi-threaded), and @ffmpeg/core (single-threaded fallback).',
			license: 'MIT / LGPL / GPL (core build)',
			url: 'https://ffmpegwasm.netlify.app'
		},
		{
			name: 'Cross-Origin Isolation (COOP / COEP)',
			role: 'Multi-Threading Standard',
			description:
				'HTTP response headers enabling SharedArrayBuffer in modern browsers so FFmpeg can parallelize video encoding across multiple worker threads.',
			license: 'Web Standard',
			url: 'https://developer.mozilla.org/en-US/docs/Web/API/Window/crossOriginIsolated'
		},
		{
			name: 'SvelteKit & Svelte 5',
			role: 'Application Framework',
			description:
				'Powers reactive state with Runes and static SPA prerendering via @sveltejs/adapter-static.',
			license: 'MIT',
			url: 'https://svelte.dev'
		},
		{
			name: 'Tailwind CSS',
			role: 'UI Styling',
			description:
				'Utility-first CSS framework powering the clean, responsive workspace interface.',
			license: 'MIT',
			url: 'https://tailwindcss.com'
		}
	];
</script>

<div class="mx-auto w-full max-w-4xl px-4 py-10">
	<header class="mb-8">
		<h1 class="text-3xl font-bold tracking-tight text-slate-900">About Media Converter</h1>
		<p class="mt-2 text-base text-slate-600">
			A 100% browser-based video &amp; audio studio powered by self-hosted FFmpeg WASM.
		</p>
	</header>

	<section class="mb-8 rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
		<h2 class="text-lg font-semibold text-slate-900">Architecture &amp; Privacy Design</h2>
		<p class="mt-2 text-sm leading-relaxed text-slate-600">
			Every trim, compression, WebM/GIF conversion, and audio extraction runs inside your browser’s
			WebAssembly virtual filesystem (<strong>MEMFS</strong>). No files ever touch a remote server.
		</p>

		<div class="mt-5 grid grid-cols-1 gap-4 sm:grid-cols-2">
			<div class="rounded-lg border border-slate-100 bg-slate-50/80 p-4">
				<h3 class="text-sm font-semibold text-slate-900">Multi-Thread + Fallback</h3>
				<p class="mt-1 text-xs leading-relaxed text-slate-600">
					Automatically detects <code>window.crossOriginIsolated</code> to use
					<code>@ffmpeg/core-mt</code> via <code>SharedArrayBuffer</code>, falling back cleanly to
					single-threaded WASM if unavailable.
				</p>
			</div>

			<div class="rounded-lg border border-slate-100 bg-slate-50/80 p-4">
				<h3 class="text-sm font-semibold text-slate-900">Self-Hosted Copy-on-Build</h3>
				<p class="mt-1 text-xs leading-relaxed text-slate-600">
					Core WASM binaries are copied from <code>node_modules</code> into
					<code>static/ffmpeg/</code> during <code>predev</code> and <code>prebuild</code>, keeping
					the Git repository lightweight while serving everything same-origin.
				</p>
			</div>

			<div class="rounded-lg border border-slate-100 bg-slate-50/80 p-4">
				<h3 class="text-sm font-semibold text-slate-900">Lazy Loading &amp; MEMFS Cleanup</h3>
				<p class="mt-1 text-xs leading-relaxed text-slate-600">
					The multi-megabyte WASM core is fetched only when your first conversion starts, and
					temporary input/output files are deleted from MEMFS after each job finishes.
				</p>
			</div>

			<div class="rounded-lg border border-slate-100 bg-slate-50/80 p-4">
				<h3 class="text-sm font-semibold text-slate-900">Safe Cancellation</h3>
				<p class="mt-1 text-xs leading-relaxed text-slate-600">
					Cancelling an active encode immediately terminates the FFmpeg worker thread and resets the
					engine instance so memory is released right away.
				</p>
			</div>
		</div>
	</section>

	<section class="mb-8 rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
		<h2 class="text-lg font-semibold text-slate-900">Credits &amp; Dependencies</h2>
		<div class="mt-5 divide-y divide-slate-100">
			{#each dependencies as dep (dep.name)}
				<div class="py-4 first:pt-0 last:pb-0">
					<div class="flex flex-wrap items-center justify-between gap-2">
						<div class="flex items-center gap-2">
							<a
								href={dep.url}
								target="_blank"
								rel="noopener noreferrer"
								class="font-semibold text-indigo-600 hover:text-indigo-700 hover:underline"
							>
								{dep.name}
							</a>
							<span class="rounded-md bg-slate-100 px-2 py-0.5 text-xs font-medium text-slate-700">
								{dep.role}
							</span>
						</div>
						<span class="text-xs text-slate-400">License: {dep.license}</span>
					</div>
					<p class="mt-1.5 text-sm leading-relaxed text-slate-600">{dep.description}</p>
				</div>
			{/each}
		</div>
	</section>

	<section class="mb-8 rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
		<h2 class="text-lg font-semibold text-slate-900">About Me</h2>

		<div class="mt-4 flex flex-col items-center gap-6 sm:flex-row sm:items-start">
			<div
				class="h-24 w-24 shrink-0 overflow-hidden rounded-2xl border border-slate-200 bg-slate-50 shadow-sm"
			>
				<img src={developer.avatarUrl} alt="developer" class="h-full w-full object-cover" />
			</div>

			<div class="flex-1 text-center sm:text-left">
				<p class="text-sm leading-relaxed text-slate-600">
					{developer.description}
				</p>

				<p class="mt-3 text-xs font-medium text-slate-500">
					{developer.ctaText}
				</p>

				<div class="mt-2.5 flex flex-wrap justify-center gap-2.5 sm:justify-start">
					<a
						href={developer.websiteUrl}
						target="_blank"
						rel="noopener noreferrer"
						class="inline-flex items-center gap-2 rounded-lg bg-slate-900 px-3.5 py-2 text-xs font-medium text-white transition hover:bg-slate-800"
					>
						<svg
							xmlns="http://www.w3.org/2000/svg"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2"
							stroke-linecap="round"
							stroke-linejoin="round"
							class="h-4 w-4"
							aria-hidden="true"
						>
							<circle cx="12" cy="12" r="10" />
							<path d="M12 2a14.5 14.5 0 0 0 0 20 14.5 14.5 0 0 0 0-20" />
							<path d="M2 12h20" />
						</svg>
						<span>Visit My Links</span>
						<svg
							xmlns="http://www.w3.org/2000/svg"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2"
							stroke-linecap="round"
							stroke-linejoin="round"
							class="h-3.5 w-3.5 opacity-75"
							aria-hidden="true"
						>
							<path d="M15 3h6v6" />
							<path d="M10 14 21 3" />
							<path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6" />
						</svg>
					</a>
				</div>
			</div>
		</div>
	</section>

	<div>
		<a
			href={resolve('/')}
			class="inline-flex items-center gap-2 rounded-lg bg-slate-900 px-4 py-2 text-sm font-medium text-white transition hover:bg-slate-800"
		>
			<span>← Back to Converter</span>
		</a>
	</div>
</div>
