<script lang="ts" module>
	import type { CanvasLayerKind } from '$lib/utils/canvasDocument.js';

	export const CANVAS_ELEMENT_MIME = 'application/x-r2-canvas-element';

	export interface CanvasElementDef {
		id: string;
		label: string;
		kind: CanvasLayerKind;
		group: string;
		swatch?: string;
		/** Shown in the tile preview (emoji / glyph). */
		glyph?: string;
		partial?: {
			name?: string;
			text?: string;
			fontSize?: number;
			fontWeight?: number | string;
			fontFamily?: string;
			letterSpacing?: number;
			fill?: string;
			color?: string;
			borderRadius?: number;
			stroke?: string;
			strokeWidth?: number;
			textAlign?: 'left' | 'center' | 'right';
			textBackground?: string;
			clipChildren?: boolean;
			gap?: number;
			slotName?: string;
			columns?: number;
			rect?: { w: number; h: number };
		};
		/** Special tool action instead of placing a layer. */
		tool?: 'pen';
	}
</script>

<script lang="ts">
	import { ct } from '$lib/utils/canvasI18n.js';
	import Input from '$lib/components/atoms/Input/Input.svelte';

	interface CanvasElementsPanelProps {
		class?: string;
		/** The host's own elements (brand colours, stickers…), shown first in their own groups. */
		extra?: CanvasElementDef[];
		onadd?: (def: CanvasElementDef) => void;
	}

	let { class: className = '', extra = [], onadd }: CanvasElementsPanelProps = $props();

	const emojiIcons: [string, string][] = [
		['pin', '📍'],
		['phone', '📞'],
		['clock', '🕒'],
		['chat', '💬'],
		['thumbs', '👍'],
		['gift', '🎁'],
		['tag', '🏷️'],
		['hundred', '💯'],
		['bell', '🔔'],
		['bolt', '⚡'],
		['calendar', '📅'],
		['tools', '🛠️'],
		['house', '🏠'],
		['coffee', '☕'],
		['pizza', '🍕'],
		['scissors', '✂️'],
		['camera', '📸'],
		['point-down', '👇'],
		['point-right', '👉'],
		['clap', '👏'],
		['crown', '👑'],
		['medal', '🏅'],
		['euro', '💶'],
		['leaf', '🌿']
	];

	const stickerDefs: [string, string, string, string][] = [
		['NEW', '#16a34a', '#ffffff', 'new'],
		['SALE', '#dc2626', '#ffffff', 'sale'],
		['-20%', '#f59e0b', '#111827', 'discount'],
		['FREE', '#2563eb', '#ffffff', 'free'],
		['TODAY', '#111827', '#ffffff', 'today'],
		['Book now', '#ffffff', '#111827', 'book'],
		['Free quote', '#0ea5e9', '#ffffff', 'quote'],
		['Limited places', '#7c3aed', '#ffffff', 'limited']
	];

	const elements: CanvasElementDef[] = [
		/* —— Text —— */
		{
			id: 'heading',
			label: ct('Heading'),
			kind: 'text',
			group: 'Text',
			partial: {
				name: ct('Heading'),
				text: ct('Add a heading'),
				fontSize: 56,
				fontWeight: 700,
				rect: { w: 440, h: 96 }
			}
		},
		{
			id: 'subheading',
			label: ct('Subheading'),
			kind: 'text',
			group: 'Text',
			partial: {
				name: ct('Subheading'),
				text: ct('Add a subheading'),
				fontSize: 32,
				fontWeight: 600,
				rect: { w: 360, h: 56 }
			}
		},
		{
			id: 'title',
			label: ct('Title'),
			kind: 'text',
			group: 'Text',
			partial: {
				name: ct('Title'),
				text: ct('Title'),
				fontSize: 42,
				fontWeight: 700,
				rect: { w: 380, h: 64 }
			}
		},
		{
			id: 'body',
			label: ct('Body'),
			kind: 'text',
			group: 'Text',
			partial: {
				name: ct('Body'),
				text: ct('Add a little bit of body text'),
				fontSize: 18,
				fontWeight: 400,
				rect: { w: 320, h: 96 }
			}
		},
		{
			id: 'caption',
			label: ct('Caption'),
			kind: 'text',
			group: 'Text',
			partial: {
				name: ct('Caption'),
				text: ct('Caption text'),
				fontSize: 14,
				fontWeight: 500,
				color: '#64748b',
				rect: { w: 280, h: 40 }
			}
		},
		{
			id: 'label',
			label: ct('Label'),
			kind: 'text',
			group: 'Text',
			partial: {
				name: ct('Label'),
				text: ct('LABEL'),
				fontSize: 12,
				fontWeight: 700,
				color: '#94a3b8',
				letterSpacing: 2,
				rect: { w: 160, h: 28 }
			}
		},
		{
			id: 'quote',
			label: ct('Quote'),
			kind: 'text',
			group: 'Text',
			partial: {
				name: ct('Quote'),
				text: ct('“A short quote”'),
				fontSize: 28,
				fontWeight: 500,
				rect: { w: 400, h: 100 }
			}
		},
		{
			id: 'code',
			label: ct('Code'),
			kind: 'text',
			group: 'Text',
			partial: {
				name: ct('Code'),
				text: 'const x = 1;',
				fontSize: 16,
				fontWeight: 500,
				fontFamily: 'ui-monospace, SFMono-Regular, Menlo, monospace',
				color: '#e2e8f0',
				textBackground: '#0f172a',
				rect: { w: 280, h: 48 }
			}
		},

		/* —— Stickies —— */
		{
			id: 'sticky-yellow',
			label: ct('Yellow'),
			kind: 'sticky',
			group: 'Stickies',
			swatch: '#fef08a',
			partial: { fill: '#fef08a', text: ct('Note'), color: '#713f12', fontSize: 20 }
		},
		{
			id: 'sticky-pink',
			label: ct('Pink'),
			kind: 'sticky',
			group: 'Stickies',
			swatch: '#fbcfe8',
			partial: { fill: '#fbcfe8', text: ct('Note'), color: '#9d174d', fontSize: 20 }
		},
		{
			id: 'sticky-green',
			label: ct('Green'),
			kind: 'sticky',
			group: 'Stickies',
			swatch: '#bbf7d0',
			partial: { fill: '#bbf7d0', text: ct('Note'), color: '#14532d', fontSize: 20 }
		},
		{
			id: 'sticky-blue',
			label: ct('Blue'),
			kind: 'sticky',
			group: 'Stickies',
			swatch: '#bae6fd',
			partial: { fill: '#bae6fd', text: ct('Note'), color: '#0c4a6e', fontSize: 20 }
		},
		{
			id: 'sticky-orange',
			label: ct('Orange'),
			kind: 'sticky',
			group: 'Stickies',
			swatch: '#fed7aa',
			partial: { fill: '#fed7aa', text: ct('Note'), color: '#9a3412', fontSize: 20 }
		},
		{
			id: 'sticky-purple',
			label: ct('Purple'),
			kind: 'sticky',
			group: 'Stickies',
			swatch: '#e9d5ff',
			partial: { fill: '#e9d5ff', text: ct('Note'), color: '#6b21a8', fontSize: 20 }
		},

		/* —— Shapes —— */
		{
			id: 'rect',
			label: ct('Rectangle'),
			kind: 'rect',
			group: 'Shapes',
			swatch: '#3b82f6',
			partial: { fill: '#3b82f6' }
		},
		{
			id: 'square',
			label: ct('Square'),
			kind: 'rect',
			group: 'Shapes',
			swatch: '#2563eb',
			partial: { name: ct('Square'), fill: '#2563eb', rect: { w: 200, h: 200 } }
		},
		{
			id: 'roundRect',
			label: ct('Rounded'),
			kind: 'roundRect',
			group: 'Shapes',
			swatch: '#8b5cf6',
			partial: { fill: '#8b5cf6', borderRadius: 28 }
		},
		{
			id: 'ellipse',
			label: ct('Ellipse'),
			kind: 'ellipse',
			group: 'Shapes',
			swatch: '#22c55e',
			partial: { fill: '#22c55e' }
		},
		{
			id: 'circle',
			label: ct('Circle'),
			kind: 'ellipse',
			group: 'Shapes',
			swatch: '#16a34a',
			partial: { name: ct('Circle'), fill: '#16a34a', rect: { w: 200, h: 200 } }
		},
		{
			id: 'triangle',
			label: ct('Triangle'),
			kind: 'triangle',
			group: 'Shapes',
			swatch: '#f59e0b',
			partial: { fill: '#f59e0b' }
		},
		{
			id: 'star',
			label: ct('Star'),
			kind: 'star',
			group: 'Shapes',
			swatch: '#ef4444',
			partial: { fill: '#ef4444' }
		},
		{
			id: 'hexagon',
			label: ct('Hexagon'),
			kind: 'hexagon',
			group: 'Shapes',
			swatch: '#06b6d4',
			partial: { fill: '#06b6d4' }
		},
		{
			id: 'pentagon',
			label: ct('Pentagon'),
			kind: 'pentagon',
			group: 'Shapes',
			swatch: '#a855f7',
			partial: { fill: '#a855f7' }
		},
		{
			id: 'diamond',
			label: ct('Diamond'),
			kind: 'diamond',
			group: 'Shapes',
			swatch: '#f43f5e',
			partial: { fill: '#f43f5e' }
		},
		{
			id: 'heart',
			label: ct('Heart'),
			kind: 'heart',
			group: 'Shapes',
			swatch: '#ec4899',
			partial: { fill: '#ec4899' }
		},
		{
			id: 'shape-coral',
			label: ct('Coral'),
			kind: 'roundRect',
			group: 'Shapes',
			swatch: '#fb7185',
			partial: { name: ct('Coral'), fill: '#fb7185', borderRadius: 20 }
		},
		{
			id: 'shape-teal',
			label: ct('Teal'),
			kind: 'ellipse',
			group: 'Shapes',
			swatch: '#14b8a6',
			partial: { name: ct('Teal'), fill: '#14b8a6' }
		},
		{
			id: 'shape-indigo',
			label: ct('Indigo'),
			kind: 'hexagon',
			group: 'Shapes',
			swatch: '#6366f1',
			partial: { name: ct('Indigo'), fill: '#6366f1' }
		},
		{
			id: 'shape-slate',
			label: ct('Slate'),
			kind: 'rect',
			group: 'Shapes',
			swatch: '#64748b',
			partial: { name: ct('Slate'), fill: '#64748b' }
		},

		/* —— Lines —— */
		{
			id: 'line',
			label: ct('Line'),
			kind: 'line',
			group: 'Lines',
			swatch: '#94a3b8',
			partial: { fill: '#94a3b8', rect: { w: 320, h: 4 } }
		},
		{
			id: 'line-thick',
			label: ct('Thick'),
			kind: 'line',
			group: 'Lines',
			swatch: '#475569',
			partial: { name: ct('Thick line'), fill: '#475569', strokeWidth: 8, rect: { w: 320, h: 8 } }
		},
		{
			id: 'line-v',
			label: ct('Vertical'),
			kind: 'line',
			group: 'Lines',
			swatch: '#94a3b8',
			partial: { name: ct('Vertical'), fill: '#94a3b8', strokeWidth: 4, rect: { w: 4, h: 280 } }
		},
		{
			id: 'arrow',
			label: ct('Arrow'),
			kind: 'arrow',
			group: 'Lines',
			swatch: '#0f172a',
			partial: { fill: '#0f172a', strokeWidth: 4, rect: { w: 280, h: 28 } }
		},
		{
			id: 'arrow-brand',
			label: ct('Brand'),
			kind: 'arrow',
			group: 'Lines',
			swatch: '#3b82f6',
			partial: { name: ct('Brand arrow'), fill: '#3b82f6', rect: { w: 280, h: 28 } }
		},
		{
			id: 'divider',
			label: ct('Divider'),
			kind: 'line',
			group: 'Lines',
			swatch: '#cbd5e1',
			partial: { name: ct('Divider'), fill: '#cbd5e1', rect: { w: 480, h: 2 } }
		},
		{
			id: 'pen-path',
			label: ct('Path'),
			kind: 'path',
			group: 'Lines',
			swatch: '#0f172a',
			tool: 'pen',
			partial: { name: ct('Path'), stroke: '#0f172a', strokeWidth: 3 }
		},

		/* —— Frames —— */
		{
			id: 'frame',
			label: ct('Frame'),
			kind: 'roundRect',
			group: 'Frames',
			swatch: '#e2e8f0',
			partial: {
				name: ct('Frame'),
				fill: '#f8fafc',
				borderRadius: 16,
				stroke: '#cbd5e1',
				strokeWidth: 2,
				rect: { w: 360, h: 240 }
			}
		},
		{
			id: 'pill',
			label: ct('Pill'),
			kind: 'roundRect',
			group: 'Frames',
			swatch: '#0ea5e9',
			partial: { name: ct('Pill'), fill: '#0ea5e9', borderRadius: 999, rect: { w: 200, h: 56 } }
		},
		{
			id: 'card',
			label: ct('Card'),
			kind: 'roundRect',
			group: 'Frames',
			swatch: '#ffffff',
			partial: {
				name: ct('Card'),
				fill: '#ffffff',
				borderRadius: 20,
				stroke: '#e2e8f0',
				strokeWidth: 1,
				rect: { w: 320, h: 200 }
			}
		},
		{
			id: 'badge',
			label: ct('Badge'),
			kind: 'roundRect',
			group: 'Frames',
			swatch: '#22c55e',
			partial: { name: ct('Badge'), fill: '#22c55e', borderRadius: 999, rect: { w: 120, h: 36 } }
		},
		{
			id: 'chip',
			label: ct('Chip'),
			kind: 'roundRect',
			group: 'Frames',
			swatch: '#f1f5f9',
			partial: {
				name: ct('Chip'),
				fill: '#f1f5f9',
				borderRadius: 999,
				stroke: '#cbd5e1',
				strokeWidth: 1,
				rect: { w: 140, h: 36 }
			}
		},
		{
			id: 'banner',
			label: ct('Banner'),
			kind: 'rect',
			group: 'Frames',
			swatch: '#0f172a',
			partial: { name: ct('Banner'), fill: '#0f172a', rect: { w: 640, h: 120 } }
		},
		{
			id: 'avatar',
			label: ct('Avatar'),
			kind: 'ellipse',
			group: 'Frames',
			swatch: '#94a3b8',
			partial: { name: ct('Avatar'), fill: '#94a3b8', rect: { w: 96, h: 96 } }
		},
		{
			id: 'button',
			label: ct('Button'),
			kind: 'roundRect',
			group: 'Frames',
			swatch: '#2563eb',
			partial: {
				name: ct('Button'),
				fill: '#2563eb',
				borderRadius: 12,
				rect: { w: 160, h: 48 }
			}
		},
		{
			id: 'panel',
			label: ct('Panel'),
			kind: 'roundRect',
			group: 'Frames',
			swatch: '#f8fafc',
			partial: {
				name: ct('Panel'),
				fill: '#f8fafc',
				borderRadius: 12,
				stroke: '#e2e8f0',
				strokeWidth: 1,
				rect: { w: 420, h: 280 }
			}
		},

		/* —— Panels (UMG) —— */
		{
			id: 'canvas-panel',
			label: ct('Canvas'),
			kind: 'canvasPanel',
			group: 'Panels',
			swatch: '#e2e8f0',
			partial: {
				name: ct('Canvas Panel'),
				fill: 'transparent',
				clipChildren: true,
				rect: { w: 400, h: 300 }
			}
		},
		{
			id: 'overlay-panel',
			label: ct('Overlay'),
			kind: 'overlay',
			group: 'Panels',
			swatch: '#cbd5e1',
			partial: {
				name: ct('Overlay'),
				fill: 'transparent',
				clipChildren: true,
				rect: { w: 320, h: 240 }
			}
		},
		{
			id: 'border-panel',
			label: ct('Border'),
			kind: 'border',
			group: 'Panels',
			swatch: '#ffffff',
			partial: {
				name: ct('Border'),
				fill: '#ffffff',
				borderRadius: 12,
				clipChildren: true,
				rect: { w: 320, h: 200 }
			}
		},
		{
			id: 'hbox-panel',
			label: ct('HBox'),
			kind: 'hBox',
			group: 'Panels',
			swatch: '#93c5fd',
			partial: { name: ct('Horizontal Box'), fill: 'transparent', gap: 8, rect: { w: 360, h: 80 } }
		},
		{
			id: 'vbox-panel',
			label: ct('VBox'),
			kind: 'vBox',
			group: 'Panels',
			swatch: '#86efac',
			partial: { name: ct('Vertical Box'), fill: 'transparent', gap: 8, rect: { w: 200, h: 240 } }
		},
		{
			id: 'sizebox-panel',
			label: ct('Size Box'),
			kind: 'sizeBox',
			group: 'Panels',
			swatch: '#fcd34d',
			partial: {
				name: ct('Size Box'),
				fill: 'transparent',
				clipChildren: true,
				rect: { w: 200, h: 200 }
			}
		},
		{
			id: 'scalebox-panel',
			label: ct('Scale Box'),
			kind: 'scaleBox',
			group: 'Panels',
			swatch: '#c4b5fd',
			partial: {
				name: ct('Scale Box'),
				fill: 'transparent',
				clipChildren: true,
				rect: { w: 240, h: 240 }
			}
		},
		{
			id: 'group-panel',
			label: ct('Group'),
			kind: 'group',
			group: 'Panels',
			swatch: '#94a3b8',
			partial: { name: ct('Group'), fill: 'transparent', rect: { w: 280, h: 200 } }
		},
		{
			id: 'named-slot',
			label: ct('Named Slot'),
			kind: 'namedSlot',
			group: 'Panels',
			swatch: '#3b82f6',
			partial: {
				name: ct('Content'),
				slotName: 'Content',
				fill: 'rgba(59,130,246,0.08)',
				rect: { w: 240, h: 140 }
			}
		},
		{
			id: 'scroll-box',
			label: ct('Scroll Box'),
			kind: 'scrollBox',
			group: 'Panels',
			swatch: '#64748b',
			partial: {
				name: ct('Scroll Box'),
				fill: 'transparent',
				clipChildren: true,
				rect: { w: 280, h: 320 }
			}
		},
		{
			id: 'wrap-box',
			label: ct('Wrap Box'),
			kind: 'wrapBox',
			group: 'Panels',
			swatch: '#f472b6',
			partial: { name: ct('Wrap Box'), fill: 'transparent', gap: 8, rect: { w: 360, h: 200 } }
		},
		{
			id: 'uniform-grid',
			label: ct('Grid'),
			kind: 'uniformGrid',
			group: 'Panels',
			swatch: '#38bdf8',
			partial: {
				name: ct('Uniform Grid'),
				fill: 'transparent',
				gap: 8,
				columns: 2,
				rect: { w: 320, h: 240 }
			}
		},

		/* —— Icons (emoji text) —— */
		{
			id: 'icon-star',
			label: ct('Star'),
			kind: 'text',
			group: 'Icons',
			glyph: '⭐',
			partial: {
				name: ct('Star icon'),
				text: '⭐',
				fontSize: 64,
				textAlign: 'center',
				rect: { w: 80, h: 80 }
			}
		},
		{
			id: 'icon-heart',
			label: ct('Heart'),
			kind: 'text',
			group: 'Icons',
			glyph: '❤️',
			partial: {
				name: ct('Heart icon'),
				text: '❤️',
				fontSize: 64,
				textAlign: 'center',
				rect: { w: 80, h: 80 }
			}
		},
		{
			id: 'icon-check',
			label: ct('Check'),
			kind: 'text',
			group: 'Icons',
			glyph: '✅',
			partial: {
				name: ct('Check'),
				text: '✅',
				fontSize: 56,
				textAlign: 'center',
				rect: { w: 72, h: 72 }
			}
		},
		{
			id: 'icon-fire',
			label: ct('Fire'),
			kind: 'text',
			group: 'Icons',
			glyph: '🔥',
			partial: {
				name: ct('Fire'),
				text: '🔥',
				fontSize: 64,
				textAlign: 'center',
				rect: { w: 80, h: 80 }
			}
		},
		{
			id: 'icon-spark',
			label: ct('Spark'),
			kind: 'text',
			group: 'Icons',
			glyph: '✨',
			partial: {
				name: ct('Sparkles'),
				text: '✨',
				fontSize: 64,
				textAlign: 'center',
				rect: { w: 80, h: 80 }
			}
		},
		{
			id: 'icon-rocket',
			label: ct('Rocket'),
			kind: 'text',
			group: 'Icons',
			glyph: '🚀',
			partial: {
				name: ct('Rocket'),
				text: '🚀',
				fontSize: 64,
				textAlign: 'center',
				rect: { w: 80, h: 80 }
			}
		},
		{
			id: 'icon-idea',
			label: ct('Idea'),
			kind: 'text',
			group: 'Icons',
			glyph: '💡',
			partial: {
				name: ct('Idea'),
				text: '💡',
				fontSize: 64,
				textAlign: 'center',
				rect: { w: 80, h: 80 }
			}
		},
		{
			id: 'icon-target',
			label: ct('Target'),
			kind: 'text',
			group: 'Icons',
			glyph: '🎯',
			partial: {
				name: ct('Target'),
				text: '🎯',
				fontSize: 64,
				textAlign: 'center',
				rect: { w: 80, h: 80 }
			}
		},
		{
			id: 'icon-party',
			label: ct('Party'),
			kind: 'text',
			group: 'Icons',
			glyph: '🎉',
			partial: {
				name: ct('Party'),
				text: '🎉',
				fontSize: 64,
				textAlign: 'center',
				rect: { w: 80, h: 80 }
			}
		}
	];

	elements.push(
		...stickerDefs.map(([text, fill, color, id]): CanvasElementDef => ({
			id: `sticker-${id}`,
			label: ct(text),
			kind: 'text',
			group: 'Stickers',
			swatch: fill,
			partial: {
				name: ct(text),
				text: ct(text),
				fontSize: 34,
				fontWeight: 800,
				color,
				textBackground: fill,
				borderRadius: 999,
				textAlign: 'center',
				rect: { w: Math.max(150, ct(text).length * 24 + 64), h: 64 }
			}
		})),
		...emojiIcons.map(([id, glyph]): CanvasElementDef => ({
			id: `icon-${id}`,
			label: glyph,
			kind: 'text',
			group: 'Icons',
			glyph,
			partial: {
				name: glyph,
				text: glyph,
				fontSize: 64,
				textAlign: 'center',
				rect: { w: 80, h: 80 }
			}
		}))
	);

	const groupOrder = [
		'Text',
		'Stickers',
		'Icons',
		'Shapes',
		'Lines',
		'Frames',
		'Stickies',
		'Panels'
	];
	let query = $state('');

	const groups = $derived.by(() => {
		const q = query.trim().toLowerCase();
		const all = [...extra, ...elements];
		const order = [...new Set([...extra.map((e) => e.group), ...groupOrder])];
		return order
			.map((name) => ({
				name,
				items: all.filter((e) => e.group === name && (!q || e.label.toLowerCase().includes(q)))
			}))
			.filter((group) => group.items.length > 0);
	});

	function beginDrag(e: DragEvent, el: CanvasElementDef) {
		if (!e.dataTransfer) return;
		e.dataTransfer.setData(CANVAS_ELEMENT_MIME, JSON.stringify(el));
		e.dataTransfer.setData('text/plain', el.label);
		e.dataTransfer.effectAllowed = 'copy';
	}
