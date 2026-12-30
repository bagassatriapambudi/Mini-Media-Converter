<script lang="ts">
	import { onDestroy, tick } from 'svelte';
	import { beforeNavigate, goto } from '$app/navigation';
	import { page } from '$app/state';
	import {
		cancelActiveJob,
		isCrossOriginIsolated,
		runFfmpegJob,
		terminateEngine,
		JobCancelledError
	} from '../lib/services/ffmpegEngine';
	import { buildFfmpegCommand, previewOutputExtension } from '../lib/utils/ffmpegArgs';
	import {
		detectMediaKind,
		ensureExtension,
		formatBytes,
		formatElapsed,
		formatTimestamp,
		getExtension,
		parseTimestamp,
		stripExtension
	} from '../lib/utils/formatTime';
	import type {
		AudioBitrate,
		AudioFormat,
		ConversionMode,
		ConversionOptions,
		ConversionResult,
		EngineStatus,
		EngineThreadMode,
		MediaKind,
		QualityPreset,
		ResolutionPreset,
		WebmCodec
	} from '../lib/types/media';

	interface ModeTab {
		id: ConversionMode;
		label: string;
		hint: string;
		videoOnly?: boolean;
	}

	const MODE_TABS: readonly ModeTab[] = [
		{ id: 'trim', label: 'Trim / Clip', hint: 'Fast copy or accurate cut' },
		{ id: 'compress-mp4', label: 'Compress MP4', hint: 'H.264 + AAC', videoOnly: true },
		{ id: 'convert-webm', label: 'Convert WebM', hint: 'VP8 / VP9 + Opus', videoOnly: true },
		{ id: 'video-to-gif', label: 'Video to GIF', hint: 'Palette-optimized loop', videoOnly: true },
		{ id: 'extract-audio', label: 'Audio Export', hint: 'MP3, WAV, or M4A' }
	];

	const coiEnabled = isCrossOriginIsolated();
	const MAX_LOG_LINES = 250;

	let fileInputEl: HTMLInputElement | undefined = $state();
	let mediaEl: HTMLMediaElement | undefined = $state();
	let resultSectionEl: HTMLDivElement | undefined = $state();

	let sourceFile = $state<File | null>(null);
	let sourceUrl = $state<string | null>(null);
	let mediaKind = $state<MediaKind>('video');
	let previewUnsupported = $state(false);
	let durationSec = $state(0);
	let currentTimeSec = $state(0);
	let isPreviewingClip = $state(false);
	let videoWidth = $state(0);
	let videoHeight = $state(0);

	let isDragging = $state(false);
	let dragDepth = 0;
	let engineStatus = $state<EngineStatus>('idle');
	let activeThreadMode = $state<EngineThreadMode | null>(null);
	let isProcessing = $state(false);
	let progressPercent = $state(0);
	let progressLabel = $state('');

	// Trim controls
	let trimStartSec = $state(0);
	let trimEndSec = $state(0);
	let trimStartInput = $state('00:00.0');
	let trimEndInput = $state('00:00.0');
	let trimFastCopy = $state(true);

	// Mode & options
	let mode = $state<ConversionMode>('compress-mp4');
	let quality = $state<QualityPreset>('balanced');
	let resolution = $state<ResolutionPreset>('720p');
	let muteAudio = $state(false);
	let webmCodec = $state<WebmCodec>('vp8');
	let gifFps = $state(12);
	let gifWidth = $state(480);
	let gifLoopOnce = $state(false);
	let audioFormat = $state<AudioFormat>('mp3');
	let audioBitrate = $state<AudioBitrate>('192k');
	let customBaseName = $state('');

	// Logs & feedback
	let logs = $state<string[]>([]);
	let showLogs = $state(false);
	let copyLogsDone = $state(false);
	let errorMessage = $state<string | null>(null);
	let statusMessage = $state<string | null>(null);
	let result = $state<ConversionResult | null>(null);

	// Leave guard modal
	let showLeaveModal = $state(false);
	let pendingTarget = $state<URL | null>(null);
	let bypassLeaveGuard = false;
	let copyTimer: ReturnType<typeof setTimeout> | null = null;

	let hasWorkspaceData = $derived(sourceFile !== null || isProcessing || result !== null);

	let currentOptions = $derived<ConversionOptions>({
		mode,
		mediaKind,
		inputName: sourceFile?.name ?? 'media.mp4',
		durationSec,
		trimStartSec,
		trimEndSec,
		trimFastCopy,
		quality,
		resolution,
		muteAudio,
		webmCodec,
		gifFps,
		gifWidth,
		gifLoopOnce,
		audioFormat,
		audioBitrate
	});

	let outputExtension = $derived(previewOutputExtension(currentOptions));

	let resolvedOutputName = $derived.by(() => {
		const rawBase = customBaseName.trim() || defaultBaseName(sourceFile?.name ?? 'output', mode);
		return ensureExtension(rawBase, outputExtension);
	});

	let clipDurationSec = $derived(
		trimEndSec > trimStartSec ? trimEndSec - trimStartSec : Math.max(0, durationSec - trimStartSec)
	);

	let isTrimmed = $derived(
		durationSec > 0 &&
			(trimStartSec > 0.05 || (trimEndSec > 0 && trimEndSec < durationSec - 0.05))
	);

	let trimGapSec = $derived(
		durationSec > 0 ? Math.min(0.1, Math.max(0.01, durationSec / 10)) : 0.1
	);

	let sliderStep = $derived(durationSec > 0 && durationSec < 10 ? 0.05 : 0.1);

	let startPct = $derived(
		durationSec > 0 ? Math.min(100, Math.max(0, (trimStartSec / durationSec) * 100)) : 0
	);

	let endPct = $derived(
		durationSec > 0
			? Math.min(100, Math.max(startPct, ((trimEndSec || durationSec) / durationSec) * 100))
			: 100
	);

	let playheadPct = $derived(
		durationSec > 0 ? Math.min(100, Math.max(0, (currentTimeSec / durationSec) * 100)) : 0
	);

	let actionButtonLabel = $derived.by(() => {
		switch (mode) {
			case 'trim':
				return isTrimmed ? 'Export Clip & Download' : 'Export & Download';
			case 'compress-mp4':
				return 'Compress MP4 & Download';
			case 'convert-webm':
				return 'Convert WebM & Download';
			case 'video-to-gif':
				return 'Create GIF & Download';
			case 'extract-audio':
				return `Export ${audioFormat.toUpperCase()} & Download`;
		}
	});

	let sizeChangeLabel = $derived.by(() => {
		if (!result || result.originalSize <= 0) return '';
		const diffPct = Math.round(
			((result.outputSize - result.originalSize) / result.originalSize) * 100
		);
		if (diffPct === 0) return '0%';
		return diffPct < 0 ? `${diffPct}%` : `+${diffPct}%`;
	});

	let sizeChangeIsSmaller = $derived(result !== null && result.outputSize <= result.originalSize);

	onDestroy(() => {
		revokeSource();
		revokeResult();
		terminateEngine();
		if (copyTimer) clearTimeout(copyTimer);
	});

	beforeNavigate(({ to, willUnload, cancel }) => {
		if (bypassLeaveGuard || !hasWorkspaceData) return;

		if (willUnload) {
			cancel();
			return;
		}

		if (to && to.url.pathname !== page.url.pathname) {
			cancel();
			pendingTarget = to.url;
			showLeaveModal = true;
		}
	});

	function defaultBaseName(filename: string, activeMode: ConversionMode): string {
		const base = stripExtension(filename) || 'media';
		switch (activeMode) {
			case 'trim':
				return `${base}-clip`;
			case 'compress-mp4':
				return `${base}-compressed`;
			case 'convert-webm':
				return `${base}-webm`;
			case 'video-to-gif':
				return `${base}`;
			case 'extract-audio':
				return `${base}-audio`;
		}
	}

	function revokeSource() {
		if (sourceUrl) {
			URL.revokeObjectURL(sourceUrl);
			sourceUrl = null;
		}
	}

	function revokeResult() {
		if (result) {
			URL.revokeObjectURL(result.url);
			result = null;
		}
	}

	function appendLog(line: string) {
		const next = logs.length >= MAX_LOG_LINES ? logs.slice(logs.length - MAX_LOG_LINES + 1) : logs;
		logs = [...next, line];
	}

	function handleIncomingFile(fileList: FileList | null) {
		if (!fileList || fileList.length === 0 || isProcessing) return;
		const file = fileList[0];

		revokeSource();
		revokeResult();
		errorMessage = null;
		statusMessage = null;
		previewUnsupported = false;
		durationSec = 0;
		currentTimeSec = 0;
		isPreviewingClip = false;
		videoWidth = 0;
		videoHeight = 0;
		trimStartSec = 0;
		trimEndSec = 0;
		trimStartInput = '00:00.0';
		trimEndInput = '00:00.0';
		customBaseName = '';

		sourceFile = file;
		sourceUrl = URL.createObjectURL(file);
		mediaKind = detectMediaKind(file);

		if (
			mediaKind === 'audio' &&
			(mode === 'compress-mp4' || mode === 'convert-webm' || mode === 'video-to-gif')
		) {
			mode = 'extract-audio';
		} else if (mediaKind === 'video' && mode === 'extract-audio') {
			mode = 'compress-mp4';
		}
	}

	function onWorkspaceDragEnter(e: DragEvent) {
		if (!e.dataTransfer?.types.includes('Files')) return;
		e.preventDefault();
		dragDepth++;
		if (!isProcessing) isDragging = true;
	}

	function onWorkspaceDragOver(e: DragEvent) {
		if (!e.dataTransfer?.types.includes('Files')) return;
		e.preventDefault();
	}

	function onWorkspaceDragLeave(e: DragEvent) {
		if (!e.dataTransfer?.types.includes('Files')) return;
		e.preventDefault();
		dragDepth = Math.max(0, dragDepth - 1);
		if (dragDepth === 0) isDragging = false;
	}

	function onWorkspaceDrop(e: DragEvent) {
		if (!e.dataTransfer?.types.includes('Files')) return;
		e.preventDefault();
		dragDepth = 0;
		isDragging = false;
		if (!isProcessing) {
			handleIncomingFile(e.dataTransfer?.files ?? null);
		}
	}

	function handleMetadataLoaded() {
		if (!mediaEl) return;
		const rawDuration = mediaEl.duration;
		if (Number.isFinite(rawDuration) && rawDuration > 0) {
			durationSec = rawDuration;
			currentTimeSec = 0;
			trimStartSec = 0;
			trimEndSec = rawDuration;
			trimStartInput = formatTimestamp(0);
			trimEndInput = formatTimestamp(rawDuration);
		}
		if (mediaEl instanceof HTMLVideoElement) {
			videoWidth = mediaEl.videoWidth;
			videoHeight = mediaEl.videoHeight;
		}
	}

	function handleTimeUpdate() {
		if (!mediaEl) return;
		currentTimeSec = mediaEl.currentTime;
		if (isPreviewingClip && trimEndSec > trimStartSec && currentTimeSec >= trimEndSec) {
			mediaEl.pause();
			mediaEl.currentTime = trimEndSec;
			isPreviewingClip = false;
		}
	}

	function seekTo(timeSec: number) {
		if (!mediaEl || previewUnsupported) return;
		isPreviewingClip = false;
		mediaEl.currentTime = timeSec;
		currentTimeSec = timeSec;
	}

	function previewTrim() {
		if (!mediaEl || previewUnsupported || durationSec <= 0) return;
		if (isPreviewingClip) {
			mediaEl.pause();
			isPreviewingClip = false;
			return;
		}
		mediaEl.currentTime = trimStartSec;
		currentTimeSec = trimStartSec;
		isPreviewingClip = true;
		void mediaEl.play().catch(() => {
			isPreviewingClip = false;
		});
	}

	function handleStartSlider(e: Event) {
		const val = Number((e.currentTarget as HTMLInputElement).value);
		const maxStart = trimEndSec > 0 ? Math.max(0, trimEndSec - trimGapSec) : durationSec;
		trimStartSec = Math.min(Math.max(0, val), maxStart);
		trimStartInput = formatTimestamp(trimStartSec);
		seekTo(trimStartSec);
	}

	function handleEndSlider(e: Event) {
		const val = Number((e.currentTarget as HTMLInputElement).value);
		const minEnd = Math.min(durationSec, trimStartSec + trimGapSec);
		trimEndSec = Math.min(Math.max(val, minEnd), durationSec);
		trimEndInput = formatTimestamp(trimEndSec);
		seekTo(trimEndSec);
	}

	function setStartFromPlayer() {
		if (!mediaEl) return;
		isPreviewingClip = false;
		const t = Math.max(0, mediaEl.currentTime);
		trimStartSec = durationSec > 0 ? Math.min(t, Math.max(0, trimEndSec - trimGapSec)) : t;
		trimStartInput = formatTimestamp(trimStartSec);
	}

	function setEndFromPlayer() {
		if (!mediaEl) return;
		isPreviewingClip = false;
		const t = Math.max(trimGapSec, mediaEl.currentTime);
		trimEndSec = Math.max(t, trimStartSec + trimGapSec);
		if (durationSec > 0) trimEndSec = Math.min(trimEndSec, durationSec);
		trimEndInput = formatTimestamp(trimEndSec);
	}

	function applyStartInput() {
		const parsed = parseTimestamp(trimStartInput);
		if (parsed === null) {
			trimStartInput = formatTimestamp(trimStartSec);
			return;
		}
		const maxStart = trimEndSec > 0 ? Math.max(0, trimEndSec - trimGapSec) : parsed;
		trimStartSec = durationSec > 0 ? Math.min(Math.max(0, parsed), maxStart) : Math.max(0, parsed);
		trimStartInput = formatTimestamp(trimStartSec);
		seekTo(trimStartSec);
	}

	function applyEndInput() {
		const parsed = parseTimestamp(trimEndInput);
		if (parsed === null) {
			trimEndInput = formatTimestamp(trimEndSec);
			return;
		}
		const clamped = durationSec > 0 ? Math.min(parsed, durationSec) : parsed;
		trimEndSec = clamped > trimStartSec ? clamped : durationSec;
		trimEndInput = formatTimestamp(trimEndSec);
		seekTo(trimEndSec);
	}

	function resetTrim() {
		isPreviewingClip = false;
		trimStartSec = 0;
		trimEndSec = durationSec;
		trimStartInput = formatTimestamp(0);
		trimEndInput = formatTimestamp(durationSec);
		seekTo(0);
	}

	function resetWorkspace() {
		if (isProcessing) {
			cancelActiveJob();
		}
		revokeSource();
		revokeResult();
		sourceFile = null;
		durationSec = 0;
		currentTimeSec = 0;
		isPreviewingClip = false;
		videoWidth = 0;
		videoHeight = 0;
		previewUnsupported = false;
		trimStartSec = 0;
		trimEndSec = 0;
		trimStartInput = '00:00.0';
		trimEndInput = '00:00.0';
		customBaseName = '';
		errorMessage = null;
		statusMessage = null;
		progressPercent = 0;
		progressLabel = '';
		isProcessing = false;
		if (engineStatus === 'loading') engineStatus = 'idle';
	}

	function triggerDownload(url: string, filename: string) {
		const a = document.createElement('a');
		a.href = url;
		a.download = filename;
		a.click();
	}

	function scrollToResult() {
		resultSectionEl?.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
	}

	async function startConversion() {
		if (!sourceFile || isProcessing) return;

		if (trimEndSec > 0 && trimEndSec <= trimStartSec + 0.05) {
			errorMessage = 'End time must be greater than Start time.';
			return;
		}

		errorMessage = null;
		statusMessage = null;
		isPreviewingClip = false;
		mediaEl?.pause();
		revokeResult();
		isProcessing = true;
		progressPercent = 0;
		progressLabel = 'Preparing job...';

		const targetFilename = resolvedOutputName;
		const optionsSnapshot: ConversionOptions = { ...currentOptions };
		let previewKind: 'video' | 'audio' | 'image' = 'video';
		if (optionsSnapshot.mode === 'video-to-gif') {
			previewKind = 'image';
		} else if (
			optionsSnapshot.mode === 'extract-audio' ||
			(optionsSnapshot.mode === 'trim' && optionsSnapshot.mediaKind === 'audio')
		) {
			previewKind = 'audio';
		}

		const sampleCmd = buildFfmpegCommand('in', 'out', optionsSnapshot);
		const expectedDuration =
			sampleCmd.clipDurationSec > 0 ? sampleCmd.clipDurationSec : durationSec;

		try {
			const jobOutput = await runFfmpegJob({
				inputFile: sourceFile,
				inputExt: getExtension(sourceFile.name),
				outputExt: sampleCmd.outputExtension,
				mimeType: sampleCmd.mimeType,
				expectedDurationSec: expectedDuration,
				argsFor: (inputMemName, outputMemName) =>
					buildFfmpegCommand(inputMemName, outputMemName, optionsSnapshot).args,
				onStatus: (status, threadMode) => {
					engineStatus = status;
					activeThreadMode = threadMode;
				},
				onLog: appendLog,
				onProgress: (pct, label) => {
					progressPercent = pct;
					progressLabel = label;
				}
			});

			const url = URL.createObjectURL(jobOutput.blob);
			result = {
				url,
				filename: targetFilename,
				mimeType: sampleCmd.mimeType,
				mediaKind: previewKind,
				originalSize: sourceFile.size,
				outputSize: jobOutput.blob.size,
				mode: optionsSnapshot.mode,
				threadMode: jobOutput.threadMode,
				elapsedMs: jobOutput.elapsedMs
			};

			statusMessage = `Done in ${formatElapsed(jobOutput.elapsedMs)} (${jobOutput.threadMode === 'mt' ? 'multi-threaded' : 'single-threaded'}). Saved as ${targetFilename}.`;
			triggerDownload(url, targetFilename);
			await tick();
			scrollToResult();
		} catch (err) {
			if (err instanceof JobCancelledError) {
				statusMessage = 'Conversion cancelled. Engine reset and ready for the next file.';
				engineStatus = 'idle';
				activeThreadMode = null;
			} else {
				errorMessage = err instanceof Error ? err.message : 'FFmpeg conversion failed.';
				showLogs = true;
			}
		} finally {
			isProcessing = false;
		}
	}

	function handleCancel() {
		cancelActiveJob();
		progressLabel = 'Terminating FFmpeg worker...';
	}

	async function copyLogs() {
		if (logs.length === 0) return;
		try {
			await navigator.clipboard.writeText(logs.join('\n'));
			copyLogsDone = true;
			if (copyTimer) clearTimeout(copyTimer);
			copyTimer = setTimeout(() => {
				copyLogsDone = false;
			}, 2000);
		} catch {
			errorMessage = 'Clipboard copy failed. Select and copy logs manually.';
		}
	}

	function cancelLeave() {
		showLeaveModal = false;
		pendingTarget = null;
	}

	async function confirmLeave() {
		const target = pendingTarget;
		showLeaveModal = false;
		pendingTarget = null;
		if (!target) return;

		bypassLeaveGuard = true;
		try {
			// eslint-disable-next-line svelte/no-navigation-without-resolve
			await goto(target);
		} finally {
			bypassLeaveGuard = false;
		}
	}

	function handleModalKeydown(e: KeyboardEvent) {
		if (showLeaveModal && e.key === 'Escape') {
			cancelLeave();
		}
	}
