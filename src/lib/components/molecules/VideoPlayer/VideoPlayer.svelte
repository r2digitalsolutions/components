<script lang="ts">
	import VolumeControl from '$lib/components/molecules/VolumeControl/VolumeControl.svelte';
	import Play from '@lucide/svelte/icons/play';
	import Pause from '@lucide/svelte/icons/pause';
	import Maximize2 from '@lucide/svelte/icons/maximize-2';
	import Minimize2 from '@lucide/svelte/icons/minimize-2';

	export interface VideoPlayerChapter {
		/** Texto del capítulo (se muestra en mayúsculas bajo la barra). */
		label: string;
		/** Segundo en el que empieza el capítulo. */
		start: number;
	}

	interface VideoPlayerProps {
		src?: string;
		poster?: string;
		title?: string;
		/** Hover thumbnail over the seek bar (YouTube-style). Default true. */
		preview?: boolean;
		/**
		 * Capítulos del vídeo. Con 2 o más se muestra la barra segmentada (un tramo por capítulo,
		 * clic = ir al inicio del capítulo) en lugar de la barra continua con miniatura.
		 */
		chapters?: readonly VideoPlayerChapter[];
		/** Duración conocida de antemano (dimensiona los segmentos antes de cargar metadatos). */
		duration?: number;
		/** Etiqueta accesible del grupo de capítulos. */
		chaptersLabel?: string;
		/** Reproduce al montar. Los navegadores lo exigen silenciado: usa `muted`. */
		autoplay?: boolean;
		loop?: boolean;
		muted?: boolean;
		class?: string;
		onplay?: () => void;
		onpause?: () => void;
	}

	let {
		src = '',
		poster,
		title = 'Video',
		preview = true,
		chapters = [],
		duration: durationHint = 0,
		chaptersLabel = 'Video chapters',
		autoplay = false,
		loop = false,
		muted = $bindable(false),
		class: className = '',
		onplay,
		onpause
	}: VideoPlayerProps = $props();

	let root = $state<HTMLDivElement | null>(null);
	let video = $state<HTMLVideoElement | null>(null);
	let previewVideo = $state<HTMLVideoElement | null>(null);
	let stageEl = $state<HTMLDivElement | null>(null);

	let playing = $state(false);
	let current = $state(0);
	let duration = $state(0);
	let volume = $state(1);
	let rootWidth = $state(0);
	let seeking = $state(false);
	let wasPlayingBeforeSeek = $state(false);
	let seekValue = $state(0);
	let scrubRaf = 0;
	let previewRaf = 0;
	let previewSeeking = false;
	let pendingPreviewTime = 0;
	let lastPreviewQueued = -1;
	let loadError = $state(false);

	let hoverVisible = $state(false);
	let hoverTime = $state(0);
	let hoverPct = $state(0);
	/** Bubble center (clamped inside stage). */
	let previewLeftPx = $state(0);
	/** Caret shift so the arrow stays above the scrub thumb at edges. */
	let caretOffsetPx = $state(0);
	let leaveTimer: ReturnType<typeof setTimeout> | null = null;

	let isFullscreen = $state(false);
	let controlsVisible = $state(true);
	let hideTimer: ReturnType<typeof setTimeout> | null = null;
	let clickTimer: ReturnType<typeof setTimeout> | null = null;

	const HIDE_MS = 2600;
	const PREVIEW_HALF = 68;
	const PREVIEW_PAD = 10;
	const CARET_MAX = PREVIEW_HALF - 14;

	const CHAPTERS_WIDE_PX = 512;

	const hasChapters = $derived(chapters.length > 1);
	const showPreview = $derived(preview && !hasChapters);
	const chapterWide = $derived(isFullscreen || rootWidth >= CHAPTERS_WIDE_PX);
	const total = $derived(duration || durationHint);
	const segments = $derived.by(() => {
		const list = [...chapters].sort((a, b) => a.start - b.start);
		return list.map((chapter, i) => {
			const end = list[i + 1]?.start ?? total;
			const length = total > 0 ? Math.max(end - chapter.start, 0.001) : 1;
			return { ...chapter, end, length };
		});
	});
	const activeChapter = $derived.by(() => {
		let found = 0;
		segments.forEach((segment, i) => {
			if (current >= segment.start) found = i;
		});
		return found;
	});
	const activeChapterLabel = $derived(segments[activeChapter]?.label ?? '');

	const progress = $derived(duration > 0 ? (seeking ? seekValue : current) / duration : 0);
	const bubblePct = $derived(
		seeking ? (duration > 0 ? (seekValue / duration) * 100 : 0) : hoverPct
	);
	const bubbleTime = $derived(seeking ? seekValue : hoverTime);
	/** Keep visible while hovering/seeking — never toggle on frame-ready (avoids flicker). */
	const showBubble = $derived(
		showPreview && duration > 0 && (hoverVisible || seeking) && !loadError
	);
	const showChrome = $derived(controlsVisible || !playing || seeking);

	function format(t: number) {
		if (!Number.isFinite(t) || t < 0) return '0:00';
		const m = Math.floor(t / 60);
		const s = Math.floor(t % 60);
		return `${m}:${String(s).padStart(2, '0')}`;
	}

	function clearHideTimer() {
		if (hideTimer) {
			clearTimeout(hideTimer);
			hideTimer = null;
		}
	}

	function clearLeaveTimer() {
		if (leaveTimer) {
			clearTimeout(leaveTimer);
			leaveTimer = null;
		}
	}

	function bumpControls() {
		controlsVisible = true;
		clearHideTimer();
		if (isFullscreen && playing && !seeking) {
			hideTimer = setTimeout(() => {
				controlsVisible = false;
			}, HIDE_MS);
		}
	}

	function placePreview(pct: number, track?: HTMLElement) {
		const stage = stageEl?.getBoundingClientRect();
		if (!stage || stage.width <= 0) return;

		let ideal: number;
		if (track) {
			const trackRect = track.getBoundingClientRect();
			ideal = trackRect.left - stage.left + (pct / 100) * trackRect.width;
		} else {
			ideal = (pct / 100) * stage.width;
		}

		const min = PREVIEW_HALF + PREVIEW_PAD;
		const max = Math.max(min, stage.width - PREVIEW_HALF - PREVIEW_PAD);
		const clamped = Math.min(Math.max(ideal, min), max);
		previewLeftPx = clamped;
		caretOffsetPx = Math.min(Math.max(ideal - clamped, -CARET_MAX), CARET_MAX);
	}

	function syncPreview(time: number) {
		if (!showPreview || !previewVideo || !Number.isFinite(time)) return;
		const clamped = Math.min(Math.max(time, 0), Math.max((duration || 0) - 0.05, 0));
		// Skip tiny moves / spam while a seek is in flight
		if (previewSeeking && Math.abs(clamped - pendingPreviewTime) < 0.2) return;
		if (Math.abs(clamped - lastPreviewQueued) < 0.12) return;
		pendingPreviewTime = clamped;
		lastPreviewQueued = clamped;
		cancelAnimationFrame(previewRaf);
		previewRaf = requestAnimationFrame(() => {
			if (!previewVideo) return;
			if (Math.abs(previewVideo.currentTime - clamped) <= 0.08) return;
			previewSeeking = true;
			previewVideo.currentTime = clamped;
		});
	}

	function onPreviewSeeked() {
		previewSeeking = false;
		// Catch up if the pointer moved while we were seeking
		if (Math.abs(pendingPreviewTime - (previewVideo?.currentTime ?? 0)) > 0.15) {
			syncPreview(pendingPreviewTime);
		}
	}

	function timeFromPointer(e: PointerEvent, el: HTMLElement) {
		const rect = el.getBoundingClientRect();
		if (rect.width <= 0 || duration <= 0) return 0;
		const ratio = Math.min(1, Math.max(0, (e.clientX - rect.left) / rect.width));
		hoverPct = ratio * 100;
		hoverTime = ratio * duration;
		placePreview(hoverPct, el);
		return hoverTime;
	}

	function toggle() {
		if (!video || loadError) return;
		if (video.paused) void video.play();
		else video.pause();
		bumpControls();
	}

	function onSeekPointerDown(e: PointerEvent) {
		if (!video || loadError) return;
		seeking = true;
		bumpControls();
		wasPlayingBeforeSeek = !video.paused;
		const track = (e.currentTarget as HTMLElement).closest('[data-seek-track]');
		if (track instanceof HTMLElement) {
			seekValue = timeFromPointer(e, track);
		} else {
			seekValue = video.currentTime;
			const pct = duration > 0 ? (seekValue / duration) * 100 : 0;
			placePreview(pct);
		}
		if (wasPlayingBeforeSeek) video.pause();
		syncPreview(seekValue);
	}

	function onSeekInput(e: Event) {
		const next = Number((e.currentTarget as HTMLInputElement).value);
		seekValue = next;
		if (duration > 0) hoverPct = (next / duration) * 100;
		hoverTime = next;
		const track = (e.currentTarget as HTMLElement).closest('[data-seek-track]');
		placePreview(hoverPct, track instanceof HTMLElement ? track : undefined);
		if (!video) return;
		cancelAnimationFrame(scrubRaf);
		scrubRaf = requestAnimationFrame(() => {
			if (video) video.currentTime = next;
		});
		syncPreview(next);
		bumpControls();
	}

	function onSeekPointerUp() {
		cancelAnimationFrame(scrubRaf);
		if (!video) {
			seeking = false;
			return;
		}
		video.currentTime = seekValue;
		current = seekValue;
		seeking = false;
		if (wasPlayingBeforeSeek) void video.play();
		wasPlayingBeforeSeek = false;
		bumpControls();
	}

	function seekToChapter(index: number) {
		const segment = segments[index];
		if (!video || !segment || loadError) return;
		const max = Math.max((total || segment.start) - 0.05, 0);
		const next = Math.min(Math.max(segment.start, 0), max);
		video.currentTime = next;
		current = next;
		if (video.ended) void video.play();
		bumpControls();
	}

	function chapterFill(index: number) {
		const segment = segments[index];
		const time = seeking ? seekValue : current;
		return Math.min(Math.max((time - segment.start) / segment.length, 0), 1) * 100;
	}

	function onTrackPointerMove(e: PointerEvent) {
		bumpControls();
		clearLeaveTimer();
		if (!showPreview || duration <= 0 || loadError) return;
		const el = e.currentTarget as HTMLElement;
		const t = timeFromPointer(e, el);
		hoverVisible = true;
		if (!seeking) syncPreview(t);
	}

	function onTrackPointerLeave() {
		if (seeking) return;
		clearLeaveTimer();
		// Short delay avoids flicker when the pointer briefly leaves the hit area
		leaveTimer = setTimeout(() => {
			hoverVisible = false;
			lastPreviewQueued = -1;
		}, 100);
	}

	async function toggleFullscreen() {
		if (!root) return;
		try {
			if (document.fullscreenElement === root) {
				await document.exitFullscreen();
			} else if (!document.fullscreenElement) {
				await root.requestFullscreen();
			}
		} catch {
			/* ignore unsupported / denied */
		}
		bumpControls();
	}

	function onStageClick() {
		if (loadError) return;
		// Single click = play/pause, double = fullscreen (YouTube-like)
		if (clickTimer) {
			clearTimeout(clickTimer);
			clickTimer = null;
			void toggleFullscreen();
			return;
		}
		clickTimer = setTimeout(() => {
			clickTimer = null;
			toggle();
		}, 220);
	}

	function onKeydown(e: KeyboardEvent) {
		if (e.target instanceof HTMLInputElement) return;
		if (e.key === ' ' || e.key === 'k' || e.key === 'K') {
			e.preventDefault();
			toggle();
		} else if (e.key === 'f' || e.key === 'F') {
			e.preventDefault();
			void toggleFullscreen();
		} else if (e.key === 'm' || e.key === 'M') {
			e.preventDefault();
			muted = !muted;
			bumpControls();
		} else if (e.key === 'ArrowLeft') {
			e.preventDefault();
			if (video) {
				video.currentTime = Math.max(0, video.currentTime - 5);
				current = video.currentTime;
			}
			bumpControls();
		} else if (e.key === 'ArrowRight') {
			e.preventDefault();
			if (video) {
				video.currentTime = Math.min(duration, video.currentTime + 5);
				current = video.currentTime;
			}
			bumpControls();
		}
	}

	function onFullscreenChange() {
		isFullscreen = !!root && document.fullscreenElement === root;
		bumpControls();
	}

	$effect(() => {
		if (!video) return;
		video.volume = muted ? 0 : volume;
		video.muted = muted;
	});

	$effect(() => {
		src;
		current = 0;
		duration = 0;
		seekValue = 0;
		seeking = false;
		hoverVisible = false;
		loadError = false;
		lastPreviewQueued = -1;
		previewSeeking = false;
	});

	$effect(() => {
		document.addEventListener('fullscreenchange', onFullscreenChange);
		return () => {
			document.removeEventListener('fullscreenchange', onFullscreenChange);
			clearHideTimer();
			clearLeaveTimer();
			if (clickTimer) clearTimeout(clickTimer);
		};
	});

	$effect(() => {
		playing;
		seeking;
		isFullscreen;
		bumpControls();
	});