</script>

<div class={['min-h-0 gap-4 p-3 flex h-full flex-col overflow-auto', className]}>
	<Input size="sm" type="search" placeholder={ct('Search')} bind:value={query} autocomplete="off" />
	<p class="text-muted text-[11px]">{ct('Click or drag onto the canvas')}</p>
	{#if groups.length === 0}
		<p class="text-xs text-muted">{ct('Nothing matches.')}</p>
	{/if}
	{#each groups as group (group.name)}
		<section class="gap-2 flex flex-col">
			<h3 class="font-semibold tracking-wide text-muted text-[11px] uppercase">{ct(group.name)}</h3>
			<div class="gap-2 grid grid-cols-3">
				{#each group.items as el (el.id)}
					<button
						type="button"
						draggable="true"
						class="gap-1.5 rounded-lg bg-surface px-1.5 py-2.5 hover:border-border hover:bg-surface-overlay flex cursor-grab flex-col items-center border border-transparent text-center transition-colors active:cursor-grabbing"
						ondragstart={(e) => beginDrag(e, el)}
						onclick={() => onadd?.(el)}
					>
						<span
							class="h-11 rounded-md dark:bg-surface-overlay flex w-full items-center justify-center bg-[#eef1f5]"
						>
							{#if el.glyph}
								<span class="text-xl leading-none">{el.glyph}</span>
							{:else if el.kind === 'text' && el.partial?.textBackground}
								<span
									class="px-1.5 py-0.5 font-bold max-w-full truncate rounded-full text-[9px]"
									style:background={el.partial.textBackground}
									style:color={el.partial.color}
									style:box-shadow="inset 0 0 0 1px rgb(0 0 0 / 0.08)">{el.partial.text}</span
								>
							{:else if el.kind === 'text'}
								<span
									class="font-semibold text-primary"
									style:font-size={el.id === 'heading' || el.id === 'title'
										? '18px'
										: el.id === 'subheading'
											? '14px'
											: el.id === 'code'
												? '10px'
												: '11px'}
								>
									{el.id === 'code' ? '</>' : 'Aa'}
								</span>
							{:else if el.kind === 'sticky'}
								<span
									class="h-8 w-8 rounded-sm font-semibold flex items-center justify-center text-[9px]"
									style:background={el.swatch}
									style:color={el.partial?.color ?? '#713f12'}
								>
									{ct('Note')}
								</span>
							{:else if el.kind === 'ellipse'}
								<span
									class="rounded-full"
									class:h-7={el.id !== 'avatar'}
									class:w-7={el.id !== 'avatar'}
									class:h-8={el.id === 'avatar'}
									class:w-8={el.id === 'avatar'}
									style:background={el.swatch}
								></span>
							{:else if el.kind === 'triangle'}
								<span
									class="h-0 w-0 border-x-[10px] border-b-[18px] border-x-transparent"
									style:border-bottom-color={el.swatch}
								></span>
							{:else if el.kind === 'star'}
								<svg class="h-7 w-7" viewBox="0 0 24 24" fill={el.swatch}>
									<path
										d="M12 2.5l2.6 6.4 6.9.6-5.2 4.6 1.6 6.7L12 17.8 6.1 20.8l1.6-6.7L2.5 9.5l6.9-.6L12 2.5z"
									/>
								</svg>
							{:else if el.kind === 'hexagon'}
								<svg class="h-7 w-7" viewBox="0 0 100 100" fill={el.swatch}>
									<polygon points="25,5 75,5 95,50 75,95 25,95 5,50" />
								</svg>
							{:else if el.kind === 'pentagon'}
								<svg class="h-7 w-7" viewBox="0 0 100 100" fill={el.swatch}>
									<polygon points="50,5 95,38 78,95 22,95 5,38" />
								</svg>
							{:else if el.kind === 'diamond'}
								<svg class="h-7 w-7" viewBox="0 0 100 100" fill={el.swatch}>
									<polygon points="50,4 96,50 50,96 4,50" />
								</svg>
							{:else if el.kind === 'heart'}
								<svg class="h-7 w-7" viewBox="0 0 24 24" fill={el.swatch}>
									<path
										d="M12 21s-6.7-4.35-9.33-7.6C.5 10.8 1.1 7.1 3.9 5.5 6.1 4.25 8.55 5 12 8.1c3.45-3.1 5.9-3.85 8.1-2.6 2.8 1.6 3.4 5.3 1.23 7.9C18.7 16.65 12 21 12 21z"
									/>
								</svg>
							{:else if el.tool === 'pen'}
								<svg class="h-7 w-7" viewBox="0 0 24 24" fill="none" aria-hidden="true">
									<path
										d="M4 20 L8 6 L14 14 L20 4"
										stroke={el.swatch}
										stroke-width="2"
										stroke-linecap="round"
										stroke-linejoin="round"
									/>
									<circle cx="4" cy="20" r="1.5" fill={el.swatch} />
									<circle cx="8" cy="6" r="1.5" fill={el.swatch} />
									<circle cx="14" cy="14" r="1.5" fill={el.swatch} />
									<circle cx="20" cy="4" r="1.5" fill={el.swatch} />
								</svg>
							{:else if el.kind === 'line'}
								<span
									class="rounded-full"
									class:h-0.5={el.id !== 'line-v' && el.id !== 'line-thick'}
									class:w-10={el.id !== 'line-v'}
									class:h-8={el.id === 'line-v'}
									class:w-0.5={el.id === 'line-v'}
									class:h-1.5={el.id === 'line-thick'}
									style:background={el.swatch}
								></span>
							{:else if el.kind === 'arrow'}
								<svg class="h-4 w-10" viewBox="0 0 40 12" fill="none">
									<path
										d="M2 6h28M24 2l8 4-8 4"
										stroke={el.swatch}
										stroke-width="2"
										stroke-linecap="round"
										stroke-linejoin="round"
									/>
								</svg>
							{:else}
								<span
									class="h-7 w-9 border-black/5 border"
									style:background={el.swatch}
									style:border-radius="{el.partial?.borderRadius
										? Math.min(12, el.partial.borderRadius / 2)
										: 4}px"
								></span>
							{/if}
						</span>
						<span class="font-medium text-secondary text-[10px]">{el.label}</span>
					</button>
				{/each}
			</div>
		</section>
	{/each}
</div>
