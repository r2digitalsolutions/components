<script lang="ts">
	import type { Component } from 'svelte';
	import Button from '../../atoms/Button/Button.svelte';

	export interface TourStep {
		id: string;
		/**
		 * CSS selector of the element to highlight. A list (`a, b`) highlights the first one that is
		 * visible, so one step can point at the desktop menu and at the phone bar. Leave it out (or
		 * when nothing matches) and the step shows centred, without a highlight.
		 */
		selector?: string;
		title: string;
		content: string;
		placement?: 'top' | 'bottom' | 'left' | 'right' | 'center';
		/** Optional icon shown next to the title. */
		icon?: Component<{ size?: number; class?: string }>;
	}

	export interface TourLabels {
		skip?: string;
		back?: string;
		next?: string;
		done?: string;
		/** Accessible name of the dialog. */
		dialog?: string;
		/** Step counter, e.g. `(n, total) => \`${n} de ${total}\``. */
		progress?: (n: number, total: number) => string;
	}

	type Placement = Exclude<NonNullable<TourStep['placement']>, 'center'>;

	interface TourProps {
		steps?: TourStep[];
		open?: boolean;
		current?: number;
		labels?: TourLabels;
		/** Tapping outside the card closes the tour (default true). */
		closeOnBackdrop?: boolean;
		class?: string;
		/** Called whenever the tour closes: skipped, Escape, or finished. */
		onclose?: () => void;
		/** Called only when the last step's button is pressed. */
		onfinish?: () => void;
		onchange?: (index: number) => void;
	}

	let {
		steps = [],
		open = $bindable(false),
		current = $bindable(0),
		labels = {},
		closeOnBackdrop = true,
		class: className = '',
		onclose,
		onfinish,
		onchange
	}: TourProps = $props();

	const PAD = 16;
	const GAP = 12;

	const text = $derived({
		skip: labels.skip ?? 'Skip',
		back: labels.back ?? 'Back',
		next: labels.next ?? 'Next',
		done: labels.done ?? 'Done',
		dialog: labels.dialog ?? 'Product tour',
		progress: labels.progress ?? ((n: number, total: number) => `${n}/${total}`)
	});

	let targetRect = $state<DOMRect | null>(null);
	let popEl = $state<HTMLDivElement | null>(null);
	let popTop = $state(0);
	let popLeft = $state(0);
	let ready = $state(false);
	let centered = $state(false);
	let resolvedPlacement = $state<Placement | 'center'>('bottom');

	const step = $derived(steps[current]);
	const last = $derived(current >= steps.length - 1);

	function visible(el: Element) {
		const r = el.getBoundingClientRect();
		if (r.width === 0 && r.height === 0) return false;
		const style = getComputedStyle(el);
		return style.visibility !== 'hidden' && style.display !== 'none';
	}

	/** Inside a fixed or sticky bar (a bottom nav, a header): scrolling the page would not bring it closer. */
	function pinned(el: Element) {
		for (let node: Element | null = el; node && node !== document.body; node = node.parentElement) {
			const position = getComputedStyle(node).position;
			if (position === 'fixed' || position === 'sticky') return true;
		}
		return false;
	}

	function findTarget(): Element | null {
		if (!step?.selector || step.placement === 'center') return null;
		try {
			return Array.from(document.querySelectorAll(step.selector)).find(visible) ?? null;
		} catch {
			return null;
		}
	}

	function measureTarget(scroll = false) {
		if (!step || typeof document === 'undefined') {
			targetRect = null;
			return;
		}
		const el = findTarget();
		if (el && scroll && !pinned(el)) {
			const r = el.getBoundingClientRect();
			if (r.top < 0 || r.bottom > window.innerHeight)
				el.scrollIntoView({ block: 'center', behavior: 'instant' });
		}
		targetRect = el?.getBoundingClientRect() ?? null;
	}

	function spaceFor(placement: Placement, rect: DOMRect) {
		const vw = window.innerWidth;
		const vh = window.innerHeight;
		if (placement === 'bottom') return vh - rect.bottom - GAP - PAD;
		if (placement === 'top') return rect.top - GAP - PAD;
		if (placement === 'right') return vw - rect.right - GAP - PAD;
		return rect.left - GAP - PAD;
	}

	function fits(placement: Placement, rect: DOMRect, popW: number, popH: number) {
		const need = placement === 'left' || placement === 'right' ? popW : popH;
		return spaceFor(placement, rect) >= need;
	}

	function pickPlacement(
		preferred: Placement,
		rect: DOMRect,
		popW: number,
		popH: number
	): Placement | 'center' {
		const opposite: Record<Placement, Placement> = {
			top: 'bottom',
			bottom: 'top',
			left: 'right',
			right: 'left'
		};
		if (fits(preferred, rect, popW, popH)) return preferred;
		if (fits(opposite[preferred], rect, popW, popH)) return opposite[preferred];
		const order: Placement[] = ['bottom', 'top', 'right', 'left'];
		return order.find((p) => fits(p, rect, popW, popH)) ?? 'center';
	}

	function rawPosition(placement: Placement, rect: DOMRect, popW: number, popH: number) {
		if (placement === 'top')
			return { top: rect.top - GAP - popH, left: rect.left + rect.width / 2 - popW / 2 };
		if (placement === 'left')
			return { top: rect.top + rect.height / 2 - popH / 2, left: rect.left - GAP - popW };
		if (placement === 'right')
			return { top: rect.top + rect.height / 2 - popH / 2, left: rect.right + GAP };
		return { top: rect.bottom + GAP, left: rect.left + rect.width / 2 - popW / 2 };
	}

	function clamp(value: number, min: number, max: number) {
		return Math.min(Math.max(value, min), Math.max(min, max));
	}

	function positionPopover() {
		if (!popEl || typeof window === 'undefined') return;
		const popW = popEl.offsetWidth || 320;
		const popH = popEl.offsetHeight || 160;
		const maxLeft = window.innerWidth - popW - PAD;
		const maxTop = window.innerHeight - popH - PAD;

		const placement = targetRect
			? pickPlacement((step?.placement as Placement) ?? 'bottom', targetRect, popW, popH)
			: 'center';
		centered = placement === 'center';
		if (placement === 'center') {
			popLeft = clamp((window.innerWidth - popW) / 2, PAD, maxLeft);
			popTop = clamp((window.innerHeight - popH) / 2, PAD, maxTop);
		} else {
			const raw = rawPosition(placement, targetRect!, popW, popH);
			popLeft = clamp(raw.left, PAD, maxLeft);
			popTop = clamp(raw.top, PAD, maxTop);
		}
		resolvedPlacement = placement;
		ready = true;
	}

	function refresh(scroll = false) {
		measureTarget(scroll);
		requestAnimationFrame(positionPopover);
	}
	const onViewport = () => refresh();

	$effect(() => {
		if (!open) {
			ready = false;
			return;
		}
		void current;
		void step;
		ready = false;
		refresh(true);
		// Targets that move after the step opens (a menu sliding in, fonts loading) are followed.
		const late = setTimeout(onViewport, 250);
		window.addEventListener('resize', onViewport);
		window.addEventListener('scroll', onViewport, true);
		return () => {
			clearTimeout(late);
			window.removeEventListener('resize', onViewport);
			window.removeEventListener('scroll', onViewport, true);
		};
	});

	$effect(() => {
		if (!open || !popEl) return;
		const ro = new ResizeObserver(() => positionPopover());
		ro.observe(popEl);
		return () => ro.disconnect();
	});

	$effect(() => {
		if (open && ready) popEl?.focus({ preventScroll: true });
	});

	function close() {
		open = false;
		onclose?.();
	}

	function next() {
		if (last) {
			onfinish?.();
			close();
			return;
		}
		current += 1;
		onchange?.(current);
	}

	function prev() {
		if (current <= 0) return;
		current -= 1;
		onchange?.(current);
	}

	function onKey(e: KeyboardEvent) {
		if (!open) return;
		if (e.key === 'Escape') {
			e.preventDefault();
			close();
		} else if (e.key === 'ArrowRight') next();
		else if (e.key === 'ArrowLeft') prev();
	}