</script>

<!-- svelte-ignore a11y_no_noninteractive_tabindex -->
<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
<div
	bind:this={root}
	bind:clientWidth={rootWidth}
	class={[
		'group/player overflow-hidden outline-none',
		isFullscreen
			? 'bg-black flex h-full w-full flex-col'
			: 'rounded-2xl border-border bg-surface-elevated shadow-sm border',
		isFullscreen && !showChrome && 'cursor-none',
		className
	]}
	tabindex="0"
	onkeydown={onKeydown}
	onpointermove={() => {
		if (isFullscreen) bumpControls();
	}}
	role="region"
	aria-label={title}
>
	<div
		class={['bg-zinc-950 relative overflow-hidden', isFullscreen ? 'min-h-0 flex-1' : '']}
		bind:this={stageEl}
	>
		<video
			bind:this={video}
			class={['w-full', isFullscreen ? 'h-full object-contain' : 'aspect-video object-cover']}
			{src}
			{poster}
			{autoplay}
			{loop}
			playsinline
			preload="metadata"
			onplay={() => {
				playing = true;
				onplay?.();
				bumpControls();
			}}
			onpause={() => {
				playing = false;
				onpause?.();
				bumpControls();
			}}
			ontimeupdate={() => {
				if (!seeking) current = video?.currentTime ?? 0;
			}}
			onloadedmetadata={() => {
				duration = video?.duration ?? 0;
				loadError = false;
			}}
			onerror={() => {
				loadError = true;
				duration = 0;
			}}
			onclick={onStageClick}
		>
			<track kind="captions" />
		</video>

		{#if loadError}
			<div
				class="inset-0 gap-1 bg-zinc-950 px-4 absolute flex flex-col items-center justify-center text-center"
			>
				<p class="text-sm font-medium text-white">No se pudo cargar el vídeo</p>
				<p class="text-white/50 truncate text-[11px]">{src}</p>
			</div>
		{:else if !playing && !seeking}
			<button
				type="button"
				class={[
					'inset-0 bg-black/25 hover:bg-black/35 absolute z-10 flex items-center justify-center transition',
					isFullscreen && !showChrome && 'opacity-0'
				]}
				onclick={(e) => {
					e.stopPropagation();
					toggle();
				}}
				aria-label="Play {title}"
			>
				<span
					class="h-14 w-14 bg-white/95 text-zinc-900 shadow-lg sm:h-16 sm:w-16 flex items-center justify-center rounded-full"
				>
					<Play class="h-6 w-6 sm:h-7 sm:w-7 translate-x-px" fill="currentColor" strokeWidth={0} />
				</span>
			</button>
		{/if}

		{#if showPreview}
			<div
				class={[
					'bottom-2 pointer-events-none absolute z-30 w-max -translate-x-1/2',
					showBubble && (!isFullscreen || showChrome) ? 'opacity-100' : 'opacity-0',
					isFullscreen && 'bottom-24'
				]}
				style:left="{previewLeftPx}px"
				aria-hidden="true"
			>
				<div class="sm:w-[8.5rem] flex w-[7.5rem] flex-col items-stretch">
					<div
						class="rounded-md bg-zinc-950 ring-white/25 relative overflow-hidden shadow-[0_8px_30px_rgb(0,0,0,0.45)] ring-1"
					>
						<video
							bind:this={previewVideo}
							{src}
							muted
							playsinline
							preload="auto"
							class="aspect-video sm:h-[4.75rem] block h-[4.25rem] w-full object-cover"
							onseeked={onPreviewSeeked}
						></video>
						<span
							class="inset-x-0 bottom-0 from-black/75 via-black/35 px-1.5 pb-1 pt-5 font-mono font-semibold text-white absolute bg-gradient-to-t to-transparent text-center text-[10px] tabular-nums"
						>
							{format(bubbleTime)}
						</span>
					</div>
					<!-- Caret tracks the scrub thumb, even when the bubble is edge-clamped -->
					<div class="relative h-[7px] w-full">
						<div
							class="top-0 h-0 w-0 border-t-zinc-950 absolute left-1/2 border-x-[6px] border-t-[7px] border-x-transparent"
							style:transform="translateX(calc(-50% + {caretOffsetPx}px))"
							style:filter="drop-shadow(0 1px 0 rgb(255 255 255 / 0.2))"
						></div>
					</div>
				</div>
			</div>
		{/if}

		<!-- Fullscreen overlay chrome (YouTube-like) -->
		{#if isFullscreen}
			<div
				class={[
					'inset-0 from-black/70 to-black/25 pointer-events-none absolute z-20 bg-gradient-to-t via-transparent transition-opacity duration-300',
					showChrome ? 'opacity-100' : 'opacity-0'
				]}
			></div>

			<div
				class={[
					'inset-x-0 top-0 px-4 py-3 absolute z-20 transition-opacity duration-300',
					showChrome ? 'opacity-100' : 'pointer-events-none opacity-0'
				]}
			>
				<p class="text-sm font-medium text-white drop-shadow truncate">{title}</p>
			</div>

			<div
				class={[
					'inset-x-0 bottom-0 space-y-2 px-3 pb-3 pt-8 sm:px-5 sm:pb-4 absolute z-20 transition-opacity duration-300',
					showChrome ? 'opacity-100' : 'pointer-events-none opacity-0'
				]}
			>
				{@render seekBar('fs')}
				<div class="gap-3 flex items-center justify-between">
					<div class="gap-1 flex items-center">
						<button
							type="button"
							class="h-10 w-10 text-white hover:bg-white/15 flex items-center justify-center rounded-full transition disabled:opacity-40"
							onclick={toggle}
							disabled={loadError}
							aria-label={playing ? 'Pause' : 'Play'}
						>
							{#if playing && !seeking}
								<Pause class="h-5 w-5" fill="currentColor" strokeWidth={0} />
							{:else}
								<Play class="h-5 w-5 translate-x-px" fill="currentColor" strokeWidth={0} />
							{/if}
						</button>
						<span class="font-mono text-xs text-white/90 tabular-nums">
							{format(seeking ? seekValue : current)} / {format(duration)}
						</span>
					</div>

					<div class="gap-1 flex items-center">
						<div
							class="[&_button]:text-white/90 [&_button:hover]:bg-white/15 [&_button:hover]:text-white [&_input]:accent-white"
						>
							<VolumeControl
								variant="compact"
								bind:value={volume}
								bind:muted
								disabled={loadError}
							/>
						</div>
						<button
							type="button"
							class="h-10 w-10 text-white hover:bg-white/15 flex items-center justify-center rounded-full transition"
							onclick={() => void toggleFullscreen()}
							aria-label="Exit fullscreen"
						>
							<Minimize2 class="h-5 w-5" strokeWidth={2} />
						</button>
					</div>
				</div>
			</div>
		{/if}
	</div>

	{#if !isFullscreen}
		<div class="space-y-2 border-border bg-surface-elevated px-3 py-2.5 border-t">
			<div class="gap-2 flex items-center justify-between">
				<p class="text-sm font-medium text-primary truncate">{title}</p>
				<span class="gap-2 flex shrink-0 items-center">
					{#if hasChapters && !chapterWide}
						<span
							class="font-semibold tracking-wide text-brand-500 max-w-[10rem] truncate text-[10px] uppercase"
						>
							{activeChapterLabel}
						</span>
					{/if}
					<span class="font-mono text-muted text-[10px] tabular-nums">
						{format(seeking ? seekValue : current)} / {format(duration)}
					</span>
				</span>
			</div>

			{@render seekBar('inline')}

			<div class="gap-2 flex items-center justify-between">
				<button
					type="button"
					class="h-9 w-9 rounded-lg text-secondary hover:bg-surface-overlay hover:text-primary flex items-center justify-center transition disabled:opacity-40"
					onclick={toggle}
					disabled={loadError}
					aria-label={playing ? 'Pause' : 'Play'}
				>
					{#if playing && !seeking}
						<Pause class="h-4 w-4" fill="currentColor" strokeWidth={0} />
					{:else}
						<Play class="h-4 w-4 translate-x-px" fill="currentColor" strokeWidth={0} />
					{/if}
				</button>

				<VolumeControl variant="compact" bind:value={volume} bind:muted disabled={loadError} />

				<button
					type="button"
					class="h-9 w-9 rounded-lg text-secondary hover:bg-surface-overlay hover:text-primary flex items-center justify-center transition"
					onclick={() => void toggleFullscreen()}
					aria-label="Fullscreen"
				>
					<Maximize2 class="h-4 w-4" strokeWidth={2} />
				</button>
			</div>
		</div>
	{/if}
</div>

{#snippet seekBar(tone: 'inline' | 'fs')}
	{#if hasChapters}
		<div role="group" aria-label={chaptersLabel} class="flex gap-[3px]">
			{#each segments as segment, i (segment.start)}
				<button
					type="button"
					class="group/seg min-w-0 pt-1 cursor-pointer text-left focus-visible:outline-none disabled:cursor-not-allowed"
					style:flex={`${segment.length} 1 0`}
					aria-label={segment.label || title}
					aria-current={i === activeChapter ? 'true' : undefined}
					title={segment.label}
					disabled={loadError}
					onclick={() => seekToChapter(i)}
				>
					<span
						class={[
							'h-1 group-hover/seg:h-1.5 group-focus-visible/seg:h-1.5 relative block overflow-hidden rounded-full transition-[height] duration-150 group-focus-visible/seg:ring-2',
							tone === 'fs'
								? 'bg-white/25 group-focus-visible/seg:ring-brand-400/60'
								: 'bg-surface-overlay group-focus-visible/seg:ring-brand-500/60'
						]}
					>
						<span
							class={['inset-y-0 left-0 absolute', tone === 'fs' ? 'bg-brand-400' : 'bg-brand-500']}
							style:width="{chapterFill(i)}%"
						></span>
					</span>
					{#if chapterWide}
						<span
							class={[
								'mt-2 font-semibold tracking-wide block truncate text-[11px] leading-none uppercase transition-colors',
								tone === 'fs'
									? i === activeChapter
										? 'text-white'
										: 'text-white/50 group-hover/seg:text-white/85'
									: i === activeChapter
										? 'text-primary'
										: 'text-muted group-hover/seg:text-secondary'
							]}
						>
							{segment.label}
						</span>
					{/if}
				</button>
			{/each}
		</div>
	{:else}
		<div
			class="py-1.5 relative"
			data-seek-track
			onpointermove={onTrackPointerMove}
			onpointerleave={onTrackPointerLeave}
			role="presentation"
		>
			<div class="h-1.5 relative">
				<div
					class={[
						'h-1.5 overflow-hidden rounded-full',
						tone === 'fs' ? 'bg-white/25' : 'bg-surface-overlay'
					]}
				>
					<div
						class={[
							'h-full rounded-full',
							tone === 'fs' ? 'bg-brand-400' : 'bg-brand-500',
							!seeking && 'transition-[width] duration-100'
						]}
						style:width="{progress * 100}%"
					></div>
				</div>
				{#if showBubble}
					<div
						class={[
							'h-3 w-3 shadow pointer-events-none absolute top-1/2 -translate-x-1/2 -translate-y-1/2 rounded-full ring-2',
							tone === 'fs'
								? 'bg-brand-400 ring-white'
								: 'bg-brand-500 ring-white dark:ring-zinc-900'
						]}
						style:left="{bubblePct}%"
					></div>
				{/if}
				<input
					type="range"
					min="0"
					max={duration || 0}
					step="0.05"
					value={seeking ? seekValue : current}
					onpointerdown={onSeekPointerDown}
					onpointerup={onSeekPointerUp}
					onpointercancel={onSeekPointerUp}
					onchange={onSeekPointerUp}
					oninput={onSeekInput}
					disabled={loadError || duration <= 0}
					class="inset-0 absolute h-full w-full cursor-pointer opacity-0 disabled:cursor-not-allowed"
					aria-label="Seek"
				/>
			</div>
		</div>
	{/if}
{/snippet}