</script>

<svelte:window onkeydown={handleModalKeydown} />

<input
	bind:this={fileInputEl}
	type="file"
	accept="video/*,audio/*,.mkv,.avi,.mov,.flv,.m4a,.flac"
	class="hidden"
	onchange={(e) => {
		handleIncomingFile(e.currentTarget.files);
		e.currentTarget.value = '';
	}}
/>

<div
	class="mx-auto w-full px-4 sm:px-6 {!hasWorkspaceData ? 'max-w-5xl py-8' : 'max-w-6xl py-4'}"
>
	{#if !hasWorkspaceData}
		<header class="mb-6 text-center">
			<h1 class="text-3xl font-bold tracking-tight text-slate-900">Mini Media Converter</h1>
			<p class="mx-auto mt-2 max-w-xl text-sm text-balance text-slate-600">
				Trim clips, compress MP4, convert to WebM or GIF, and extract audio directly in your browser
				with self-hosted FFmpeg WASM. Zero uploads.
			</p>

			<!-- Engine Status Pills -->
			<div class="mt-4 flex flex-wrap items-center justify-center gap-2 text-[11px] font-medium">
				<span
					class="inline-flex items-center gap-1.5 rounded-full px-2.5 py-0.5 ring-1 ring-inset {coiEnabled
						? 'bg-emerald-50 text-emerald-700 ring-emerald-600/20'
						: 'bg-amber-50 text-amber-700 ring-amber-600/20'}"
				>
					<span
						class="h-1.5 w-1.5 rounded-full {coiEnabled ? 'bg-emerald-500' : 'bg-amber-500'}"
					></span>
					{coiEnabled ? 'Cross-Origin Isolated (SharedArrayBuffer)' : 'Single-Thread Mode Only'}
				</span>

				<span
					class="inline-flex items-center gap-1.5 rounded-full bg-slate-100 px-2.5 py-0.5 text-slate-600 ring-1 ring-inset ring-slate-200"
				>
					{#if engineStatus === 'loading'}
						Loading {activeThreadMode === 'mt' ? 'multi-thread' : 'single-thread'} core...
					{:else if engineStatus === 'ready'}
						Engine ready: {activeThreadMode === 'mt' ? 'Multi-threaded' : 'Single-threaded'}
					{:else if engineStatus === 'error'}
						Engine error
					{:else}
						Engine: Lazy-load on first convert
					{/if}
				</span>
			</div>
		</header>
	{/if}

	<!-- Feedback Banners -->
	{#if errorMessage}
		<div
			role="alert"
			class="mb-3 flex items-start justify-between gap-3 rounded-xl border border-red-200 bg-red-50 px-4 py-2.5 text-xs text-red-800 sm:text-sm"
		>
			<span class="wrap-break-word">{errorMessage}</span>
			<button
				type="button"
				onclick={() => (errorMessage = null)}
				class="shrink-0 cursor-pointer text-xs font-semibold text-red-600 hover:text-red-800"
			>
				Dismiss
			</button>
		</div>
	{/if}

	{#if statusMessage}
		<div
			class="mb-3 flex flex-wrap items-center justify-between gap-2 rounded-xl border border-emerald-200 bg-emerald-50 px-4 py-2.5 text-xs text-emerald-800 sm:text-sm"
		>
			<span class="min-w-0 flex-1">{statusMessage}</span>
			<div class="flex shrink-0 items-center gap-3">
				{#if result}
					<button
						type="button"
						onclick={scrollToResult}
						class="cursor-pointer text-xs font-semibold text-emerald-800 underline underline-offset-2 hover:text-emerald-950"
					>
						Preview
					</button>
					<button
						type="button"
						onclick={() => result && triggerDownload(result.url, result.filename)}
						class="cursor-pointer rounded-md bg-emerald-700 px-2.5 py-1 text-xs font-semibold text-white transition hover:bg-emerald-800"
					>
						Download
					</button>
				{/if}
				<button
					type="button"
					onclick={() => (statusMessage = null)}
					class="cursor-pointer text-xs font-semibold text-emerald-700 hover:text-emerald-900"
				>
					Dismiss
				</button>
			</div>
		</div>
	{/if}

	{#if !sourceFile}
		<!-- Empty Dropzone -->
		<button
			type="button"
			onclick={() => fileInputEl?.click()}
			ondragover={(e) => {
				e.preventDefault();
				isDragging = true;
			}}
			ondragleave={() => (isDragging = false)}
			ondrop={(e) => {
				e.preventDefault();
				isDragging = false;
				handleIncomingFile(e.dataTransfer?.files ?? null);
			}}
			class="flex w-full cursor-pointer flex-col items-center justify-center rounded-2xl border-2 border-dashed px-6 py-16 text-center transition {isDragging
				? 'border-indigo-500 bg-indigo-50'
				: 'border-slate-300 bg-white hover:border-indigo-400 hover:bg-slate-50/80'}"
		>
			<div
				class="mb-4 flex h-14 w-14 items-center justify-center rounded-2xl bg-indigo-50 text-indigo-600 ring-1 ring-inset ring-indigo-600/15"
			>
				<svg
					xmlns="http://www.w3.org/2000/svg"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
					class="h-7 w-7"
					aria-hidden="true"
				>
					<rect width="18" height="18" x="3" y="3" rx="2" />
					<path d="m10 8 6 4-6 4Z" />
				</svg>
			</div>
			<p class="text-base font-semibold text-slate-800">Drop a video or audio file here</p>
			<p class="mt-1.5 text-xs text-slate-500">
				MP4, MOV, WebM, MKV, MP3, WAV, M4A, OGG, FLAC · Best suited for short clips under ~150 MB
			</p>
		</button>

		<div class="mt-6 grid grid-cols-1 gap-3 sm:grid-cols-3">
			<div class="rounded-xl border border-slate-200 bg-white p-4 shadow-sm">
				<p class="text-xs font-semibold text-slate-900">Multi-Threaded WASM</p>
				<p class="mt-1 text-[11px] leading-relaxed text-slate-500">
					Uses SharedArrayBuffer via COOP/COEP headers for faster encoding, with automatic
					single-thread fallback.
				</p>
			</div>
			<div class="rounded-xl border border-slate-200 bg-white p-4 shadow-sm">
				<p class="text-xs font-semibold text-slate-900">Self-Hosted Same-Origin</p>
				<p class="mt-1 text-[11px] leading-relaxed text-slate-500">
					FFmpeg core binaries are copied on build and served from your own domain—no third-party CDN
					dependencies.
				</p>
			</div>
			<div class="rounded-xl border border-slate-200 bg-white p-4 shadow-sm">
				<p class="text-xs font-semibold text-slate-900">5 Local Workflows</p>
				<p class="mt-1 text-[11px] leading-relaxed text-slate-500">
					Trim (stream copy or re-encode), Compress MP4, Convert WebM (VP8/VP9), Video to GIF, and
					Audio Export.
				</p>
			</div>
		</div>
	{:else}
		<!-- Active Workspace (Drag-and-drop anywhere to replace file) -->
		<div
			role="region"
			aria-label="Media converter workspace"
			ondragenter={onWorkspaceDragEnter}
			ondragover={onWorkspaceDragOver}
			ondragleave={onWorkspaceDragLeave}
			ondrop={onWorkspaceDrop}
			class="relative space-y-4"
		>
			{#if isDragging}
				<div
					class="pointer-events-none fixed inset-4 z-40 flex items-center justify-center rounded-2xl border-2 border-dashed border-indigo-500 bg-indigo-50/90 backdrop-blur-[2px]"
				>
					<div class="rounded-xl bg-white px-6 py-4 text-center shadow-lg ring-1 ring-indigo-200">
						<p class="text-sm font-bold text-indigo-700">Drop file to replace current media</p>
						<p class="mt-0.5 text-xs text-slate-500">Current settings and trim range will reset</p>
					</div>
				</div>
			{/if}

			<!-- Compact File Summary Header -->
			<div
				class="flex flex-wrap items-center justify-between gap-3 rounded-xl border border-slate-200 bg-white px-4 py-2.5 shadow-xs"
			>
				<div class="flex min-w-0 flex-1 items-center gap-3">
					<span
						class="shrink-0 rounded-md bg-indigo-50 px-2 py-1 text-[10px] font-bold tracking-wide text-indigo-700 uppercase ring-1 ring-inset ring-indigo-600/20"
					>
						{mediaKind}
					</span>
					<div class="min-w-0 flex-1">
						<p class="truncate text-sm font-semibold text-slate-900" title={sourceFile.name}>
							{sourceFile.name}
						</p>
						<p class="flex flex-wrap items-center gap-x-2 text-[11px] text-slate-500 tabular-nums">
							<span>{formatBytes(sourceFile.size)}</span>
							{#if durationSec > 0}
								<span>·</span>
								<span>{formatTimestamp(durationSec)}</span>
							{/if}
							{#if videoWidth > 0 && videoHeight > 0}
								<span>·</span>
								<span>{videoWidth}×{videoHeight}</span>
							{/if}
						</p>
					</div>
				</div>

				<div class="flex shrink-0 items-center gap-2">
					<span
						title={coiEnabled
							? 'Cross-Origin Isolated: Multi-thread WASM enabled'
							: 'Single-thread WASM mode'}
						class="hidden items-center gap-1.5 rounded-full px-2.5 py-1 text-[11px] font-medium ring-1 ring-inset sm:inline-flex {engineStatus ===
						'error'
							? 'bg-red-50 text-red-700 ring-red-600/20'
							: coiEnabled
								? 'bg-emerald-50 text-emerald-700 ring-emerald-600/20'
								: 'bg-amber-50 text-amber-700 ring-amber-600/20'}"
					>
						<span
							class="h-1.5 w-1.5 rounded-full {engineStatus === 'loading'
								? 'animate-pulse bg-indigo-500'
								: engineStatus === 'error'
									? 'bg-red-500'
									: coiEnabled
										? 'bg-emerald-500'
										: 'bg-amber-500'}"
						></span>
						{#if engineStatus === 'loading'}
							Loading...
						{:else if engineStatus === 'ready'}
							{activeThreadMode === 'mt' ? 'MT Ready' : 'ST Ready'}
						{:else if engineStatus === 'error'}
							Engine Error
						{:else}
							{coiEnabled ? 'MT Available' : 'ST Mode'}
						{/if}
					</span>

					<button
						type="button"
						disabled={isProcessing}
						onclick={() => fileInputEl?.click()}
						class="cursor-pointer rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-xs font-semibold text-slate-700 transition hover:bg-slate-50 disabled:cursor-not-allowed disabled:opacity-50"
					>
						Replace File
					</button>
					<button
						type="button"
						disabled={isProcessing}
						onclick={resetWorkspace}
						class="cursor-pointer rounded-lg border border-slate-200 bg-slate-50 px-3 py-1.5 text-xs font-semibold text-slate-600 transition hover:border-red-200 hover:bg-red-50 hover:text-red-700 disabled:cursor-not-allowed disabled:opacity-50"
					>
						Clear
					</button>
				</div>
			</div>

			<!-- Two-Column Studio Grid (Fits Above the Fold on Desktop) -->
			<div class="grid grid-cols-1 items-start gap-4 lg:grid-cols-12">
				<!-- Left Column: Preview Player + Interactive Trim -->
				<div
					class="overflow-hidden rounded-xl border border-slate-200 bg-white shadow-xs lg:col-span-7"
				>
					<!-- Media Preview Area -->
					{#if sourceUrl && !previewUnsupported}
						{#if mediaKind === 'video'}
							<div class="flex items-center justify-center bg-slate-950">
								<!-- svelte-ignore a11y_media_has_caption -->
								<video
									bind:this={mediaEl}
									src={sourceUrl}
									controls
									preload="metadata"
									onloadedmetadata={handleMetadataLoaded}
									ontimeupdate={handleTimeUpdate}
									onpause={() => (isPreviewingClip = false)}
									onended={() => (isPreviewingClip = false)}
									onerror={() => (previewUnsupported = true)}
									class="max-h-90 w-full object-contain"
								></video>
							</div>
						{:else}
							<div
								class="flex flex-col items-center justify-center gap-4 bg-linear-to-br from-slate-50 to-indigo-50/40 px-5 py-10"
							>
								<div
									class="flex h-16 w-16 items-center justify-center rounded-2xl bg-white text-indigo-600 shadow-sm ring-1 ring-indigo-100"
								>
									<svg
										xmlns="http://www.w3.org/2000/svg"
										viewBox="0 0 24 24"
										fill="none"
										stroke="currentColor"
										stroke-width="2"
										stroke-linecap="round"
										stroke-linejoin="round"
										class="h-8 w-8"
										aria-hidden="true"
									>
										<path d="M9 18V5l12-2v13" />
										<circle cx="6" cy="18" r="3" />
										<circle cx="18" cy="16" r="3" />
									</svg>
								</div>
								<audio
									bind:this={mediaEl}
									src={sourceUrl}
									controls
									preload="metadata"
									onloadedmetadata={handleMetadataLoaded}
									ontimeupdate={handleTimeUpdate}
									onpause={() => (isPreviewingClip = false)}
									onended={() => (isPreviewingClip = false)}
									onerror={() => (previewUnsupported = true)}
									class="w-full max-w-md"
								></audio>
							</div>
						{/if}
					{:else}
						<div class="bg-slate-50 px-5 py-12 text-center">
							<p class="text-sm font-medium text-slate-700">Preview unavailable in browser</p>
							<p class="mt-1 text-xs text-slate-500">
								This container or codec cannot play natively here, but FFmpeg can still convert it.
							</p>
						</div>
					{/if}

					<!-- Trim Range Section -->
					<div class="border-t border-slate-100 p-4">
						<div class="mb-3 flex flex-wrap items-center justify-between gap-2">
							<div class="flex items-center gap-2">
								<h2 class="text-xs font-bold tracking-wide text-slate-800 uppercase">Trim Range</h2>
								{#if durationSec > 0}
									<span
										class="rounded-full px-2 py-0.5 text-[11px] font-semibold tabular-nums {isTrimmed
											? 'bg-indigo-50 text-indigo-700 ring-1 ring-inset ring-indigo-600/20'
											: 'bg-slate-100 text-slate-600'}"
									>
										{isTrimmed ? `Clip: ${formatTimestamp(clipDurationSec)}` : 'Full length'}
									</span>
								{/if}
							</div>

							<div class="flex items-center gap-1.5">
								{#if !previewUnsupported && durationSec > 0}
									<button
										type="button"
										disabled={isProcessing}
										onclick={() => seekTo(trimStartSec)}
										title="Jump to Start"
										class="cursor-pointer rounded-md border border-slate-200 bg-white px-2 py-1 text-[11px] font-medium text-slate-600 transition hover:bg-slate-50 hover:text-slate-900 disabled:opacity-40"
									>
										⏮ Start
									</button>
									<button
										type="button"
										disabled={isProcessing}
										onclick={previewTrim}
										class="cursor-pointer rounded-md border px-2.5 py-1 text-[11px] font-semibold transition disabled:opacity-40 {isPreviewingClip
											? 'border-indigo-600 bg-indigo-600 text-white'
											: 'border-indigo-200 bg-indigo-50 text-indigo-700 hover:bg-indigo-100'}"
									>
										{isPreviewingClip ? '⏸ Stop' : '▶ Preview Clip'}
									</button>
									<button
										type="button"
										disabled={isProcessing}
										onclick={() => seekTo(trimEndSec)}
										title="Jump to End"
										class="cursor-pointer rounded-md border border-slate-200 bg-white px-2 py-1 text-[11px] font-medium text-slate-600 transition hover:bg-slate-50 hover:text-slate-900 disabled:opacity-40"
									>
										End ⏭
									</button>
								{/if}
								{#if isTrimmed}
									<button
										type="button"
										disabled={isProcessing}
										onclick={resetTrim}
										class="ml-1 cursor-pointer text-[11px] font-semibold text-indigo-600 hover:text-indigo-700 disabled:opacity-40"
									>
										Reset
									</button>
								{/if}
							</div>
						</div>

						<!-- Interactive Dual-Thumb Visual Timeline -->
						{#if !previewUnsupported && durationSec > 0}
							<div class="relative mb-3 flex h-7 items-center select-none">
								<!-- Track background -->
								<div class="relative h-2.5 w-full overflow-hidden rounded-full bg-slate-200">
									<!-- Active kept range -->
									<div
										class="absolute inset-y-0 bg-indigo-500"
										style="left: {startPct}%; width: {Math.max(0, endPct - startPct)}%;"
									></div>
									<!-- Playhead needle -->
									<div
										class="absolute inset-y-0 w-0.5 bg-slate-900"
										style="left: {playheadPct}%;"
									></div>
								</div>

								<!-- Start thumb input -->
								<input
									type="range"
									min="0"
									max={durationSec}
									step={sliderStep}
									value={trimStartSec}
									oninput={handleStartSlider}
									disabled={isProcessing}
									aria-label="Trim start time"
									class="trim-slider absolute inset-0 h-full w-full {startPct > 85
										? 'z-20'
										: 'z-10'}"
								/>

								<!-- End thumb input -->
								<input
									type="range"
									min="0"
									max={durationSec}
									step={sliderStep}
									value={trimEndSec || durationSec}
									oninput={handleEndSlider}
									disabled={isProcessing}
									aria-label="Trim end time"
									class="trim-slider absolute inset-0 h-full w-full {startPct > 85
										? 'z-10'
										: 'z-20'}"
								/>
							</div>
						{/if}

						<!-- Exact Timestamp Inputs -->
						<div class="grid grid-cols-1 gap-3 sm:grid-cols-2">
							<div class="rounded-lg border border-slate-200 bg-slate-50/70 px-3 py-2">
								<div class="mb-1 flex items-center justify-between">
									<label for="trim-start" class="text-[11px] font-semibold text-slate-600">
										Start (MM:SS.s)
									</label>
									{#if !previewUnsupported}
										<button
											type="button"
											disabled={isProcessing}
											onclick={setStartFromPlayer}
											class="cursor-pointer text-[11px] font-semibold text-indigo-600 hover:text-indigo-700 disabled:opacity-40"
										>
											Set Current
										</button>
									{/if}
								</div>
								<input
									id="trim-start"
									type="text"
									bind:value={trimStartInput}
									onblur={applyStartInput}
									onkeydown={(e) => {
										if (e.key === 'Enter') applyStartInput();
									}}
									disabled={isProcessing}
									class="w-full rounded-md border border-slate-300 bg-white px-2.5 py-1 font-mono text-xs text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500/15 disabled:bg-slate-100"
								/>
							</div>

							<div class="rounded-lg border border-slate-200 bg-slate-50/70 px-3 py-2">
								<div class="mb-1 flex items-center justify-between">
									<label for="trim-end" class="text-[11px] font-semibold text-slate-600">
										End (MM:SS.s)
									</label>
									{#if !previewUnsupported}
										<button
											type="button"
											disabled={isProcessing}
											onclick={setEndFromPlayer}
											class="cursor-pointer text-[11px] font-semibold text-indigo-600 hover:text-indigo-700 disabled:opacity-40"
										>
											Set Current
										</button>
									{/if}
								</div>
								<input
									id="trim-end"
									type="text"
									bind:value={trimEndInput}
									onblur={applyEndInput}
									onkeydown={(e) => {
										if (e.key === 'Enter') applyEndInput();
									}}
									disabled={isProcessing}
									class="w-full rounded-md border border-slate-300 bg-white px-2.5 py-1 font-mono text-xs text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500/15 disabled:bg-slate-100"
								/>
							</div>
						</div>
					</div>
				</div>

				<!-- Right Column: Output Settings & Primary Action -->
				<div class="rounded-xl border border-slate-200 bg-white p-4 shadow-xs lg:col-span-5">
					<!-- Step 1: Mode Selector -->
					<div>
						<h2 class="mb-2 text-xs font-bold tracking-wide text-slate-800 uppercase">
							Output Mode
						</h2>
						<div class="grid grid-cols-2 gap-2">
							{#each MODE_TABS as tab, idx (tab.id)}
								<button
									type="button"
									disabled={Boolean(tab.videoOnly && mediaKind === 'audio') || isProcessing}
									onclick={() => (mode = tab.id)}
									class="cursor-pointer rounded-lg border px-3 py-2 text-left transition disabled:cursor-not-allowed disabled:opacity-40 {idx ===
									MODE_TABS.length - 1
										? 'col-span-2'
										: ''} {mode === tab.id
										? 'border-indigo-600 bg-indigo-600 text-white shadow-xs'
										: 'border-slate-200 bg-white text-slate-700 hover:border-slate-300 hover:bg-slate-50'}"
								>
									<span class="block text-xs font-semibold">{tab.label}</span>
									<span
										class="block text-[10px] {mode === tab.id
											? 'text-indigo-100'
											: 'text-slate-400'}"
									>
										{tab.hint}
									</span>
								</button>
							{/each}
						</div>
					</div>

					<!-- Step 2: Dynamic Mode Options -->
					<div class="mt-4 border-t border-slate-100 pt-4">
						<h3 class="mb-2.5 text-xs font-bold tracking-wide text-slate-800 uppercase">
							Settings
						</h3>

						{#if mode === 'trim'}
							<div class="space-y-2">
								<label
									class="flex cursor-pointer items-start gap-2.5 rounded-lg border p-2.5 text-xs transition {trimFastCopy
										? 'border-indigo-500 bg-indigo-50/50 text-slate-900'
										: 'border-slate-200 bg-white text-slate-700 hover:bg-slate-50'}"
								>
									<input
										type="radio"
										name="trim-strategy"
										checked={trimFastCopy}
										onchange={() => (trimFastCopy = true)}
										disabled={isProcessing}
										class="mt-0.5 text-indigo-600 focus:ring-indigo-500"
									/>
									<span>
										<strong class="block">Fast Stream Copy</strong>
										<span class="text-[11px] text-slate-500">
											Instant, zero quality loss (cuts at nearest keyframe)
										</span>
									</span>
								</label>

								<label
									class="flex cursor-pointer items-start gap-2.5 rounded-lg border p-2.5 text-xs transition {!trimFastCopy
										? 'border-indigo-500 bg-indigo-50/50 text-slate-900'
										: 'border-slate-200 bg-white text-slate-700 hover:bg-slate-50'}"
								>
									<input
										type="radio"
										name="trim-strategy"
										checked={!trimFastCopy}
										onchange={() => (trimFastCopy = false)}
										disabled={isProcessing}
										class="mt-0.5 text-indigo-600 focus:ring-indigo-500"
									/>
									<span>
										<strong class="block">Re-encode</strong>
										<span class="text-[11px] text-slate-500">
											Frame-accurate cut, takes longer to process
										</span>
									</span>
								</label>
							</div>
						{:else if mode === 'compress-mp4' || mode === 'convert-webm'}
							<div class="grid grid-cols-2 gap-3">
								{#if mode === 'convert-webm'}
									<div class="col-span-2">
										<label for="webm-codec" class="mb-1 block text-xs font-medium text-slate-600">
											WebM Codec
										</label>
										<select
											id="webm-codec"
											bind:value={webmCodec}
											disabled={isProcessing}
											class="w-full rounded-lg border border-slate-300 bg-white px-2.5 py-2 text-xs text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500/15"
										>
											<option value="vp8">VP8 (Faster WASM)</option>
											<option value="vp9">VP9 (Smaller File)</option>
										</select>
									</div>
								{/if}

								<div>
									<label for="video-quality" class="mb-1 block text-xs font-medium text-slate-600">
										Quality Preset
									</label>
									<select
										id="video-quality"
										bind:value={quality}
										disabled={isProcessing}
										class="w-full rounded-lg border border-slate-300 bg-white px-2.5 py-2 text-xs text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500/15"
									>
										<option value="light">Light (Higher)</option>
										<option value="balanced">Balanced</option>
										<option value="small">Small (Max)</option>
									</select>
								</div>

								<div>
									<label for="video-res" class="mb-1 block text-xs font-medium text-slate-600">
										Max Resolution
									</label>
									<select
										id="video-res"
										bind:value={resolution}
										disabled={isProcessing}
										class="w-full rounded-lg border border-slate-300 bg-white px-2.5 py-2 text-xs text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500/15"
									>
										<option value="original">Original</option>
										<option value="1080p">1080p</option>
										<option value="720p">720p</option>
										<option value="480p">480p</option>
									</select>
								</div>

								<label
									class="col-span-2 flex cursor-pointer items-center gap-2 rounded-lg border border-slate-200 bg-slate-50/70 px-3 py-2 text-xs text-slate-700"
								>
									<input
										type="checkbox"
										bind:checked={muteAudio}
										disabled={isProcessing}
										class="h-3.5 w-3.5 rounded border-slate-300 text-indigo-600 focus:ring-indigo-500"
									/>
									<span>Mute / strip audio track</span>
								</label>
							</div>

							{#if mode === 'convert-webm' && webmCodec === 'vp9'}
								<p class="mt-2.5 rounded-lg bg-amber-50 px-3 py-2 text-[11px] text-amber-800">
									VP9 produces smaller files than VP8 but encodes noticeably slower in WASM. Trim
									long videos first for best speed.
								</p>
							{/if}
						{:else if mode === 'video-to-gif'}
							<div class="grid grid-cols-2 gap-3">
								<div>
									<label for="gif-fps" class="mb-1 block text-xs font-medium text-slate-600">
										Frame Rate
									</label>
									<select
										id="gif-fps"
										bind:value={gifFps}
										disabled={isProcessing}
										class="w-full rounded-lg border border-slate-300 bg-white px-2.5 py-2 text-xs text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500/15"
									>
										<option value={10}>10 FPS</option>
										<option value={12}>12 FPS (Balanced)</option>
										<option value={15}>15 FPS</option>
										<option value={20}>20 FPS</option>
										<option value={24}>24 FPS</option>
									</select>
								</div>

								<div>
									<label for="gif-width" class="mb-1 block text-xs font-medium text-slate-600">
										Max Width
									</label>
									<select
										id="gif-width"
										bind:value={gifWidth}
										disabled={isProcessing}
										class="w-full rounded-lg border border-slate-300 bg-white px-2.5 py-2 text-xs text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500/15"
									>
										<option value={320}>320 px (Tiny)</option>
										<option value={480}>480 px (Standard)</option>
										<option value={640}>640 px (Sharp)</option>
									</select>
								</div>

								<label
									class="col-span-2 flex cursor-pointer items-center gap-2 rounded-lg border border-slate-200 bg-slate-50/70 px-3 py-2 text-xs text-slate-700"
								>
									<input
										type="checkbox"
										bind:checked={gifLoopOnce}
										disabled={isProcessing}
										class="h-3.5 w-3.5 rounded border-slate-300 text-indigo-600 focus:ring-indigo-500"
									/>
									<span>Play once (no loop)</span>
								</label>
							</div>
						{:else if mode === 'extract-audio'}
							<div class="grid grid-cols-2 gap-3">
								<div class={audioFormat === 'wav' ? 'col-span-2' : ''}>
									<label for="audio-fmt" class="mb-1 block text-xs font-medium text-slate-600">
										Output Format
									</label>
									<select
										id="audio-fmt"
										bind:value={audioFormat}
										disabled={isProcessing}
										class="w-full rounded-lg border border-slate-300 bg-white px-2.5 py-2 text-xs text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500/15"
									>
										<option value="mp3">MP3 (Universal)</option>
										<option value="m4a">M4A / AAC (Compact)</option>
										<option value="wav">WAV (Lossless PCM)</option>
									</select>
								</div>

								{#if audioFormat !== 'wav'}
									<div>
										<label for="audio-br" class="mb-1 block text-xs font-medium text-slate-600">
											Audio Bitrate
										</label>
										<select
											id="audio-br"
											bind:value={audioBitrate}
											disabled={isProcessing}
											class="w-full rounded-lg border border-slate-300 bg-white px-2.5 py-2 text-xs text-slate-900 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500/15"
										>
											<option value="128k">128 kbps</option>
											<option value="192k">192 kbps</option>
											<option value="320k">320 kbps</option>
										</select>
									</div>
								{/if}
							</div>
						{/if}
					</div>

					<!-- Step 3: Filename & Action -->
					<div class="mt-4 space-y-3 border-t border-slate-100 pt-4">
						<div>
							<label for="output-name" class="mb-1 block text-xs font-medium text-slate-600">
								Output Filename
							</label>
							<div
								class="flex overflow-hidden rounded-lg border border-slate-300 bg-white transition focus-within:border-indigo-500 focus-within:ring-2 focus-within:ring-indigo-500/15"
							>
								<input
									id="output-name"
									type="text"
									bind:value={customBaseName}
									disabled={isProcessing}
									placeholder={defaultBaseName(sourceFile.name, mode)}
									title={resolvedOutputName}
									class="min-w-0 flex-1 border-0 bg-transparent px-3 py-2 text-xs text-slate-900 focus:outline-none disabled:bg-slate-50"
								/>
								<span
									class="flex shrink-0 items-center border-l border-slate-200 bg-slate-50 px-2.5 font-mono text-[11px] font-medium text-slate-600"
								>
									{outputExtension}
								</span>
							</div>
						</div>

						{#if isProcessing}
							<div class="space-y-2 rounded-lg border border-indigo-100 bg-indigo-50/50 p-3">
								<div class="flex items-center justify-between text-xs font-medium text-slate-700">
									<span class="truncate pr-2">{progressLabel}</span>
									<span class="shrink-0 font-bold text-indigo-700 tabular-nums">
										{progressPercent}%
									</span>
								</div>
								<div class="h-2 w-full overflow-hidden rounded-full bg-indigo-100">
									<div
										style="width: {progressPercent}%;"
										class="h-full rounded-full bg-indigo-600 transition-all duration-150"
									></div>
								</div>
								<button
									type="button"
									onclick={handleCancel}
									class="w-full cursor-pointer rounded-lg border border-red-300 bg-white px-4 py-1.5 text-xs font-semibold text-red-700 transition hover:bg-red-50"
								>
									Cancel Conversion
								</button>
							</div>
						{:else}
							<button
								type="button"
								onclick={() => void startConversion()}
								class="flex w-full cursor-pointer items-center justify-center gap-2 rounded-lg bg-indigo-600 px-5 py-2.5 text-sm font-semibold text-white shadow-sm transition hover:bg-indigo-700 active:scale-[0.99]"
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
									<path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
									<polyline points="7 10 12 15 17 10" />
									<line x1="12" x2="12" y1="15" y2="3" />
								</svg>
								{actionButtonLabel}
							</button>
						{/if}
					</div>
				</div>
			</div>

			<!-- Output Result Card -->
			{#if result}
				<div
					bind:this={resultSectionEl}
					class="rounded-xl border border-emerald-200 bg-emerald-50/70 p-4 sm:p-5"
				>
					<div class="flex flex-wrap items-center justify-between gap-3">
						<div class="min-w-0">
							<p class="truncate text-sm font-semibold text-emerald-950">{result.filename}</p>
							<p class="mt-0.5 text-xs text-emerald-800 tabular-nums">
								{formatBytes(result.originalSize)} → {formatBytes(result.outputSize)}
								<span
									class="ml-1 rounded px-1.5 py-0.5 text-[10px] font-semibold {sizeChangeIsSmaller
										? 'bg-emerald-200/80 text-emerald-900'
										: 'bg-amber-100 text-amber-800'}"
								>
									{sizeChangeLabel}
								</span>
								· {formatElapsed(result.elapsedMs)} · {result.threadMode === 'mt' ? 'MT' : 'ST'}
							</p>
						</div>
						<button
							type="button"
							onclick={() => result && triggerDownload(result.url, result.filename)}
							class="cursor-pointer rounded-lg bg-emerald-700 px-4 py-2 text-xs font-semibold text-white shadow-xs transition hover:bg-emerald-800"
						>
							Download Again
						</button>
					</div>

					<div class="mt-4">
						{#if result.mediaKind === 'image'}
							<img
								src={result.url}
								alt={result.filename}
								class="mx-auto max-h-80 rounded-lg border border-emerald-200 bg-white object-contain"
							/>
						{:else if result.mediaKind === 'audio'}
							<audio src={result.url} controls class="w-full"></audio>
						{:else}
							<!-- svelte-ignore a11y_media_has_caption -->
							<video
								src={result.url}
								controls
								class="mx-auto max-h-80 w-full rounded-lg bg-slate-950 object-contain"
							></video>
						{/if}
					</div>
				</div>
			{/if}

			<!-- Collapsible FFmpeg Logs -->
			<div class="rounded-xl border border-slate-200 bg-white shadow-xs">
				<div class="flex items-center justify-between px-4 py-2.5">
					<button
						type="button"
						onclick={() => (showLogs = !showLogs)}
						class="flex cursor-pointer items-center gap-2 text-xs font-semibold text-slate-700 hover:text-slate-900"
					>
						<span>{showLogs ? '▾' : '▸'}</span>
						<span>FFmpeg Console Logs ({logs.length})</span>
					</button>

					{#if showLogs && logs.length > 0}
						<div class="flex items-center gap-2">
							<button
								type="button"
								onclick={() => void copyLogs()}
								class="cursor-pointer text-[11px] font-medium text-indigo-600 hover:text-indigo-700"
							>
								{copyLogsDone ? 'Copied' : 'Copy'}
							</button>
							<button
								type="button"
								onclick={() => (logs = [])}
								class="cursor-pointer text-[11px] font-medium text-slate-500 hover:text-slate-700"
							>
								Clear
							</button>
						</div>
					{/if}
				</div>

				{#if showLogs}
					<div
						class="max-h-56 overflow-y-auto rounded-b-xl bg-slate-950 p-3 font-mono text-[11px] leading-relaxed text-slate-200"
					>
						{#if logs.length === 0}
							<p class="text-slate-500">No logs yet. Start a conversion to view FFmpeg output.</p>
						{:else}
							{#each logs as line, idx (`${idx}-${line.slice(0, 24)}`)}
								<div class="break-all whitespace-pre-wrap">{line}</div>
							{/each}
						{/if}
					</div>
				{/if}
			</div>
		</div>
	{/if}
</div>

<!-- Leave Confirmation Modal -->
{#if showLeaveModal}
	<div class="fixed inset-0 z-50 flex items-center justify-center p-4">
		<button
			type="button"
			tabindex="-1"
			aria-label="Cancel navigation"
			onclick={cancelLeave}
			class="fixed inset-0 cursor-default bg-slate-900/50 backdrop-blur-sm"
		></button>

		<div
			role="dialog"
			aria-modal="true"
			aria-labelledby="leave-modal-title"
			class="relative z-10 w-full max-w-md rounded-2xl border border-slate-200 bg-white p-6 shadow-xl"
		>
			<div class="flex items-start gap-3">
				<div
					class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-amber-100 text-amber-600"
				>
					<svg
						xmlns="http://www.w3.org/2000/svg"
						viewBox="0 0 24 24"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
						class="h-5 w-5"
						aria-hidden="true"
					>
						<path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z" />
						<path d="M12 9v4" />
						<path d="M12 17h.01" />
					</svg>
				</div>

				<div class="flex-1">
					<h2 id="leave-modal-title" class="text-base font-bold text-slate-900">
						Leave converter and cancel active work?
					</h2>
					<p class="mt-1.5 text-sm leading-relaxed text-slate-600">
						Leaving this page will terminate any active FFmpeg job and clear your loaded media and
						converted output from memory.
					</p>
				</div>
			</div>

			<div class="mt-5 flex flex-wrap justify-end gap-2">
				<button
					type="button"
					onclick={cancelLeave}
					class="cursor-pointer rounded-lg border border-slate-300 bg-white px-4 py-2 text-xs font-semibold text-slate-700 transition hover:bg-slate-50"
				>
					Stay Here
				</button>
				<button
					type="button"
					onclick={confirmLeave}
					class="cursor-pointer rounded-lg bg-red-600 px-4 py-2 text-xs font-semibold text-white shadow-sm transition hover:bg-red-700"
				>
					Leave &amp; Clear
				</button>
			</div>
		</div>
	</div>
{/if}

<style>
	.trim-slider {
		pointer-events: none;
		-webkit-appearance: none;
		appearance: none;
		background: transparent;
	}

	.trim-slider::-webkit-slider-thumb {
		pointer-events: auto;
		-webkit-appearance: none;
		appearance: none;
		height: 16px;
		width: 16px;
		border-radius: 9999px;
		background: #ffffff;
		border: 2.5px solid #4f46e5;
		box-shadow: 0 1px 3px rgba(15, 23, 42, 0.25);
		cursor: ew-resize;
		transition: transform 0.12s ease;
	}

	.trim-slider::-webkit-slider-thumb:hover {
		transform: scale(1.12);
	}

	.trim-slider:disabled::-webkit-slider-thumb {
		border-color: #94a3b8;
		cursor: not-allowed;
	}

	.trim-slider::-moz-range-thumb {
		pointer-events: auto;
		height: 16px;
		width: 16px;
		border-radius: 9999px;
		background: #ffffff;
		border: 2.5px solid #4f46e5;
		box-shadow: 0 1px 3px rgba(15, 23, 42, 0.25);
		cursor: ew-resize;
		transition: transform 0.12s ease;
	}

	.trim-slider:disabled::-moz-range-thumb {
		border-color: #94a3b8;
		cursor: not-allowed;
	}
</style>
