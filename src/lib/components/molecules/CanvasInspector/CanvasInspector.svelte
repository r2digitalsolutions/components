<script lang="ts">
	import { ct } from '$lib/utils/canvasI18n.js';
	import PropertyGroup from '$lib/components/molecules/PropertyGroup/PropertyGroup.svelte';
	import PropertyField from '$lib/components/molecules/PropertyField/PropertyField.svelte';
	import Input from '$lib/components/atoms/Input/Input.svelte';
	import Textarea from '$lib/components/atoms/Textarea/Textarea.svelte';
	import Select from '$lib/components/molecules/Select/Select.svelte';
	import Slider from '$lib/components/atoms/Slider/Slider.svelte';
	import Toggle from '$lib/components/atoms/Toggle/Toggle.svelte';
	import IconButton from '$lib/components/atoms/IconButton/IconButton.svelte';
	import Tooltip from '$lib/components/atoms/Tooltip/Tooltip.svelte';
	import ColorPicker from '$lib/components/molecules/ColorPicker/ColorPicker.svelte';
	import FileUploader from '$lib/components/organisms/FileUploader/FileUploader.svelte';
	import Dialog from '$lib/components/organisms/Dialog/Dialog.svelte';
	import {
		alignLayerRect,
		applyTextAutoSize,
		isCanvasFieldModified,
		resetCanvasField,
		type CanvasAlign,
		type CanvasDocument,
		type CanvasExposedProp,
		type CanvasLayer,
		type CanvasResettableField,
		type CanvasWidgetDefinition
	} from '$lib/utils/canvasDocument.js';
	import {
		ANCHOR_PRESETS,
		LAYOUT_POSITION_KINDS,
		LAYOUT_SIZE_KINDS,
		computeAbsoluteRects,
		contentPadding,
		isContainerKind,
		isEffectivelyLocked,
		slotFromLocalRect,
		syncSlotFromRect
	} from '$lib/utils/canvasHierarchy.js';
	import {
		groupExposedPropsByLayer,
		isPropExposed,
		listFillableSlotsForInstance,
		resolveExposedPropValue
	} from '$lib/utils/canvasWidget.js';
	import type { Component } from 'svelte';
	import FlipHorizontal2 from '@lucide/svelte/icons/flip-horizontal-2';
	import FlipVertical2 from '@lucide/svelte/icons/flip-vertical-2';
	import AlignStartVertical from '@lucide/svelte/icons/align-start-vertical';
	import AlignCenterVertical from '@lucide/svelte/icons/align-center-vertical';
	import AlignEndVertical from '@lucide/svelte/icons/align-end-vertical';
	import AlignStartHorizontal from '@lucide/svelte/icons/align-start-horizontal';
	import AlignCenterHorizontal from '@lucide/svelte/icons/align-center-horizontal';
	import AlignEndHorizontal from '@lucide/svelte/icons/align-end-horizontal';
	import AlignCenter from '@lucide/svelte/icons/align-center';
	import AlignLeft from '@lucide/svelte/icons/align-left';
	import AlignRight from '@lucide/svelte/icons/align-right';
	import Maximize2 from '@lucide/svelte/icons/maximize-2';

	type IconComp = Component<{ class?: string }>;

	interface CanvasInspectorProps {
		document?: CanvasDocument | null;
		layer?: CanvasLayer | null;
		selectionCount?: number;
		/** When editing inside a User Widget definition — enables eye toggles. */
		widgetDefinition?: CanvasWidgetDefinition | null;
		class?: string;
		ondocumentchange?: (doc: CanvasDocument) => void;
		onchange?: (layer: CanvasLayer) => void;
		onalign?: (align: CanvasAlign) => void;
		onexpose?: (payload: {
			layerId: string;
			field: string;
			exposed: boolean;
			label: string;
		}) => void;
		onoverride?: (payload: { propId: string; value: unknown }) => void;
		oneditwidget?: (definitionId: string) => void;
		onbreakwidget?: () => void;
		/** Brand colours offered first in every colour picker. */
		brandColors?: string[];
		/** Extra fonts (already loaded by the host) offered first in the font list. */
		fonts?: { value: string; label: string }[];
	}

	let {
		document: doc = null,
		layer = null,
		selectionCount = 0,
		widgetDefinition = null,
		class: className = '',
		ondocumentchange,
		onchange,
		onalign,
		onexpose,
		onoverride,
		oneditwidget,
		onbreakwidget,
		brandColors = [],
		fonts = []
	}: CanvasInspectorProps = $props();

	const defaultSwatches = [
		'#000000',
		'#ffffff',
		'#ef4444',
		'#f97316',
		'#eab308',
		'#22c55e',
		'#06b6d4',
		'#3b82f6',
		'#8b5cf6',
		'#ec4899'
	];
	const swatches = $derived(
		brandColors.length ? [...new Set([...brandColors, ...defaultSwatches])] : undefined
	);

	let contentEditorOpen = $state(false);
	let contentEditorLayerId: string | null = null;

	$effect(() => {
		const id = layer?.id ?? null;
		if (id !== contentEditorLayerId) {
			contentEditorLayerId = id;
			contentEditorOpen = false;
		}
	});

	const exposeMode = $derived(!!widgetDefinition);
	const instanceDef = $derived(
		layer?.kind === 'widget' && layer.definitionId
			? ((doc?.widgets ?? []).find((w) => w.id === layer.definitionId) ?? null)
			: null
	);
	const exposedGroups = $derived(instanceDef ? groupExposedPropsByLayer(instanceDef) : []);

	function exposedValue(prop: CanvasExposedProp): unknown {
		if (!layer || !instanceDef) return undefined;
		return resolveExposedPropValue(layer, instanceDef, prop);
	}

	/** Parent content box used for slot ↔ rect sync (local X/Y). */
	const parentContentSize = $derived.by((): { width: number; height: number } => {
		if (!doc) return { width: 1, height: 1 };
		const parentId = layer?.parentId ?? null;
		if (!parentId) return { width: doc.width, height: doc.height };
		const absMap = computeAbsoluteRects(doc.layers, { width: doc.width, height: doc.height });
		const parent = doc.layers.find((l) => l.id === parentId);
		const parentAbs = absMap.get(parentId);
		if (!parent || !parentAbs) return { width: doc.width, height: doc.height };
		const pad = contentPadding(parent);
		return {
			width: Math.max(1, parentAbs.w - pad.left - pad.right),
			height: Math.max(1, parentAbs.h - pad.top - pad.bottom)
		};
	});

	const parentLayoutLocked = $derived.by(() => {
		if (!doc || !layer?.parentId) return false;
		const parent = doc.layers.find((l) => l.id === layer.parentId);
		return !!parent && LAYOUT_POSITION_KINDS.has(parent.kind);
	});
	const parentSizeLocked = $derived.by(() => {
		if (!doc || !layer?.parentId) return false;
		const parent = doc.layers.find((l) => l.id === layer.parentId);
		return !!parent && LAYOUT_SIZE_KINDS.has(parent.kind);
	});
	const lockInherited = $derived(
		!!doc && !!layer && isEffectivelyLocked(doc.layers, layer.id) && !layer.locked
	);

	function exposedFlag(field: string): boolean | null {
		if (!exposeMode || !layer || !widgetDefinition) return null;
		return isPropExposed(widgetDefinition, layer.id, field);
	}

	function toggleExpose(field: string, label: string, next: boolean) {
		if (!layer) return;
		onexpose?.({ layerId: layer.id, field, exposed: next, label });
	}

	const fitOptions = [
		{ value: 'cover', label: ct('Cover') },
		{ value: 'contain', label: ct('Contain') },
		{ value: 'fill', label: ct('Fill') }
	];
	const imageFilterPresets = [
		{ id: 'normal', label: ct('Normal'), brightness: 100, contrast: 100, saturate: 100 },
		{ id: 'bw', label: ct('B&W'), brightness: 100, contrast: 110, saturate: 0 },
		{ id: 'warm', label: ct('Warm'), brightness: 108, contrast: 105, saturate: 130 }
	];
	const weightOptions = [
		{ value: '400', label: ct('Regular') },
		{ value: '500', label: ct('Medium') },
		{ value: '600', label: ct('Semibold') },
		{ value: '700', label: ct('Bold') },
		{ value: '800', label: ct('Extra bold') }
	];
	const fontOptions = $derived([
		{ value: 'default', label: ct('Default') },
		...fonts,
		{ value: 'Inter, sans-serif', label: 'Inter' },
		{ value: 'Arial, Helvetica, sans-serif', label: 'Arial' },
		{ value: 'Georgia, serif', label: 'Georgia' },
		{ value: '"Times New Roman", Times, serif', label: 'Times' },
		{ value: '"Courier New", Courier, monospace', label: 'Courier' },
		{ value: 'Verdana, sans-serif', label: 'Verdana' },
		{ value: 'Impact, sans-serif', label: 'Impact' }
	]);
	const styleOptions = [
		{ value: 'normal', label: ct('Normal') },
		{ value: 'italic', label: ct('Italic') }
	];
	const decoOptions = [
		{ value: 'none', label: ct('None') },
		{ value: 'underline', label: ct('Underline') },
		{ value: 'line-through', label: ct('Strike') }
	];
	const shapeKinds = [
		'rect',
		'roundRect',
		'ellipse',
		'triangle',
		'star',
		'hexagon',
		'pentagon',
		'diamond',
		'heart',
		'line',
		'arrow',
		'sticky',
		'border'
	];

	const anchorOptions = [
		{ value: 'topLeft', label: ct('Top left') },
		{ value: 'topCenter', label: ct('Top center') },
		{ value: 'topRight', label: ct('Top right') },
		{ value: 'centerLeft', label: ct('Center left') },
		{ value: 'center', label: ct('Center') },
		{ value: 'centerRight', label: ct('Center right') },
		{ value: 'bottomLeft', label: ct('Bottom left') },
		{ value: 'bottomCenter', label: ct('Bottom center') },
		{ value: 'bottomRight', label: ct('Bottom right') },
		{ value: 'stretch', label: ct('Stretch') },
		{ value: 'stretchHorizontal', label: ct('Stretch H') },
		{ value: 'stretchVertical', label: ct('Stretch V') }
	];

	const sizeRuleOptions = [
		{ value: 'fixed', label: ct('Fixed') },
		{ value: 'fill', label: ct('Fill') }
	];

	const alignAxisOptions = [
		{ value: '0', label: ct('Start') },
		{ value: '0.5', label: ct('Center') },
		{ value: '1', label: ct('End') }
	];

	const parentKind = $derived(
		layer?.parentId && doc ? (doc.layers.find((l) => l.id === layer.parentId)?.kind ?? null) : null
	);
	const showChildAlignment = $derived(parentKind === 'hBox' || parentKind === 'vBox');
	const showContainerPadding = $derived(
		!!layer && (isContainerKind(layer.kind) || layer.kind === 'widget')
	);

	function currentAnchorPreset(): string {
		const a = layer?.slot?.anchors;
		if (!a) return 'topLeft';
		for (const [key, val] of Object.entries(ANCHOR_PRESETS)) {
			if (
				val.minX === a.minX &&
				val.minY === a.minY &&
				val.maxX === a.maxX &&
				val.maxY === a.maxY
			) {
				return key;
			}
		}
		return 'topLeft';
	}

	function setAnchorPreset(id: string) {
		if (!layer) return;
		const anchors = ANCHOR_PRESETS[id as keyof typeof ANCHOR_PRESETS];
		if (!anchors) return;
		const size = parentContentSize;
		const next = syncSlotFromRect(
			{
				...layer,
				slot: {
					...(layer.slot ?? slotFromLocalRect(size, layer.rect, anchors)),
					anchors: { ...anchors }
				}
			},
			size
		);
		onchange?.(next);
	}

	const alignDock: { id: CanvasAlign; label: string; icon: IconComp }[] = [
		{ id: 'left', label: ct('Align left'), icon: AlignStartVertical },
		{ id: 'center-h', label: ct('Align center'), icon: AlignCenterVertical },
		{ id: 'right', label: ct('Align right'), icon: AlignEndVertical },
		{ id: 'top', label: ct('Align top'), icon: AlignStartHorizontal },
		{ id: 'center-v', label: ct('Align middle'), icon: AlignCenterHorizontal },
		{ id: 'bottom', label: ct('Align bottom'), icon: AlignEndHorizontal },
		{ id: 'center', label: ct('Center on canvas'), icon: AlignCenter },
		{ id: 'full', label: ct('Fill canvas'), icon: Maximize2 }
	];

	const textAlignDock: { id: 'left' | 'center' | 'right'; label: string; icon: IconComp }[] = [
		{ id: 'left', label: ct('Align left'), icon: AlignLeft },
		{ id: 'center', label: ct('Align center'), icon: AlignCenter },
		{ id: 'right', label: ct('Align right'), icon: AlignRight }
	];

	function patchDoc(partial: Partial<CanvasDocument>) {
		if (!doc) return;
		ondocumentchange?.({ ...doc, ...partial });
	}

	function patch(partial: Partial<CanvasLayer>) {
		if (!layer) return;
		onchange?.({ ...layer, ...partial });
	}

	function fieldModified(field: CanvasResettableField): boolean {
		return !!layer && isCanvasFieldModified(layer, field);
	}

	function resetField(field: CanvasResettableField) {
		if (!layer) return;
		patch(resetCanvasField(layer, field));
	}

	function patchRect(partial: Partial<CanvasLayer['rect']>) {
		if (!layer || !doc) return;
		const prev = layer.rect;
		const rect = { ...layer.rect, ...partial };
		const synced = syncSlotFromRect({ ...layer, rect }, parentContentSize);
		onchange?.(applyTextAutoSize(layer, synced, prev, rect));
	}

	function applyAlign(align: CanvasAlign) {
		if (onalign) {
			onalign(align);
			return;
		}
		if (!layer || !doc) return;
		const prev = layer.rect;
		const rect = alignLayerRect(layer.rect, { width: doc.width, height: doc.height }, align);
		onchange?.(applyTextAutoSize(layer, { ...layer, rect }, prev, rect));
	}

	function replaceMedia(files: File[]) {
		const file = files[0];
		if (!file || !layer) return;
		const src = URL.createObjectURL(file);
		const kind = file.type.startsWith('video/')
			? 'video'
			: layer.kind === 'video'
				? 'video'
				: 'image';
		patch({ src, name: file.name, kind });
	}