</script>

<svelte:window onkeydown={onKey} />

{#if open && step}
	<div
		class={['inset-0 fixed z-[70]', className]}
		role="dialog"
		aria-modal="true"
		aria-label={text.dialog}
		data-tour-step={step.id}
	>
		<div
			class={['inset-0 absolute transition-colors', targetRect ? 'bg-transparent' : 'bg-black/55']}
			onclick={() => closeOnBackdrop && close()}
			role="presentation"
		></div>

		{#if targetRect}
			<div
				class="tour-spot rounded-xl ring-brand-400 pointer-events-none absolute ring-2"
				style:top="{targetRect.top - 4}px"
				style:left="{targetRect.left - 4}px"
				style:width="{targetRect.width + 8}px"
				style:height="{targetRect.height + 8}px"
			></div>
		{/if}

		<div
			bind:this={popEl}
			tabindex="-1"
			class={[
				'rounded-2xl border-border bg-surface-elevated p-4 shadow-xl absolute z-10 w-[min(100vw-2rem,22rem)] border outline-none',
				centered && 'sm:w-[26rem]',
				ready ? 'opacity-100' : 'opacity-0'
			]}
			style:top="{popTop}px"
			style:left="{popLeft}px"
			data-placement={resolvedPlacement}
		>
			<div class="gap-3 flex items-start">
				{#if step.icon}
					{@const Icon = step.icon}
					<span
						class="size-9 rounded-xl bg-brand-500/10 text-brand-600 dark:text-brand-300 flex shrink-0 items-center justify-center"
					>
						<Icon size={18} />
					</span>
				{/if}
				<div class="min-w-0">
					<p class="text-sm font-semibold text-primary">{step.title}</p>
					<p class="mt-1 text-sm text-secondary">{step.content}</p>
				</div>
			</div>
			{#if steps.length > 1}
				<div class="mt-3 gap-1 flex items-center" aria-hidden="true">
					{#each steps as s, i (s.id)}
						<span
							class={[
								'h-1.5 rounded-full transition-all',
								i === current ? 'w-4 bg-brand-500' : 'w-1.5 bg-border'
							]}
						></span>
					{/each}
				</div>
			{/if}
			<div class="mt-3 gap-2 flex items-center justify-between">
				{#if last}
					<span></span>
				{:else}
					<Button size="sm" variant="ghost" onclick={close}>{text.skip}</Button>
				{/if}
				<div class="gap-2 flex items-center">
					<span class="text-xs text-muted" aria-live="polite"
						>{text.progress(current + 1, steps.length)}</span
					>
					{#if current > 0}
						<Button size="sm" variant="secondary" onclick={prev}>{text.back}</Button>
					{/if}
					<Button size="sm" onclick={next}>{last ? text.done : text.next}</Button>
				</div>
			</div>
		</div>
	</div>
{/if}

<style>
	.tour-spot {
		box-shadow: 0 0 0 9999px rgb(0 0 0 / 0.55);
		transition:
			top 0.2s ease,
			left 0.2s ease,
			width 0.2s ease,
			height 0.2s ease;
	}
</style>