</script>

<div class={['min-w-0', className]}>
	{#if selectionCount > 1}
		<p class="px-3 py-6 text-xs text-muted text-center">
			{selectionCount}
			{ct('layers selected — resize together on the canvas, or use the bottom dock')}
		</p>
	{:else if !layer}
		<p class="px-3 py-6 text-xs text-muted text-center">{ct('Select a layer to edit')}</p>
	{:else}
		<PropertyGroup title={ct('Layer')}>
			<PropertyField
				label={ct('Name')}
				modified={fieldModified('name')}
				onreset={() => resetField('name')}
			>
				<Input
					size="sm"
					value={layer.name}
					oninput={(e) => patch({ name: (e.currentTarget as HTMLInputElement).value })}
				/>
			</PropertyField>
			<PropertyField
				label={ct('Visible')}
				exposed={exposedFlag('visible')}
				onexpose={(v) => toggleExpose('visible', 'Visible', v)}
				modified={fieldModified('visible')}
				onreset={() => resetField('visible')}
				valueAlign="end"
			>
				<Toggle checked={layer.visible} onchange={(v) => patch({ visible: v })} size="sm" />
			</PropertyField>
			<PropertyField
				label={ct('Locked')}
				modified={fieldModified('locked')}
				onreset={() => resetField('locked')}
				valueAlign="end"
			>
				<Toggle
					checked={layer.locked || lockInherited}
					disabled={lockInherited}
					onchange={(v) => patch({ locked: v })}
					size="sm"
				/>
			</PropertyField>
			{#if lockInherited}
				<p class="px-1 pb-1 leading-snug text-muted text-[10px]">
					{ct('Locked by parent. Unlock the parent to edit this layer.')}
				</p>
			{/if}
			<PropertyField
				label={ct('Opacity')}
				exposed={exposedFlag('opacity')}
				onexpose={(v) => toggleExpose('opacity', 'Opacity', v)}
				modified={fieldModified('opacity')}
				onreset={() => resetField('opacity')}
			>
				<Slider
					size="sm"
					variant="inset"
					min={0}
					max={1}
					step={0.01}
					value={layer.opacity}
					showValue
					valuePosition="inline"
					oninput={(v) => patch({ opacity: v })}
				/>
			</PropertyField>
		</PropertyGroup>

		{#if instanceDef && layer.kind === 'widget'}
			<PropertyGroup title="Widget · {instanceDef.name}">
				{#each exposedGroups as group (group.layerId)}
					<div class="space-y-0.5 border-border/60 py-1 border-b last:border-b-0">
						<p
							class="px-2 pt-0.5 font-semibold tracking-wide text-muted text-[10px] uppercase"
							title={ct('Blueprint layer')}
						>
							{group.layerName}
						</p>
						{#each group.props as prop (prop.id)}
							{@const current = exposedValue(prop)}
							{@const hasOverride = layer.overrides != null && prop.id in layer.overrides}
							<PropertyField
								label={prop.label}
								modified={hasOverride}
								onreset={() => onoverride?.({ propId: prop.id, value: undefined })}
							>
								{#if prop.field === 'visible'}
									<Toggle
										checked={Boolean(current ?? true)}
										onchange={(v) => onoverride?.({ propId: prop.id, value: v })}
										size="sm"
									/>
								{:else if prop.field === 'opacity' || prop.field === 'fontSize' || prop.field === 'borderRadius' || prop.field === 'strokeWidth'}
									<Input
										type="number"
										size="sm"
										value={current == null || current === '' ? '' : String(current)}
										oninput={(e) =>
											onoverride?.({
												propId: prop.id,
												value: Number((e.currentTarget as HTMLInputElement).value)
											})}
									/>
								{:else if prop.field === 'fill' || prop.field === 'color' || prop.field === 'stroke' || prop.field === 'textBackground'}
									<ColorPicker
										{swatches}
										size="xs"
										value={String(current ?? '#000000')}
										showSwatches={false}
										onchange={(v) => onoverride?.({ propId: prop.id, value: v })}
									/>
								{:else}
									<Input
										size="sm"
										value={String(current ?? '')}
										oninput={(e) =>
											onoverride?.({
												propId: prop.id,
												value: (e.currentTarget as HTMLInputElement).value
											})}
									/>
								{/if}
							</PropertyField>
						{/each}
					</div>
				{:else}
					<p class="px-2 py-2 text-muted text-[11px]">
						No exposed properties — edit the widget and use the eye icon on fields
					</p>
				{/each}
				<div class="gap-1 px-1 py-1 flex flex-col">
					<button
						type="button"
						class="rounded-md border-border px-2 py-1.5 text-xs hover:bg-surface-overlay border"
						onclick={() => layer.definitionId && oneditwidget?.(layer.definitionId)}
					>
						{ct('Edit widget blueprint')}
					</button>
					<button
						type="button"
						class="rounded-md border-border px-2 py-1.5 text-xs text-danger hover:bg-surface-overlay border"
						onclick={() => onbreakwidget?.()}
					>
						{ct('Break instance')}
					</button>
				</div>
			</PropertyGroup>
		{/if}

		<PropertyGroup title={ct('Slot')}>
			{#if layer.kind === 'namedSlot'}
				<PropertyField label={ct('Slot name')}>
					<Input
						size="sm"
						value={layer.slotName ?? layer.name}
						oninput={(e) => {
							const v = (e.currentTarget as HTMLInputElement).value;
							patch({
								slotName: v,
								name: layer.name === (layer.slotName ?? layer.name) ? v : layer.name
							});
						}}
					/>
				</PropertyField>
			{/if}
			{#if layer.parentId && doc?.layers.find((l) => l.id === layer.parentId)?.kind === 'widget'}
				{@const parentWidget = doc.layers.find((l) => l.id === layer.parentId)}
				{@const slots = listFillableSlotsForInstance(doc, parentWidget?.id ?? '')}
				<PropertyField label={ct('Fill slot')}>
					<Select
						size="xs"
						options={[
							{ value: '', label: ct('Host (default)') },
							...slots.map((s) => ({ value: s, label: s }))
						]}
						value={layer.fillSlot ?? ''}
						onchange={(v) => patch({ fillSlot: v || undefined })}
					/>
				</PropertyField>
			{/if}
			<PropertyField label={ct('Anchors')}>
				<Select
					size="xs"
					options={anchorOptions}
					value={currentAnchorPreset()}
					onchange={(v) => setAnchorPreset(v)}
				/>
			</PropertyField>
			<p class="px-1 pb-1 leading-snug text-muted text-[10px]">
				Cómo se sujeta al padre al redimensionarlo: esquina fija, centro, o Stretch para estirarse
				con el contenedor (como UMG).
			</p>
			<PropertyField label={ct('Size rule')}>
				<Select
					size="xs"
					options={sizeRuleOptions}
					value={layer.slot?.sizeRule === 'auto' ? 'fixed' : (layer.slot?.sizeRule ?? 'fixed')}
					onchange={(v) =>
						patch({
							slot: {
								...(layer.slot ?? {
									anchors: { minX: 0, minY: 0, maxX: 0, maxY: 0 },
									offsets: { left: 0, top: 0, right: 0, bottom: 0 }
								}),
								sizeRule: v as 'fill' | 'fixed'
							}
						})}
				/>
			</PropertyField>
			{#if showChildAlignment}
				<div class="gap-2 grid grid-cols-2">
					<PropertyField label={parentKind === 'hBox' ? ct('Align Y') : ct('Align X')}>
						<Select
							size="xs"
							options={alignAxisOptions}
							value={String(
								parentKind === 'hBox'
									? (layer.slot?.alignment?.y ?? 0)
									: (layer.slot?.alignment?.x ?? 0)
							)}
							onchange={(v) => {
								const n = Number(v);
								const alignment =
									parentKind === 'hBox'
										? { x: layer.slot?.alignment?.x ?? 0, y: n }
										: { x: n, y: layer.slot?.alignment?.y ?? 0 };
								patch({
									slot: {
										...(layer.slot ?? {
											anchors: { minX: 0, minY: 0, maxX: 0, maxY: 0 },
											offsets: { left: 0, top: 0, right: 0, bottom: 0 }
										}),
										alignment
									}
								});
							}}
						/>
					</PropertyField>
				</div>
			{/if}
			{#if showContainerPadding}
				<div class="gap-x-1 gap-y-0.5 grid grid-cols-2">
					<PropertyField label={ct('Pad L')} labelWidth="2.75rem" compact>
						<Input
							type="number"
							size="sm"
							value={String(layer.slot?.padding?.left ?? 0)}
							oninput={(e) => {
								const left = Number((e.currentTarget as HTMLInputElement).value) || 0;
								patch({
									slot: {
										...(layer.slot ?? {
											anchors: { minX: 0, minY: 0, maxX: 0, maxY: 0 },
											offsets: { left: 0, top: 0, right: 0, bottom: 0 }
										}),
										padding: {
											left,
											top: layer.slot?.padding?.top ?? 0,
											right: layer.slot?.padding?.right ?? 0,
											bottom: layer.slot?.padding?.bottom ?? 0
										}
									}
								});
							}}
						/>
					</PropertyField>
					<PropertyField label={ct('Pad T')} labelWidth="2.75rem" compact>
						<Input
							type="number"
							size="sm"
							value={String(layer.slot?.padding?.top ?? 0)}
							oninput={(e) => {
								const top = Number((e.currentTarget as HTMLInputElement).value) || 0;
								patch({
									slot: {
										...(layer.slot ?? {
											anchors: { minX: 0, minY: 0, maxX: 0, maxY: 0 },
											offsets: { left: 0, top: 0, right: 0, bottom: 0 }
										}),
										padding: {
											left: layer.slot?.padding?.left ?? 0,
											top,
											right: layer.slot?.padding?.right ?? 0,
											bottom: layer.slot?.padding?.bottom ?? 0
										}
									}
								});
							}}
						/>
					</PropertyField>
					<PropertyField label={ct('Pad R')} labelWidth="2.75rem" compact>
						<Input
							type="number"
							size="sm"
							value={String(layer.slot?.padding?.right ?? 0)}
							oninput={(e) => {
								const right = Number((e.currentTarget as HTMLInputElement).value) || 0;
								patch({
									slot: {
										...(layer.slot ?? {
											anchors: { minX: 0, minY: 0, maxX: 0, maxY: 0 },
											offsets: { left: 0, top: 0, right: 0, bottom: 0 }
										}),
										padding: {
											left: layer.slot?.padding?.left ?? 0,
											top: layer.slot?.padding?.top ?? 0,
											right,
											bottom: layer.slot?.padding?.bottom ?? 0
										}
									}
								});
							}}
						/>
					</PropertyField>
					<PropertyField label={ct('Pad B')} labelWidth="2.75rem" compact>
						<Input
							type="number"
							size="sm"
							value={String(layer.slot?.padding?.bottom ?? 0)}
							oninput={(e) => {
								const bottom = Number((e.currentTarget as HTMLInputElement).value) || 0;
								patch({
									slot: {
										...(layer.slot ?? {
											anchors: { minX: 0, minY: 0, maxX: 0, maxY: 0 },
											offsets: { left: 0, top: 0, right: 0, bottom: 0 }
										}),
										padding: {
											left: layer.slot?.padding?.left ?? 0,
											top: layer.slot?.padding?.top ?? 0,
											right: layer.slot?.padding?.right ?? 0,
											bottom
										}
									}
								});
							}}
						/>
					</PropertyField>
				</div>
			{/if}
			<PropertyField
				label={ct('Clip children')}
				modified={fieldModified('clipChildren')}
				onreset={() => resetField('clipChildren')}
				valueAlign="end"
			>
				<Toggle
					checked={!!layer.clipChildren || layer.kind === 'scrollBox'}
					onchange={(v) => patch({ clipChildren: v })}
					size="sm"
				/>
			</PropertyField>
			{#if isContainerKind(layer.kind) || layer.kind === 'widget'}
				<PropertyField
					label={ct('Auto size children')}
					modified={fieldModified('autoSizeChildren')}
					onreset={() => resetField('autoSizeChildren')}
					valueAlign="end"
				>
					<Toggle
						checked={layer.autoSizeChildren ?? layer.kind === 'group'}
						onchange={(v) => patch({ autoSizeChildren: v })}
						size="sm"
					/>
				</PropertyField>
			{/if}
			{#if layer.kind === 'hBox' || layer.kind === 'vBox' || layer.kind === 'wrapBox' || layer.kind === 'uniformGrid'}
				<PropertyField
					label={ct('Gap')}
					modified={fieldModified('gap')}
					onreset={() => resetField('gap')}
				>
					<Input
						type="number"
						size="sm"
						value={String(layer.gap ?? 0)}
						oninput={(e) => patch({ gap: Number((e.currentTarget as HTMLInputElement).value) })}
					/>
				</PropertyField>
			{/if}
			{#if layer.kind === 'uniformGrid'}
				<PropertyField
					label={ct('Columns')}
					modified={fieldModified('columns')}
					onreset={() => resetField('columns')}
				>
					<Input
						type="number"
						size="sm"
						min={1}
						value={String(layer.columns ?? 2)}
						oninput={(e) =>
							patch({
								columns: Math.max(1, Number((e.currentTarget as HTMLInputElement).value) || 1)
							})}
					/>
				</PropertyField>
			{/if}
		</PropertyGroup>

		<PropertyGroup title={ct('Transform')}>
			<div class="mx-1 mb-1.5 min-w-0 gap-1.5 flex w-full flex-col">
				<div
					class="gap-0 rounded-xl border-border bg-surface-elevated p-0.5 shadow-sm flex w-full flex-nowrap items-center justify-between overflow-x-auto border"
					role="toolbar"
					aria-label={ct('Position')}
				>
					{#each alignDock as action (action.id)}
						{@const Icon = action.icon}
						<Tooltip content={action.label} side="top" class="shrink-0">
							<IconButton
								label={action.label}
								size="xs"
								variant="ghost"
								disabled={parentLayoutLocked}
								onclick={() => applyAlign(action.id)}
							>
								<Icon class="h-3.5 w-3.5" />
							</IconButton>
						</Tooltip>
					{/each}
				</div>
				<div
					class="gap-0 rounded-xl border-border bg-surface-elevated p-0.5 shadow-sm mx-auto flex w-fit flex-nowrap items-center border"
					role="toolbar"
					aria-label={ct('Flip')}
				>
					<Tooltip content={ct('Flip horizontal')} side="top" class="shrink-0">
						<IconButton
							label={ct('Flip horizontal')}
							size="xs"
							variant="ghost"
							class={layer.flipX ? 'bg-brand-500/15 text-brand-600' : undefined}
							aria-pressed={!!layer.flipX}
							onclick={() => patch({ flipX: !layer.flipX })}
						>
							<FlipHorizontal2 class="h-3.5 w-3.5" />
						</IconButton>
					</Tooltip>
					<Tooltip content={ct('Flip vertical')} side="top" class="shrink-0">
						<IconButton
							label={ct('Flip vertical')}
							size="xs"
							variant="ghost"
							class={layer.flipY ? 'bg-brand-500/15 text-brand-600' : undefined}
							aria-pressed={!!layer.flipY}
							onclick={() => patch({ flipY: !layer.flipY })}
						>
							<FlipVertical2 class="h-3.5 w-3.5" />
						</IconButton>
					</Tooltip>
				</div>
			</div>

			<div class="gap-x-1 gap-y-0.5 grid grid-cols-2">
				<PropertyField label="X" labelWidth="1.25rem" compact>
					<Input
						type="number"
						size="sm"
						disabled={parentLayoutLocked}
						value={String(Math.round(layer.rect.x))}
						oninput={(e) => patchRect({ x: Number((e.currentTarget as HTMLInputElement).value) })}
					/>
				</PropertyField>
				<PropertyField label="Y" labelWidth="1.25rem" compact>
					<Input
						type="number"
						size="sm"
						disabled={parentLayoutLocked}
						value={String(Math.round(layer.rect.y))}
						oninput={(e) => patchRect({ y: Number((e.currentTarget as HTMLInputElement).value) })}
					/>
				</PropertyField>
				<PropertyField label={ct('W')} labelWidth="1.25rem" compact>
					<Input
						type="number"
						size="sm"
						disabled={parentSizeLocked}
						value={String(Math.round(layer.rect.w))}
						oninput={(e) => patchRect({ w: Number((e.currentTarget as HTMLInputElement).value) })}
					/>
				</PropertyField>
				<PropertyField label={ct('H')} labelWidth="1.25rem" compact>
					<Input
						type="number"
						size="sm"
						disabled={parentSizeLocked}
						value={String(Math.round(layer.rect.h))}
						oninput={(e) => patchRect({ h: Number((e.currentTarget as HTMLInputElement).value) })}
					/>
				</PropertyField>
			</div>
			{#if parentLayoutLocked || parentSizeLocked}
				<p class="px-1 pb-1 leading-snug text-muted text-[10px]">
					{#if parentLayoutLocked && parentSizeLocked}
						{ct('Position and size follow the parent layout (Grid / Scale Box).')}
					{:else if parentLayoutLocked}
						{ct(
							'X/Y follow the parent layout (HBox, VBox, Wrap, Grid). Resize is still allowed. Use'
						)}
						{ct('Group / Border / Overlay for free placement.')}
					{:else}
						{ct('W/H follow the parent layout (Grid / Scale Box).')}
					{/if}
				</p>
			{:else if layer.parentId}
				<p class="px-1 pb-1 leading-snug text-muted text-[10px]">
					X/Y relativos al padre (0,0 = esquina superior izquierda del contenido).
				</p>
			{/if}
			<PropertyField
				label={ct('Rotation')}
				modified={fieldModified('rotation')}
				onreset={() => resetField('rotation')}
			>
				<Slider
					size="sm"
					variant="inset"
					min={-180}
					max={180}
					step={1}
					value={layer.rotation ?? 0}
					showValue
					valuePosition="inline"
					unit="°"
					oninput={(v) => patch({ rotation: v })}
				/>
			</PropertyField>
		</PropertyGroup>

		<PropertyGroup title={ct('Effects')}>
			<PropertyField
				label={ct('Shadow blur')}
				modified={fieldModified('shadowBlur')}
				onreset={() => resetField('shadowBlur')}
			>
				<Slider
					size="sm"
					variant="inset"
					min={0}
					max={64}
					step={1}
					value={layer.shadowBlur ?? 0}
					showValue
					valuePosition="inline"
					unit="px"
					oninput={(v) => patch({ shadowBlur: v })}
				/>
			</PropertyField>
			<PropertyField
				label={ct('Shadow color')}
				modified={fieldModified('shadowColor')}
				onreset={() => resetField('shadowColor')}
			>
				<ColorPicker
					{swatches}
					size="xs"
					value={layer.shadowColor ?? '#000000'}
					showSwatches={false}
					onchange={(v) => patch({ shadowColor: v })}
				/>
			</PropertyField>
			<PropertyField
				label={ct('Blur')}
				modified={fieldModified('blur')}
				onreset={() => resetField('blur')}
			>
				<Slider
					size="sm"
					variant="inset"
					min={0}
					max={40}
					step={1}
					value={layer.blur ?? 0}
					showValue
					valuePosition="inline"
					unit="px"
					oninput={(v) => patch({ blur: v })}
				/>
			</PropertyField>
		</PropertyGroup>

		{#if layer.kind === 'image' || layer.kind === 'video'}
			<PropertyGroup title={layer.kind === 'video' ? ct('Video') : ct('Image')}>
				{#key layer.id}
					<FileUploader
						variant="single"
						label=""
						helperText=""
						accept={layer.kind === 'video' ? 'video/*' : 'image/*'}
						src={layer.src}
						srcName={layer.name}
						maxSizeMb={200}
						onchange={replaceMedia}
						onclear={() => patch({ src: undefined })}
					/>
				{/key}
				<PropertyField
					label={ct('Source')}
					exposed={exposedFlag('src')}
					onexpose={(v) => toggleExpose('src', 'Source', v)}
				>
					<Input
						size="sm"
						value={layer.src ?? ''}
						placeholder={ct('https://…')}
						oninput={(e) =>
							patch({ src: (e.currentTarget as HTMLInputElement).value || undefined })}
					/>
				</PropertyField>
				<PropertyField label={ct('Look')}>
					<div class="gap-1 flex flex-wrap">
						{#each imageFilterPresets as preset (preset.id)}
							<button
								type="button"
								class={[
									'rounded-md px-2 py-1 text-xs font-medium',
									layer.brightness === preset.brightness &&
									layer.contrast === preset.contrast &&
									layer.saturate === preset.saturate
										? 'bg-brand-500/15 text-brand-700'
										: 'bg-surface-overlay text-secondary'
								]}
								onclick={() =>
									patch({
										brightness: preset.brightness,
										contrast: preset.contrast,
										saturate: preset.saturate
									})}
							>
								{preset.label}
							</button>
						{/each}
					</div>
				</PropertyField>
				<PropertyField
					label={ct('Brightness')}
					modified={fieldModified('brightness')}
					onreset={() => resetField('brightness')}
				>
					<Slider
						size="sm"
						variant="inset"
						min={0}
						max={200}
						step={1}
						value={layer.brightness ?? 100}
						showValue
						valuePosition="inline"
						unit="%"
						form=""
						oninput={(v) => patch({ brightness: v })}
					/>
				</PropertyField>
				<PropertyField
					label={ct('Contrast')}
					modified={fieldModified('contrast')}
					onreset={() => resetField('contrast')}
				>
					<Slider
						size="sm"
						variant="inset"
						min={0}
						max={200}
						step={1}
						value={layer.contrast ?? 100}
						showValue
						valuePosition="inline"
						unit="%"
						form=""
						oninput={(v) => patch({ contrast: v })}
					/>
				</PropertyField>
				<PropertyField
					label={ct('Saturation')}
					modified={fieldModified('saturate')}
					onreset={() => resetField('saturate')}
				>
					<Slider
						size="sm"
						variant="inset"
						min={0}
						max={200}
						step={1}
						value={layer.saturate ?? 100}
						showValue
						valuePosition="inline"
						unit="%"
						form=""
						oninput={(v) => patch({ saturate: v })}
					/>
				</PropertyField>
				<PropertyField
					label={ct('Fit')}
					modified={fieldModified('objectFit')}
					onreset={() => resetField('objectFit')}
				>
					<Select
						size="xs"
						options={fitOptions}
						value={layer.objectFit ?? 'cover'}
						onchange={(v) =>
							patch({
								objectFit: v as CanvasLayer['objectFit'],
								mediaScale: 1,
								mediaX: 0.5,
								mediaY: 0.5
							})}
					/>
				</PropertyField>
				<PropertyField
					label={ct('Zoom')}
					modified={fieldModified('mediaScale')}
					onreset={() => resetField('mediaScale')}
				>
					<Slider
						size="sm"
						variant="inset"
						min={layer.objectFit === 'cover' || layer.objectFit == null ? 1 : 0.25}
						max={6}
						step={0.05}
						value={layer.mediaScale ?? 1}
						showValue
						valuePosition="inline"
						form=""
						oninput={(v) => patch({ mediaScale: v })}
					/>
				</PropertyField>
				<PropertyField
					label={ct('Position X')}
					modified={fieldModified('mediaX')}
					onreset={() => resetField('mediaX')}
				>
					<Slider
						size="sm"
						variant="inset"
						min={0}
						max={100}
						step={1}
						value={Math.round((layer.mediaX ?? 0.5) * 100)}
						showValue
						valuePosition="inline"
						unit="%"
						form=""
						oninput={(v) => patch({ mediaX: v / 100 })}
					/>
				</PropertyField>
				<PropertyField
					label={ct('Position Y')}
					modified={fieldModified('mediaY')}
					onreset={() => resetField('mediaY')}
				>
					<Slider
						size="sm"
						variant="inset"
						min={0}
						max={100}
						step={1}
						value={Math.round((layer.mediaY ?? 0.5) * 100)}
						showValue
						valuePosition="inline"
						unit="%"
						form=""
						oninput={(v) => patch({ mediaY: v / 100 })}
					/>
				</PropertyField>
				<PropertyField
					label={ct('Corner radius')}
					exposed={exposedFlag('borderRadius')}
					onexpose={(v) => toggleExpose('borderRadius', 'Corner radius', v)}
					modified={fieldModified('borderRadius')}
					onreset={() => resetField('borderRadius')}
				>
					<Slider
						size="sm"
						variant="inset"
						min={0}
						max={200}
						step={1}
						value={layer.borderRadius ?? 0}
						showValue
						valuePosition="inline"
						unit="px"
						oninput={(v) => patch({ borderRadius: v })}
					/>
				</PropertyField>
			</PropertyGroup>
		{/if}

		{#if layer.kind === 'text' || layer.kind === 'sticky'}
			<PropertyGroup title={layer.kind === 'sticky' ? ct('Sticky note') : ct('Text')}>
				<PropertyField
					label={ct('Content')}
					exposed={exposedFlag('text')}
					onexpose={(v) => toggleExpose('text', 'Content', v)}
					modified={fieldModified('text')}
					onreset={() => resetField('text')}
				>
					<div class="min-w-0 relative w-full">
						<Textarea
							rows={2}
							placeholder={ct('Write the text…')}
							class="[&_textarea]:min-h-9 [&_textarea]:py-1.5 [&_textarea]:pr-8 [&_textarea]:text-xs [&_textarea]:resize-none"
							value={layer.text ?? ''}
							oninput={(e) => patch({ text: (e.currentTarget as HTMLTextAreaElement).value })}
						/>
						<div class="top-0.5 right-0.5 absolute">
							<Tooltip content={ct('Open large editor')} side="left">
								<IconButton
									label={ct('Edit content')}
									size="xs"
									variant="ghost"
									onclick={() => (contentEditorOpen = true)}
								>
									<Maximize2 class="h-3.5 w-3.5" />
								</IconButton>
							</Tooltip>
						</div>
					</div>
				</PropertyField>
				<PropertyField
					label={ct('Auto size')}
					modified={fieldModified('autoSize')}
					onreset={() => resetField('autoSize')}
					valueAlign="end"
				>
					<Toggle
						checked={layer.autoSize ?? layer.kind === 'text'}
						onchange={(v) => patch({ autoSize: v })}
						size="sm"
					/>
				</PropertyField>
				<PropertyField
					label={ct('Font')}
					modified={fieldModified('fontFamily')}
					onreset={() => resetField('fontFamily')}
				>
					<Select
						size="xs"
						options={fontOptions}
						value={layer.fontFamily ?? 'default'}
						onchange={(v) => patch({ fontFamily: v === 'default' ? undefined : v })}
					/>
				</PropertyField>
				<PropertyField
					label={ct('Size')}
					exposed={exposedFlag('fontSize')}
					onexpose={(v) => toggleExpose('fontSize', 'Size', v)}
					modified={fieldModified('fontSize')}
					onreset={() => resetField('fontSize')}
				>
					<Input
						type="number"
						size="sm"
						value={String(layer.fontSize ?? 32)}
						oninput={(e) =>
							patch({ fontSize: Number((e.currentTarget as HTMLInputElement).value) })}
					/>
				</PropertyField>
				<PropertyField
					label={ct('Weight')}
					modified={fieldModified('fontWeight')}
					onreset={() => resetField('fontWeight')}
				>
					<Select
						size="xs"
						options={weightOptions}
						value={String(layer.fontWeight ?? 600)}
						onchange={(v) => patch({ fontWeight: v })}
					/>
				</PropertyField>
				<PropertyField
					label={ct('Style')}
					modified={fieldModified('fontStyle')}
					onreset={() => resetField('fontStyle')}
				>
					<Select
						size="xs"
						options={styleOptions}
						value={layer.fontStyle ?? 'normal'}
						onchange={(v) => patch({ fontStyle: v as CanvasLayer['fontStyle'] })}
					/>
				</PropertyField>
				<PropertyField
					label={ct('Decoration')}
					modified={fieldModified('textDecoration')}
					onreset={() => resetField('textDecoration')}
				>
					<Select
						size="xs"
						options={decoOptions}
						value={layer.textDecoration ?? 'none'}
						onchange={(v) => patch({ textDecoration: v as CanvasLayer['textDecoration'] })}
					/>
				</PropertyField>
				<PropertyField
					label={ct('Align')}
					modified={fieldModified('textAlign')}
					onreset={() => resetField('textAlign')}
				>
					<div
						class="gap-0 rounded-xl border-border bg-surface-elevated p-0.5 shadow-sm flex w-full items-center justify-between border"
						role="toolbar"
						aria-label={ct('Text align')}
					>
						{#each textAlignDock as action (action.id)}
							{@const Icon = action.icon}
							{@const active = (layer.textAlign ?? 'left') === action.id}
							<Tooltip content={action.label} side="top" class="min-w-0 flex-1">
								<IconButton
									label={action.label}
									size="xs"
									variant={active ? 'secondary' : 'ghost'}
									class="w-full"
									aria-pressed={active}
									onclick={() => patch({ textAlign: action.id })}
								>
									<Icon class="h-3.5 w-3.5" />
								</IconButton>
							</Tooltip>
						{/each}
					</div>
				</PropertyField>
				<PropertyField
					label={ct('Color')}
					exposed={exposedFlag('color')}
					onexpose={(v) => toggleExpose('color', 'Color', v)}
					modified={fieldModified('color')}
					onreset={() => resetField('color')}
				>
					<ColorPicker
						{swatches}
						size="xs"
						value={layer.color ?? '#0f172a'}
						onchange={(v) => patch({ color: v })}
					/>
				</PropertyField>
				{#if layer.kind === 'text'}
					<PropertyField
						label={ct('Background')}
						exposed={exposedFlag('textBackground')}
						onexpose={(v) => toggleExpose('textBackground', 'Background', v)}
						modified={fieldModified('textBackground')}
						onreset={() => resetField('textBackground')}
					>
						<ColorPicker
							{swatches}
							size="xs"
							value={layer.textBackground ?? '#ffffff'}
							alpha
							onchange={(v) => patch({ textBackground: v })}
						/>
					</PropertyField>
				{/if}
				{#if layer.kind === 'sticky'}
					<PropertyField
						label={ct('Note color')}
						exposed={exposedFlag('fill')}
						onexpose={(v) => toggleExpose('fill', 'Note color', v)}
						modified={fieldModified('fill')}
						onreset={() => resetField('fill')}
					>
						<ColorPicker
							{swatches}
							size="xs"
							value={layer.fill ?? '#fef08a'}
							onchange={(v) => patch({ fill: v })}
						/>
					</PropertyField>
				{/if}
				<PropertyField
					label={ct('Letter spacing')}
					modified={fieldModified('letterSpacing')}
					onreset={() => resetField('letterSpacing')}
				>
					<Input
						type="number"
						size="sm"
						value={String(layer.letterSpacing ?? 0)}
						oninput={(e) =>
							patch({ letterSpacing: Number((e.currentTarget as HTMLInputElement).value) })}
					/>
				</PropertyField>
				<PropertyField
					label={ct('Line height')}
					modified={fieldModified('lineHeight')}
					onreset={() => resetField('lineHeight')}
				>
					<Input
						type="number"
						size="sm"
						step={0.05}
						value={String(layer.lineHeight ?? 1.25)}
						oninput={(e) =>
							patch({ lineHeight: Number((e.currentTarget as HTMLInputElement).value) })}
					/>
				</PropertyField>
			</PropertyGroup>
			<Dialog
				bind:open={contentEditorOpen}
				title={ct('Edit content')}
				description={ct('Changes apply to the canvas as you type.')}
				size="lg"
				confirmLabel={ct('Done')}
				showCancel={false}
			>
				<Textarea
					rows={12}
					autofocus
					placeholder={ct('Write the text…')}
					value={layer.text ?? ''}
					oninput={(e) => patch({ text: (e.currentTarget as HTMLTextAreaElement).value })}
				/>
			</Dialog>
		{/if}

		{#if shapeKinds.includes(layer.kind) && layer.kind !== 'sticky'}
			<PropertyGroup title={ct('Appearance')}>
				<PropertyField
					label={ct('Fill')}
					exposed={exposedFlag('fill')}
					onexpose={(v) => toggleExpose('fill', 'Fill', v)}
					modified={fieldModified('fill')}
					onreset={() => resetField('fill')}
				>
					<ColorPicker
						{swatches}
						size="xs"
						value={layer.fill ?? '#3b82f6'}
						onchange={(v) => patch({ fill: v })}
					/>
				</PropertyField>
				{#if layer.kind === 'rect' || layer.kind === 'roundRect' || layer.kind === 'border'}
					<PropertyField
						label={ct('Corner radius')}
						exposed={exposedFlag('borderRadius')}
						onexpose={(v) => toggleExpose('borderRadius', 'Corner radius', v)}
						modified={fieldModified('borderRadius')}
						onreset={() => resetField('borderRadius')}
					>
						<Slider
							size="sm"
							variant="inset"
							min={0}
							max={200}
							step={1}
							value={layer.borderRadius ?? 0}
							showValue
							valuePosition="inline"
							unit="px"
							oninput={(v) => patch({ borderRadius: v })}
						/>
					</PropertyField>
				{/if}
				<PropertyField
					label={ct('Stroke')}
					exposed={exposedFlag('stroke')}
					onexpose={(v) => toggleExpose('stroke', 'Stroke', v)}
					modified={fieldModified('stroke')}
					onreset={() => resetField('stroke')}
				>
					<ColorPicker
						{swatches}
						size="xs"
						value={layer.stroke ?? '#000000'}
						onchange={(v) => patch({ stroke: v })}
					/>
				</PropertyField>
				{#if layer.kind === 'line' || layer.kind === 'arrow' || layer.stroke}
					<PropertyField
						label={ct('Stroke width')}
						exposed={exposedFlag('strokeWidth')}
						onexpose={(v) => toggleExpose('strokeWidth', 'Stroke width', v)}
					>
						<Input
							type="number"
							size="sm"
							value={String(layer.strokeWidth ?? 4)}
							oninput={(e) =>
								patch({ strokeWidth: Number((e.currentTarget as HTMLInputElement).value) })}
						/>
					</PropertyField>
				{/if}
			</PropertyGroup>
		{/if}
	{/if}

	{#if doc && !layer && selectionCount <= 1}
		<PropertyGroup title={widgetDefinition ? ct('Widget artboard') : ct('Artboard')}>
			{#if widgetDefinition}
				<div class="gap-2 px-1 grid grid-cols-2">
					<PropertyField label={ct('Width')}>
						<Input
							type="number"
							size="sm"
							value={String(doc.width)}
							oninput={(e) =>
								patchDoc({
									width: Math.max(24, Number((e.currentTarget as HTMLInputElement).value) || 24)
								})}
						/>
					</PropertyField>
					<PropertyField label={ct('Height')}>
						<Input
							type="number"
							size="sm"
							value={String(doc.height)}
							oninput={(e) =>
								patchDoc({
									height: Math.max(24, Number((e.currentTarget as HTMLInputElement).value) || 24)
								})}
						/>
					</PropertyField>
				</div>
			{:else}
				<p class="px-1 text-muted text-[11px]">{doc.width} × {doc.height}px</p>
			{/if}
			<PropertyField label={ct('Background')}>
				<ColorPicker
					{swatches}
					size="xs"
					value={doc.background || '#ffffff'}
					alpha
					onchange={(v) => patchDoc({ background: v })}
				/>
			</PropertyField>
			{#if widgetDefinition}
				<p class="px-1 pt-1 text-muted text-[10px]">
					{ct(
						'Select a layer to edit it. Use the eye icon on properties to expose them on instances.'
					)}
				</p>
			{/if}
		</PropertyGroup>
	{/if}
</div>
