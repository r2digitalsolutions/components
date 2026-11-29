<script lang="ts">
	import { ct } from '$lib/utils/canvasI18n.js';
	import EditorShell from '$lib/components/organisms/EditorShell/EditorShell.svelte';
	import MediaAssetBrowser from '$lib/components/molecules/MediaAssetBrowser/MediaAssetBrowser.svelte';
	import MediaLayerList from '$lib/components/molecules/MediaLayerList/MediaLayerList.svelte';
	import MediaStage from '$lib/components/molecules/MediaStage/MediaStage.svelte';
	import CanvasPageStrip from './CanvasPageStrip.svelte';
	import CanvasQuickDock from './CanvasQuickDock.svelte';
	import CanvasInspector from '$lib/components/molecules/CanvasInspector/CanvasInspector.svelte';
	import CanvasElementsPanel, {
		type CanvasElementDef
	} from '$lib/components/molecules/CanvasElementsPanel/CanvasElementsPanel.svelte';
	import ContextMenu from '$lib/components/molecules/ContextMenu/ContextMenu.svelte';
	import type { ContextMenuItem } from '$lib/components/molecules/ContextMenu/ContextMenu.svelte';
	import BulkActionBar from '$lib/components/molecules/BulkActionBar/BulkActionBar.svelte';
	import Dock from '$lib/components/molecules/Dock/Dock.svelte';
	import DockItem from '$lib/components/molecules/Dock/DockItem.svelte';
	import Panel from '$lib/components/molecules/Panel/Panel.svelte';
	import SplitPane from '$lib/components/molecules/SplitPane/SplitPane.svelte';
	import IconButton from '$lib/components/atoms/IconButton/IconButton.svelte';
	import Menubar, { type MenubarItem } from '$lib/components/organisms/Menubar/Menubar.svelte';
	import Select from '$lib/components/molecules/Select/Select.svelte';
	import DropdownMenu, {
		type DropdownItem
	} from '$lib/components/molecules/DropdownMenu/DropdownMenu.svelte';
	import {
		CANVAS_PRESETS,
		INSTAGRAM_GRID_PRESET_ID,
		alignLayerRect,
		applyTextAutoSize,
		blankCanvasPage,
		cloneCanvasLayers,
		createCanvasGuide,
		createCanvasLayer,
		createPathFromDocPoints,
		defaultSlotFromRect,
		documentWithPages,
		emptyCanvasDocument,
		INSTAGRAM_GRID,
		instagramGridGuides,
		migrateCanvasDocument,
		pagesOf,
		projectPage,
		writePage,
		type CanvasAlign,
		type CanvasDocument,
		type CanvasLayer,
		type CanvasLayerKind,
		type CanvasPage,
		type CanvasPreset
	} from '$lib/utils/canvasDocument.js';
	import {
		deleteSubtree,
		duplicateSubtree,
		fitGroupsToChildren,
		getAncestors,
		isContainerKind,
		isEffectivelyLocked,
		isLayoutPositionLocked,
		computeAbsoluteRects,
		contentPadding,
		reparentLayer,
		reorderSiblings,
		resizeLayersToCanvas,
		resolveSlotRect,
		getSubtreeIds,
		scaleSubtreeAbsolute,
		shouldAutoSizeChildren,
		stepAxis,
		syncSlotFromRect,
		ungroupLayers,
		wrapSelection,
		slotFromLocalRect
	} from '$lib/utils/canvasHierarchy.js';
	import {
		breakWidgetInstance,
		createWidgetFromSelection,
		deleteWidgetDefinition,
		duplicateWidgetDefinition,
		placeWidgetInstance,
		renameWidgetDefinition,
		setExposedProp,
		setInstanceOverride,
		syncInstanceSizesToDefinition,
		updateWidgetDefinition
	} from '$lib/utils/canvasWidget.js';
	import {
		createCanvasHistory,
		pushCanvasHistory,
		redoCanvasHistory,
		undoCanvasHistory,
		type CanvasHistoryState
	} from '$lib/utils/canvasHistory.js';
	import {
		downloadBlob,
		exportCanvasBlob,
		type CanvasExportFormat
	} from '$lib/utils/canvasExport.js';
	import { toast } from '$lib/components/organisms/Toast/toast.svelte.js';
	import type { MediaAsset } from '$lib/utils/mediaTracks.js';
	import Undo2 from '@lucide/svelte/icons/undo-2';
	import Redo2 from '@lucide/svelte/icons/redo-2';
	import CopyPlus from '@lucide/svelte/icons/copy-plus';
	import Download from '@lucide/svelte/icons/download';
	import PanelLeft from '@lucide/svelte/icons/panel-left';
	import PanelRight from '@lucide/svelte/icons/panel-right';
	import ZoomIn from '@lucide/svelte/icons/zoom-in';
	import ZoomOut from '@lucide/svelte/icons/zoom-out';
	import Grid3x3 from '@lucide/svelte/icons/grid-3x3';
	import Magnet from '@lucide/svelte/icons/magnet';
	import Monitor from '@lucide/svelte/icons/monitor';
	import Tablet from '@lucide/svelte/icons/tablet';
	import Smartphone from '@lucide/svelte/icons/smartphone';
	import Copy from '@lucide/svelte/icons/copy';
	import Trash2 from '@lucide/svelte/icons/trash-2';
	import Lock from '@lucide/svelte/icons/lock';
	import Unlock from '@lucide/svelte/icons/unlock';
	import EyeOff from '@lucide/svelte/icons/eye-off';
	import BringToFront from '@lucide/svelte/icons/bring-to-front';
	import ArrowDownToLine from '@lucide/svelte/icons/arrow-down-to-line';
	import AlignHorizontalJustifyCenter from '@lucide/svelte/icons/align-horizontal-justify-center';
	import AlignStartVertical from '@lucide/svelte/icons/align-start-vertical';
	import AlignCenterVertical from '@lucide/svelte/icons/align-center-vertical';
	import AlignEndVertical from '@lucide/svelte/icons/align-end-vertical';
	import AlignStartHorizontal from '@lucide/svelte/icons/align-start-horizontal';
	import AlignCenterHorizontal from '@lucide/svelte/icons/align-center-horizontal';
	import AlignEndHorizontal from '@lucide/svelte/icons/align-end-horizontal';
	import AlignCenter from '@lucide/svelte/icons/align-center';
	import Maximize2 from '@lucide/svelte/icons/maximize-2';
	import FileJson from '@lucide/svelte/icons/file-json';
	import ImageIcon from '@lucide/svelte/icons/image';
	import FileImage from '@lucide/svelte/icons/file-image';
	import SeparatorVertical from '@lucide/svelte/icons/separator-vertical';
	import SeparatorHorizontal from '@lucide/svelte/icons/separator-horizontal';
	import Eye from '@lucide/svelte/icons/eye';
	import Pencil from '@lucide/svelte/icons/pencil';
	import TextCursorInput from '@lucide/svelte/icons/text-cursor-input';
	import Group from '@lucide/svelte/icons/group';
	import Ungroup from '@lucide/svelte/icons/ungroup';
	import Component from '@lucide/svelte/icons/component';
	import ChevronLeft from '@lucide/svelte/icons/chevron-left';
	import Tooltip from '$lib/components/atoms/Tooltip/Tooltip.svelte';
	import Scaling from '@lucide/svelte/icons/scaling';
	import ArrowUp from '@lucide/svelte/icons/arrow-up';
	import ArrowDown from '@lucide/svelte/icons/arrow-down';
	import AlignHorizontalSpaceAround from '@lucide/svelte/icons/align-horizontal-space-around';
	import AlignVerticalSpaceAround from '@lucide/svelte/icons/align-vertical-space-around';
	import ClipboardPaste from '@lucide/svelte/icons/clipboard-paste';

	interface CanvasEditorProps {
		value?: CanvasDocument;
		assets?: MediaAsset[];
		zoom?: number;
		/**
		 * `frame` opens on the cover photo so it can be panned and zoomed.
		 * `edit` is the full canvas: panels, menu and component search.
		 */
		mode?: 'edit' | 'frame';
		/** Hide the built-in menu when the host already has one. */
		showMenu?: boolean;
		showGrid?: boolean;
		showGuides?: boolean;
		snap?: boolean;
		showSidebar?: boolean;
		showInspector?: boolean;
		stageFrame?: 'edit' | 'desktop' | 'tablet' | 'mobile';
		class?: string;
		onchange?: (doc: CanvasDocument) => void;
		onassetschange?: (assets: MediaAsset[]) => void;
		/** Brand colours: offered first in the colour pickers and as shapes in Elements. */
		brandColors?: string[];
		/** Extra fonts (loaded by the host), offered first in the font list. */
		fonts?: { value: string; label: string }[];
		/** The host's own elements (stickers, logos…), shown first in Elements. */
		extraElements?: CanvasElementDef[];
		/** Sizes in the size menu (the built-in list by default). */
		presets?: CanvasPreset[];
		/** The Lienzo / Escritorio / Tablet / Móvil preview switch (wide screens only). */
		showFrames?: boolean;
		/** Changing the canvas size also fits the content to it («magic resize»). */
		resizeContent?: boolean;
		onexport?: (payload: {
			format: CanvasExportFormat;
			document: CanvasDocument;
			blob?: Blob;
		}) => void;
	}

	let {
		value = $bindable(emptyCanvasDocument()),
		assets = $bindable<MediaAsset[]>([]),
		zoom = $bindable(1),
		mode = 'edit',
		showMenu = true,
		showGrid = $bindable(false),
		showGuides = $bindable(true),
		snap = $bindable(true),
		showSidebar = $bindable(true),
		showInspector = $bindable(true),
		stageFrame = $bindable<'edit' | 'desktop' | 'tablet' | 'mobile'>('edit'),
		class: className = '',
		onchange,
		onassetschange,
		brandColors = [],
		fonts = [],
		extraElements = [],
		presets = CANVAS_PRESETS as unknown as CanvasPreset[],
		showFrames = true,
		resizeContent = $bindable(true),
		onexport
	}: CanvasEditorProps = $props();

	/** Brand colours as shapes in Elements, then the host's own elements. */
	const panelExtra = $derived<CanvasElementDef[]>([
		...brandColors.map((color, i): CanvasElementDef => ({
			id: `brand-${i}`,
			label: color,
			kind: 'roundRect',
			group: 'Brand colors',
			swatch: color,
			partial: { name: ct('Brand color'), fill: color, borderRadius: 16, rect: { w: 240, h: 240 } }
		})),
		...extraElements
	]);

	/** Copied layers (with their children) and copied style, inside the editor. */
	let clipboard = $state<CanvasLayer[] | null>(null);
	let pasteCount = 0;
	let styleClipboard = $state<Partial<CanvasLayer> | null>(null);
	const styleKeys = [
		'fill',
		'stroke',
		'strokeWidth',
		'fontSize',
		'fontWeight',
		'fontFamily',
		'fontStyle',
		'textDecoration',
		'letterSpacing',
		'lineHeight',
		'textAlign',
		'color',
		'textBackground',
		'borderRadius',
		'shadowBlur',
		'shadowColor',
		'blur',
		'brightness',
		'contrast',
		'saturate',
		'opacity'
	] as const;

	// Ensure v2 document shape and a page list (older files are one sheet).
	$effect.pre(() => {
		if (value.version !== 2 || !value.widgets) {
			value = migrateCanvasDocument(value);
		}
		if (!value.pages?.length) {
			value = documentWithPages(value);
		}
	});

	let selectedIds = $state<string[]>([]);
	let editingTextId = $state<string | null>(null);
	let frameBoot = false;
	let assetsSize = $state(58);
	let sidebarTab = $state<'elements' | 'uploads' | 'widgets'>('elements');
	let cellSize = $state(8);
	let drawMode = $state(false);
	let ctxOpen = $state(false);
	let ctxAnchor = $state<{ x: number; y: number } | null>(null);
	let ctxLayerId = $state<string | null>(null);
	let exporting = $state(false);
	/** When set, stage edits this widget definition instead of the scene. */
	let editingWidgetId = $state<string | null>(null);
	let history = $state<CanvasHistoryState>(createCanvasHistory(value));
	let applyingHistory = false;
	let activePageId = $state('');
	type PageSnap = { width: number; height: number; page: CanvasPage };
	type PageHist = { past: string[]; future: string[]; last: string };
	let pageHistory = $state<Record<string, PageHist>>({});
	let syncInstanceSizes = $state(true);
	const toolOn = 'bg-neutral-200 text-neutral-950 dark:bg-neutral-700 dark:text-neutral-50';

	const gridSizeOptions = [
		{ value: '4', label: '4px' },
		{ value: '8', label: '8px' },
		{ value: '16', label: '16px' },
		{ value: '24', label: '24px' },
		{ value: '32', label: '32px' },
		{ value: '48', label: '48px' }
	];

	const editingWidget = $derived(
		editingWidgetId ? ((value.widgets ?? []).find((w) => w.id === editingWidgetId) ?? null) : null
	);

	const designPages = $derived(pagesOf(value));
	const resolvedPageId = $derived(
		designPages.some((page) => page.id === activePageId) ? activePageId : (designPages[0]?.id ?? '')
	);
	const activePageHist = $derived(pageHistory[resolvedPageId]);
	const canUndo = $derived(
		editingWidgetId ? history.past.length > 0 : (activePageHist?.past.length ?? 0) > 0
	);
	const canRedo = $derived(
		editingWidgetId ? history.future.length > 0 : (activePageHist?.future.length ?? 0) > 0
	);

	const stageDoc = $derived.by((): CanvasDocument => {
		if (!editingWidget) return projectPage(value, resolvedPageId);
		return {
			...value,
			width: editingWidget.width,
			height: editingWidget.height,
			background: editingWidget.background ?? '#ffffff',
			layers: editingWidget.layers,
			guides: [],
			widgets: value.widgets
		};
	});

	$effect(() => {
		if (mode !== 'frame' || frameBoot) return;
		const image =
			stageDoc.layers.find((layer) => layer.kind === 'image' && layer.name === 'Cover') ??
			stageDoc.layers.find((layer) => layer.kind === 'image');
		frameBoot = true;
		showSidebar = false;
		showInspector = false;
		if (image) selectedIds = [image.id];
	});

	const menuItems = $derived<MenubarItem[]>([
		{
			id: 'file',
			label: ct('File'),
			items: [
				{ id: 'export-png', label: ct('Export PNG') },
				{ id: 'export-jpeg', label: ct('Export JPEG') }
			]
		},
		{
			id: 'edit',
			label: ct('Edit'),
			items: [
				{ id: 'undo', label: ct('Undo'), shortcut: '⌘Z', disabled: !canUndo },
				{ id: 'redo', label: ct('Redo'), shortcut: '⇧⌘Z', disabled: !canRedo },
				{ id: 'cut', label: ct('Cut'), shortcut: '⌘X', disabled: selectedIds.length === 0 },
				{ id: 'copy', label: ct('Copy'), shortcut: '⌘C', disabled: selectedIds.length === 0 },
				{ id: 'paste', label: ct('Paste'), shortcut: '⌘V', disabled: !clipboard },
				{
					id: 'duplicate',
					label: ct('Duplicate'),
					shortcut: '⌘D',
					disabled: selectedIds.length === 0
				},
				{ id: 'select-all', label: ct('Select all'), shortcut: '⌘A' },
				{ id: 'copy-style', label: ct('Copy style'), disabled: selectedIds.length !== 1 },
				{
					id: 'paste-style',
					label: ct('Paste style'),
					disabled: !styleClipboard || selectedIds.length === 0
				},
				{
					id: 'delete',
					label: ct('Delete selection'),
					destructive: true,
					shortcut: '⌫',
					disabled: selectedIds.length === 0
				}
			]
		},
		{
			id: 'arrange',
			label: ct('Arrange'),
			items: [
				{
					id: 'bring-front',
					label: ct('Bring to front'),
					shortcut: '⇧⌘]',
					disabled: !selectedIds.length
				},
				{
					id: 'forward',
					label: ct('Bring forward'),
					shortcut: '⌘]',
					disabled: !selectedIds.length
				},
				{
					id: 'backward',
					label: ct('Send backward'),
					shortcut: '⌘[',
					disabled: !selectedIds.length
				},
				{
					id: 'send-back',
					label: ct('Send to back'),
					shortcut: '⇧⌘[',
					disabled: !selectedIds.length
				},
				{
					id: 'distribute-h',
					label: ct('Distribute horizontally'),
					disabled: selectedIds.length < 3
				},
				{ id: 'distribute-v', label: ct('Distribute vertically'), disabled: selectedIds.length < 3 }
			]
		},
		{
			id: 'view',
			label: ct('View'),
			items: [
				{ id: 'grid', label: ct('Grid'), checked: showGrid },
				{ id: 'snap', label: ct('Snap'), checked: snap },
				{ id: 'guides', label: ct('Guides'), checked: showGuides },
				{ id: 'panels', label: ct('Panels'), checked: showSidebar && showInspector },
				{ id: 'desktop', label: ct('Desktop') },
				{ id: 'tablet', label: ct('Tablet') },
				{ id: 'mobile', label: ct('Mobile') }
			]
		}
	]);

	const selectedLayer = $derived(
		selectedIds.length === 1 ? (stageDoc.layers.find((l) => l.id === selectedIds[0]) ?? null) : null
	);
	const zoomLabel = $derived(zoom === 1 ? ct('Fit') : `${Math.round(zoom * 100)}%`);
	const presetValue = $derived(
		presets.find((p) => p.width === value.width && p.height === value.height)?.id ?? 'custom'
	);
	const presetOptions = $derived([
		...presets.map((p) => ({ value: p.id, label: p.label })),
		...(presetValue === 'custom'
			? [{ value: 'custom', label: `${value.width}×${value.height}` }]
			: [])
	]);

	const wrapItems: DropdownItem[] = [
		{
			id: 'group',
			label: ct('Group'),
			icon: Group,
			description: ct('Logical folder — no layout')
		},
		{
			id: 'border',
			label: ct('Border'),
			description: ct('Background panel that can clip children')
		},
		{
			id: 'overlay',
			label: ct('Overlay'),
			description: ct('Stack children on top of each other')
		},
		{
			id: 'canvasPanel',
			label: ct('Canvas Panel'),
			description: ct('Absolute-positioned children (UMG canvas)')
		},
		{
			id: 'hBox',
			label: ct('Horizontal Box'),
			description: ct('Lay out children in a row')
		},
		{
			id: 'vBox',
			label: ct('Vertical Box'),
			description: ct('Lay out children in a column')
		},
		{
			id: 'scrollBox',
			label: ct('Scroll Box'),
			description: ct('Scrollable container')
		},
		{
			id: 'wrapBox',
			label: ct('Wrap Box'),
			description: ct('Flow children and wrap to next line')
		},
		{
			id: 'uniformGrid',
			label: ct('Uniform Grid'),
			description: ct('Fixed columns grid')
		},
		{
			id: 'sizeBox',
			label: ct('Size Box'),
			description: ct('Constrain child size')
		},
		{ id: 'sep-w', label: '', separator: true },
		{
			id: 'widget',
			label: ct('Create Widget'),
			icon: Component,
			description: ct('Reusable User Widget from selection')
		},
		{ id: 'sep-u', label: '', separator: true },
		{
			id: 'detach',
			label: ct('Remove from parent'),
			description: ct('Move out of group / wrapper (keep parent)')
		},
		{
			id: 'ungroup',
			label: ct('Ungroup / unwrap'),
			description: ct('Dissolve selected group and keep children')
		}
	];

	const alignItems: DropdownItem[] = [
		{ id: 'left', label: ct('Align left'), icon: AlignStartVertical },
		{ id: 'center-h', label: ct('Align center'), icon: AlignCenterVertical },
		{ id: 'right', label: ct('Align right'), icon: AlignEndVertical },
		{ id: 'sep-a', label: '', separator: true },
		{ id: 'top', label: ct('Align top'), icon: AlignStartHorizontal },
		{ id: 'center-v', label: ct('Align middle'), icon: AlignCenterHorizontal },
		{ id: 'bottom', label: ct('Align bottom'), icon: AlignEndHorizontal },
		{ id: 'sep-b', label: '', separator: true },
		{ id: 'center', label: ct('Center on canvas'), icon: AlignCenter },
		{ id: 'full', label: ct('Fill canvas'), icon: Maximize2 },
		{ id: 'sep-d', label: '', separator: true },
		{ id: 'distribute-h', label: ct('Distribute horizontally'), icon: AlignHorizontalSpaceAround },
		{ id: 'distribute-v', label: ct('Distribute vertically'), icon: AlignVerticalSpaceAround }
	];

	const selectionAlignDock = alignItems.filter(
		(item): item is DropdownItem & { icon: typeof AlignStartVertical } =>
			!item.separator &&
			Boolean(item.icon) &&
			item.id !== 'full' &&
			!item.id.startsWith('distribute')
	);

	const exportItems: DropdownItem[] = [
		{
			id: 'png',
			label: ct('PNG image'),
			icon: ImageIcon,
			description: ct('Lossless · transparent ok')
		},
		{ id: 'jpeg', label: ct('JPEG image'), icon: FileImage, description: ct('Smaller file size') },
		{ id: 'sep-e', label: '', separator: true },
		{
			id: 'json',
			label: ct('JSON document'),
			icon: FileJson,
			description: ct('Editable project data')
		}
	];

	const ctxItems = $derived.by((): ContextMenuItem[] => {
		const focusIds = ctxLayerId && !selectedIds.includes(ctxLayerId) ? [ctxLayerId] : selectedIds;
		const hasParent = focusIds.some((id) => {
			const l = stageDoc.layers.find((x) => x.id === id);
			return !!l?.parentId;
		});
		const canUngroup = focusIds.some((id) => {
			const l = stageDoc.layers.find((x) => x.id === id);
			return !!l && (l.kind === 'group' || isContainerKind(l.kind));
		});
		return [
			{ id: 'duplicate', label: ct('Duplicate'), shortcut: '⌘D' },
			{ id: 'copy', label: ct('Copy'), shortcut: '⌘C' },
			{ id: 'paste', label: ct('Paste'), shortcut: '⌘V', disabled: !clipboard },
			{ id: 'copy-style', label: ct('Copy style') },
			{ id: 'paste-style', label: ct('Paste style'), disabled: !styleClipboard },
			{ id: 'sep-order', label: '', separator: true },
			{ id: 'bring-front', label: ct('Bring to front'), shortcut: '⇧⌘]' },
			{ id: 'forward', label: ct('Bring forward'), shortcut: '⌘]' },
			{ id: 'backward', label: ct('Send backward'), shortcut: '⌘[' },
			{ id: 'send-back', label: ct('Send to back'), shortcut: '⇧⌘[' },
			{ id: 'sep-wrap', label: '', separator: true },
			{ id: 'hdr-wrap', label: ct('Add parent'), header: true },
			{
				id: 'group',
				label: ct('Group'),
				shortcut: '⌘G',
				description: ct('Logical folder — no layout')
			},
			{
				id: 'wrap-border',
				label: ct('Border'),
				description: ct('Background panel that can clip children')
			},
			{
				id: 'wrap-overlay',
				label: ct('Overlay'),
				description: ct('Stack children on top of each other')
			},
			{
				id: 'wrap-canvasPanel',
				label: ct('Canvas Panel'),
				description: ct('Absolute-positioned children')
			},
			{
				id: 'wrap-hBox',
				label: ct('Horizontal Box'),
				description: ct('Lay out children in a row')
			},
			{
				id: 'wrap-vBox',
				label: ct('Vertical Box'),
				description: ct('Lay out children in a column')
			},
			{
				id: 'wrap-scrollBox',
				label: ct('Scroll Box'),
				description: ct('Scrollable container')
			},
			{
				id: 'wrap-wrapBox',
				label: ct('Wrap Box'),
				description: ct('Flow children and wrap lines')
			},
			{
				id: 'wrap-uniformGrid',
				label: ct('Uniform Grid'),
				description: ct('Fixed columns grid')
			},
			{
				id: 'create-widget',
				label: ct('Create Widget'),
				description: ct('Reusable User Widget from selection')
			},
			{ id: 'sep-detach', label: '', separator: true },
			{
				id: 'detach',
				label: ct('Remove from parent'),
				disabled: !hasParent,
				description: ct('Move out of group / wrapper')
			},
			{
				id: 'ungroup',
				label: ct('Ungroup / unwrap'),
				shortcut: '⇧⌘G',
				disabled: !canUngroup,
				description: ct('Dissolve selected container')
			},
			{ id: 'sep1', label: '', separator: true },
			{ id: 'lock', label: ct('Lock / Unlock') },
			{ id: 'hide', label: ct('Hide') },
			{ id: 'sep2', label: '', separator: true },
			{ id: 'delete', label: ct('Delete'), destructive: true, shortcut: '⌫' }
		];
	});

	function pageSnap(doc: CanvasDocument, pageId: string): string {
		const page = pagesOf(doc).find((item) => item.id === pageId) ?? pagesOf(doc)[0];
		const snap: PageSnap = { width: doc.width, height: doc.height, page };
		return JSON.stringify(snap);
	}

	function seedPageHistory(doc: CanvasDocument, pageId: string) {
		if (!pageId || pageHistory[pageId]) return;
		pageHistory = {
			...pageHistory,
			[pageId]: { past: [], future: [], last: pageSnap(doc, pageId) }
		};
	}

	function applyPageSnap(doc: CanvasDocument, raw: string): CanvasDocument {
		const snap = JSON.parse(raw) as PageSnap;
		return {
			...writePage(doc, snap.page.id, snap.page),
			width: snap.width,
			height: snap.height
		};
	}

	function emit(next: CanvasDocument) {
		const migrated = migrateCanvasDocument(next);
		if (editingWidgetId) {
			if (!applyingHistory) {
				history = pushCanvasHistory(history, migrated);
			} else {
				history = { ...history, last: JSON.stringify(migrated) };
			}
			value = migrated;
			onchange?.(value);
			return;
		}
		const pageId = resolvedPageId;
		seedPageHistory(value, pageId);
		const stored = {
			...writePage(migrated, pageId, {
				background: migrated.background,
				layers: migrated.layers,
				guides: migrated.guides,
				guidesLocked: migrated.guidesLocked
			}),
			width: migrated.width,
			height: migrated.height,
			widgets: migrated.widgets ?? []
		};
		const snap = pageSnap(stored, pageId);
		const hist = pageHistory[pageId] ?? { past: [], future: [], last: snap };
		if (!applyingHistory && snap !== hist.last) {
			pageHistory = {
				...pageHistory,
				[pageId]: {
					past: [...hist.past, hist.last].slice(-80),
					future: [],
					last: snap
				}
			};
		} else if (applyingHistory) {
			pageHistory = {
				...pageHistory,
				[pageId]: { ...hist, last: snap }
			};
		}
		value = stored;
		onchange?.(value);
	}

	function undo() {
		if (editingWidgetId) {
			const result = undoCanvasHistory(history);
			if (!result) return;
			applyingHistory = true;
			history = result.state;
			value = migrateCanvasDocument(result.doc);
			applyingHistory = false;
			onchange?.(value);
			selectedIds = selectedIds.filter((id) => stageDoc.layers.some((l) => l.id === id));
			return;
		}
		const pageId = resolvedPageId;
		const hist = pageHistory[pageId];
		if (!hist?.past.length) return;
		const prev = hist.past[hist.past.length - 1];
		applyingHistory = true;
		pageHistory = {
			...pageHistory,
			[pageId]: {
				past: hist.past.slice(0, -1),
				future: [hist.last, ...hist.future].slice(0, 80),
				last: prev
			}
		};
		value = applyPageSnap(value, prev);
		applyingHistory = false;
		onchange?.(value);
		selectedIds = selectedIds.filter((id) => value.layers.some((l) => l.id === id));
	}

	function redo() {
		if (editingWidgetId) {
			const result = redoCanvasHistory(history);
			if (!result) return;
			applyingHistory = true;
			history = result.state;
			value = migrateCanvasDocument(result.doc);
			applyingHistory = false;
			onchange?.(value);
			selectedIds = selectedIds.filter((id) => stageDoc.layers.some((l) => l.id === id));
			return;
		}
		const pageId = resolvedPageId;
		const hist = pageHistory[pageId];
		if (!hist?.future.length) return;
		const next = hist.future[0];
		applyingHistory = true;
		pageHistory = {
			...pageHistory,
			[pageId]: {
				past: [...hist.past, hist.last].slice(-80),
				future: hist.future.slice(1),
				last: next
			}
		};
		value = applyPageSnap(value, next);
		applyingHistory = false;
		onchange?.(value);
		selectedIds = selectedIds.filter((id) => value.layers.some((l) => l.id === id));
	}

	function showPage(pageId: string, pages = pagesOf(value)) {
		activePageId = pageId;
		const next = projectPage({ ...value, pages }, pageId);
		seedPageHistory(next, pageId);
		value = next;
		selectedIds = [];
		editingTextId = null;
		onchange?.(value);
	}

	function addPage() {
		const instagram =
			value.width === INSTAGRAM_GRID.width && value.height === INSTAGRAM_GRID.height;
		const page = blankCanvasPage({
			name: `Hoja ${designPages.length + 1}`,
			background: '#ffffff',
			guides: instagram ? instagramGridGuides() : []
		});
		showPage(page.id, [...designPages, page]);
	}

	function duplicatePage(pageId: string) {
		const source = designPages.find((page) => page.id === pageId);
		if (!source) return;
		const copy = blankCanvasPage({
			name: `${source.name?.trim() || 'Hoja'} copia`,
			background: source.background,
			layers: cloneCanvasLayers(source.layers),
			guides: (source.guides ?? []).map((guide) =>
				createCanvasGuide(guide.orientation, guide.position, { locked: guide.locked })
			),
			guidesLocked: source.guidesLocked
		});
		const index = designPages.findIndex((page) => page.id === pageId);
		const pages = [...designPages];
		pages.splice(index + 1, 0, copy);
		showPage(copy.id, pages);
	}

	function deletePage(pageId: string) {
		if (designPages.length < 2) return;
		const index = designPages.findIndex((page) => page.id === pageId);
		const pages = designPages.filter((page) => page.id !== pageId);
		const neighbor = pages[Math.min(index, pages.length - 1)];
		showPage(neighbor.id, pages);
	}

	function movePage(pageId: string, direction: -1 | 1) {
		const pages = [...designPages];
		const index = pages.findIndex((page) => page.id === pageId);
		const target = index + direction;
		if (index < 0 || target < 0 || target >= pages.length) return;
		const [item] = pages.splice(index, 1);
		pages.splice(target, 0, item);
		value = projectPage({ ...value, pages }, resolvedPageId);
		onchange?.(value);
	}

	function emitStageLayers(layers: CanvasLayer[], extra?: Partial<CanvasDocument>) {
		const width = extra?.width ?? stageDoc.width;
		const height = extra?.height ?? stageDoc.height;
		const fitted = fitGroupsToChildren(layers, { width, height });
		if (editingWidgetId) {
			let next = updateWidgetDefinition(value, editingWidgetId, (d) => ({
				...d,
				layers: fitted,
				width: extra?.width ?? d.width,
				height: extra?.height ?? d.height,
				background: extra?.background ?? d.background
			}));
			const sizeChanged = extra?.width != null || extra?.height != null;
			if (sizeChanged && syncInstanceSizes) {
				next = syncInstanceSizesToDefinition(next, editingWidgetId);
			}
			emit(next);
			return;
		}
		emit({ ...value, ...extra, layers: fitted });
	}

	function patchLayer(layer: CanvasLayer) {
		const rootSize = { width: stageDoc.width, height: stageDoc.height };
		const prev = stageDoc.layers.find((l) => l.id === layer.id);
		let layers = stageDoc.layers.map((l) => (l.id === layer.id ? layer : l));
		if (prev && (shouldAutoSizeChildren(layer) || isContainerKind(layer.kind))) {
			const prevAbs = computeAbsoluteRects(stageDoc.layers, rootSize).get(prev.id) ?? prev.rect;
			const nextAbs = computeAbsoluteRects(layers, rootSize).get(layer.id) ?? layer.rect;
			if (Math.abs(nextAbs.w - prevAbs.w) > 0.5 || Math.abs(nextAbs.h - prevAbs.h) > 0.5) {
				layers = scaleSubtreeAbsolute(stageDoc.layers, layer.id, prevAbs, nextAbs, rootSize, {
					scaleDescendants: shouldAutoSizeChildren(layer)
				});
			}
		}
		emitStageLayers(layers);
	}

	function addLayer(layer: CanvasLayer, opts?: { parentId?: string | null }) {
		let parentId: string | null = null;
		if (opts?.parentId !== undefined) {
			if (opts.parentId) {
				const candidate = stageDoc.layers.find((l) => l.id === opts.parentId);
				if (candidate && isContainerKind(candidate.kind)) parentId = candidate.id;
			}
		} else if (selectedIds.length === 1) {
			const candidate = stageDoc.layers.find((l) => l.id === selectedIds[0]);
			if (candidate && isContainerKind(candidate.kind)) parentId = candidate.id;
		}

		let nextLayers = [...stageDoc.layers, layer];
		if (parentId) {
			nextLayers = reparentLayer(nextLayers, layer.id, parentId, {
				width: stageDoc.width,
				height: stageDoc.height
			});
		}
		emitStageLayers(nextLayers);
		selectedIds = [layer.id];
	}

	function nextOffset() {
		const n = stageDoc.layers.length;
		return { x: 80 + (n % 8) * 24, y: 80 + (n % 8) * 24 };
	}

	function addFromAsset(asset: MediaAsset) {
		const kind = asset.kind === 'audio' ? 'image' : asset.kind;
		const offset = nextOffset();
		addLayer(
			createCanvasLayer(kind, {
				name: asset.name,
				src: asset.src,
				text: asset.kind === 'text' ? 'Text' : undefined,
				zIndex: stageDoc.layers.length,
				rect: {
					x: offset.x,
					y: offset.y,
					w: asset.kind === 'text' ? 280 : 320,
					h: asset.kind === 'text' ? 80 : 240
				}
			})
		);
	}

	function addElement(
		def: CanvasElementDef,
		at?: { x?: number; y?: number; parentId?: string | null }
	) {
		if (def.tool === 'pen') {
			drawMode = true;
			return;
		}
		const base = def.partial ?? {};
		const defaults = { w: 240, h: 160 };
		const rectSize = base.rect ?? defaults;
		let w = rectSize.w;
		let h = rectSize.h;
		let x: number;
		let y: number;

		// Resolve nest target the same way addLayer does (selected container or explicit parentId).
		let nestParentId: string | null | undefined = at?.parentId;
		if (nestParentId === undefined && selectedIds.length === 1) {
			const candidate = stageDoc.layers.find((l) => l.id === selectedIds[0]);
			if (candidate && isContainerKind(candidate.kind)) nestParentId = candidate.id;
		}
		const nesting = nestParentId !== undefined ? { parentId: nestParentId } : undefined;

		const fillRootCanvas =
			def.kind === 'canvasPanel' &&
			!nestParentId &&
			at?.x == null &&
			!stageDoc.layers.some((l) => (l.parentId ?? null) === null && l.kind === 'canvasPanel');

		if (fillRootCanvas) {
			x = 0;
			y = 0;
			w = stageDoc.width;
			h = stageDoc.height;
		} else if (at?.x != null && at?.y != null) {
			x = Math.min(Math.max(0, Math.round(at.x - w / 2)), Math.max(0, stageDoc.width - w));
			y = Math.min(Math.max(0, Math.round(at.y - h / 2)), Math.max(0, stageDoc.height - h));
			if (snap) {
				x = Math.round(x / cellSize) * cellSize;
				y = Math.round(y / cellSize) * cellSize;
			}
		} else if (nestParentId) {
			// Spawn in absolute coords inside the parent so reparent doesn't create negative locals (e.g. -20).
			const absMap = computeAbsoluteRects(stageDoc.layers, {
				width: stageDoc.width,
				height: stageDoc.height
			});
			const pa = absMap.get(nestParentId);
			const parent = stageDoc.layers.find((l) => l.id === nestParentId);
			if (pa) {
				const pad = parent ? contentPadding(parent) : { left: 0, top: 0, right: 0, bottom: 0 };
				const cw = Math.max(1, pa.w - pad.left - pad.right);
				const ch = Math.max(1, pa.h - pad.top - pad.bottom);
				x = Math.round(pa.x + pad.left + Math.max(0, (cw - w) / 2));
				y = Math.round(pa.y + pad.top + Math.max(0, (ch - h) / 2));
			} else {
				const offset = nextOffset();
				x = offset.x;
				y = offset.y;
			}
		} else {
			const offset = nextOffset();
			x = offset.x;
			y = offset.y;
		}
		addLayer(
			createCanvasLayer(def.kind, {
				...base,
				name: fillRootCanvas ? (base.name ?? 'Root Canvas') : base.name,
				zIndex: stageDoc.layers.length,
				rect: { x, y, w, h },
				slot: fillRootCanvas
					? {
							anchors: { minX: 0, minY: 0, maxX: 1, maxY: 1 },
							offsets: { left: 0, top: 0, right: 0, bottom: 0 }
						}
					: defaultSlotFromRect({ x, y, w, h }),
				slotName: base.slotName,
				columns: base.columns,
				gap: base.gap,
				clipChildren: base.clipChildren
			}),
			nesting
		);
	}

	function setZoom(next: number) {
		zoom = Math.min(3, Math.max(0.25, Math.round(next * 100) / 100));
	}

	function addGuide(orientation: 'horizontal' | 'vertical') {
		const position =
			orientation === 'vertical' ? Math.round(stageDoc.width / 2) : Math.round(stageDoc.height / 2);
		emit({
			...value,
			guides: [...(value.guides ?? []), createCanvasGuide(orientation, position)]
		});
		showGuides = true;
	}

	function toggleGuidesLocked() {
		emit({ ...value, guidesLocked: !value.guidesLocked });
	}

	function parentContentSize(
		layer: CanvasLayer,
		absMap: Map<string, { x: number; y: number; w: number; h: number }>
	) {
		const parentId = layer.parentId ?? null;
		let bounds = { width: stageDoc.width, height: stageDoc.height };
		if (!parentId) return bounds;
		const parent = stageDoc.layers.find((p) => p.id === parentId);
		const parentAbs = absMap.get(parentId);
		if (parent && parentAbs) {
			const pad = contentPadding(parent);
			bounds = {
				width: Math.max(1, parentAbs.w - pad.left - pad.right),
				height: Math.max(1, parentAbs.h - pad.top - pad.bottom)
			};
		}
		return bounds;
	}

	function nudgeSelected(dirX: -1 | 0 | 1, dirY: -1 | 0 | 1, coarse: boolean) {
		if (!selectedIds.length || (!dirX && !dirY)) return;
		const set = new Set(selectedIds);
		const absMap = computeAbsoluteRects(stageDoc.layers, {
			width: stageDoc.width,
			height: stageDoc.height
		});
		const stepOpts = { snap, cell: cellSize, coarse };
		emitStageLayers(
			stageDoc.layers.map((l) => {
				if (!set.has(l.id) || isEffectivelyLocked(stageDoc.layers, l.id)) return l;
				if (getAncestors(stageDoc.layers, l.id).some((a) => set.has(a.id))) return l;
				if (isLayoutPositionLocked(stageDoc.layers, l.id)) return l;
				const bounds = parentContentSize(l, absMap);
				const local = l.slot ? resolveSlotRect(bounds, l.slot) : l.rect;
				const rect = {
					...local,
					x: dirX ? stepAxis(local.x, dirX, stepOpts) : local.x,
					y: dirY ? stepAxis(local.y, dirY, stepOpts) : local.y
				};
				return syncSlotFromRect({ ...l, rect }, bounds);
			})
		);
	}

	function applyPreset(id: string) {
		if (editingWidgetId) return;
		const preset = presets.find((p) => p.id === id);
		if (!preset) return;
		if (id === INSTAGRAM_GRID_PRESET_ID) {
			emit({
				...value,
				width: preset.width,
				height: preset.height,
				guides: instagramGridGuides(),
				guidesLocked: false
			});
			zoom = 0.25;
			return;
		}
		resizeTo(preset.width, preset.height);
		zoom = 1;
	}

	/** New canvas size; with `resizeContent`, every sheet's layers are fitted to it. */
	function resizeTo(width: number, height: number) {
		if (!resizeContent || (width === value.width && height === value.height)) {
			emit({ ...value, width, height });
			return;
		}
		const from = { width: value.width, height: value.height };
		const to = { width, height };
		const pages = pagesOf(value).map((page) =>
			page.id === resolvedPageId
				? page
				: { ...page, layers: resizeLayersToCanvas(page.layers, from, to) }
		);
		emit({
			...value,
			pages,
			width,
			height,
			layers: resizeLayersToCanvas(value.layers, from, to),
			guides: (value.guides ?? []).map((g) => ({
				...g,
				position: Math.round(
					(g.position / (g.orientation === 'vertical' ? from.width : from.height)) *
						(g.orientation === 'vertical' ? width : height)
				)
			}))
		});
	}

	/**
	 * The selected layers and everything inside them, ready to paste: the top ones are moved to
	 * the root with their position on the canvas.
	 */
	function selectionSubtree(ids = selectedIds): CanvasLayer[] {
		const wanted = new Set<string>();
		for (const id of ids) for (const sub of getSubtreeIds(stageDoc.layers, id)) wanted.add(sub);
		const absMap = computeAbsoluteRects(stageDoc.layers, {
			width: stageDoc.width,
			height: stageDoc.height
		});
		const picked = stageDoc.layers.filter((l) => wanted.has(l.id));
		return JSON.parse(
			JSON.stringify(
				picked.map((l) => {
					if (l.parentId && wanted.has(l.parentId)) return l;
					const rect = absMap.get(l.id) ?? l.rect;
					return { ...l, parentId: null, rect, slot: defaultSlotFromRect(rect) };
				})
			)
		);
	}

	function copySelected() {
		if (!selectedIds.length) return;
		clipboard = selectionSubtree();
		pasteCount = 0;
		toast.success(ct('Copied'));
	}

	function cutSelected() {
		if (!selectedIds.length) return;
		clipboard = selectionSubtree();
		pasteCount = 0;
		deleteSelected();
	}

	function pasteClipboard() {
		if (!clipboard?.length) return;
		pasteCount += 1;
		const offset = 24 * pasteCount;
		const z = stageDoc.layers.length;
		const placed = cloneCanvasLayers(clipboard).map((l, i) => {
			if (l.parentId) return l;
			const rect = { ...l.rect, x: l.rect.x + offset, y: l.rect.y + offset };
			return { ...l, zIndex: z + i, rect, slot: defaultSlotFromRect(rect) };
		});
		emitStageLayers([...stageDoc.layers, ...placed]);
		selectedIds = placed.filter((l) => !l.parentId).map((l) => l.id);
	}

	function copyStyle() {
		const layer = stageDoc.layers.find((l) => l.id === selectedIds[0]);
		if (!layer) return;
		const style: Record<string, unknown> = {};
		for (const key of styleKeys) if (layer[key] !== undefined) style[key] = layer[key];
		styleClipboard = style as Partial<CanvasLayer>;
		toast.success(ct('Copied'));
	}

	function pasteStyle() {
		if (!styleClipboard || !selectedIds.length) return;
		const set = new Set(selectedIds);
		const style = styleClipboard;
		emitStageLayers(
			stageDoc.layers.map((l) => {
				if (!set.has(l.id)) return l;
				const isText = l.kind === 'text' || l.kind === 'sticky';
				const next: Record<string, unknown> = { ...l };
				for (const [key, v] of Object.entries(style)) {
					const textOnly =
						key.startsWith('font') ||
						key.startsWith('text') ||
						key === 'letterSpacing' ||
						key === 'lineHeight' ||
						key === 'color';
					if (textOnly && !isText) continue;
					next[key] = v;
				}
				return next as unknown as CanvasLayer;
			})
		);
	}

	/** Moves the selection one step up (+1) or down (-1) among its siblings. */
	function stepOrder(direction: 1 | -1) {
		const set = new Set(selectedIds);
		let layers = stageDoc.layers;
		const parents = new Set(
			stageDoc.layers.filter((l) => set.has(l.id)).map((l) => l.parentId ?? null)
		);
		for (const pid of parents) {
			const order = layers
				.filter((l) => (l.parentId ?? null) === pid)
				.sort((a, b) => a.zIndex - b.zIndex)
				.map((l) => l.id);
			const idx = direction === 1 ? [...order.keys()].reverse() : [...order.keys()];
			for (const i of idx) {
				const j = i + direction;
				if (!set.has(order[i]) || j < 0 || j >= order.length || set.has(order[j])) continue;
				[order[i], order[j]] = [order[j], order[i]];
			}
			layers = reorderSiblings(layers, pid, order);
		}
		emitStageLayers(layers);
	}

	/** Even space between three or more layers (by their outer edges), keeping the first and last. */
	function distributeSelected(axis: 'x' | 'y') {
		const rootSize = { width: stageDoc.width, height: stageDoc.height };
		const absMap = computeAbsoluteRects(stageDoc.layers, rootSize);
		const set = new Set(selectedIds);
		const items = stageDoc.layers
			.filter(
				(l) => set.has(l.id) && !getAncestors(stageDoc.layers, l.id).some((a) => set.has(a.id))
			)
			.filter((l) => !isEffectivelyLocked(stageDoc.layers, l.id))
			.map((l) => ({ l, r: absMap.get(l.id) ?? l.rect }));
		if (items.length < 3) return;
		const pos = (r: { x: number; y: number }) => (axis === 'x' ? r.x : r.y);
		const len = (r: { w: number; h: number }) => (axis === 'x' ? r.w : r.h);
		items.sort((a, b) => pos(a.r) - pos(b.r));
		const start = pos(items[0].r);
		const end = Math.max(...items.map((it) => pos(it.r) + len(it.r)));
		const total = items.reduce((sum, it) => sum + len(it.r), 0);
		const gap = (end - start - total) / (items.length - 1);
		let cursor = start;
		let layers = stageDoc.layers;
		for (const it of items) {
			const target = { ...it.r, [axis]: Math.round(cursor) };
			cursor += len(it.r) + gap;
			const current = computeAbsoluteRects(layers, rootSize).get(it.l.id) ?? it.r;
			if (Math.abs(pos(current) - pos(target)) < 0.5) continue;
			layers = scaleSubtreeAbsolute(layers, it.l.id, current, target, rootSize);
		}
		emitStageLayers(layers);
	}

	function alignSelected(align: CanvasAlign | 'distribute-h' | 'distribute-v') {
		if (align === 'distribute-h' || align === 'distribute-v') {
			distributeSelected(align === 'distribute-h' ? 'x' : 'y');
			return;
		}
		if (!selectedIds.length) return;
		const set = new Set(selectedIds);
		const absMap = computeAbsoluteRects(stageDoc.layers, {
			width: stageDoc.width,
			height: stageDoc.height
		});
		emitStageLayers(
			stageDoc.layers.map((l) => {
				if (!set.has(l.id)) return l;
				if (isEffectivelyLocked(stageDoc.layers, l.id)) return l;
				if (isLayoutPositionLocked(stageDoc.layers, l.id)) return l;
				const parentId = l.parentId ?? null;
				let bounds = { width: stageDoc.width, height: stageDoc.height };
				if (parentId) {
					const parent = stageDoc.layers.find((p) => p.id === parentId);
					const parentAbs = absMap.get(parentId);
					if (parent && parentAbs) {
						const pad = contentPadding(parent);
						bounds = {
							width: Math.max(1, parentAbs.w - pad.left - pad.right),
							height: Math.max(1, parentAbs.h - pad.top - pad.bottom)
						};
					}
				}
				const rect = alignLayerRect(l.rect, bounds, align);
				const anchors = l.slot?.anchors ?? { minX: 0, minY: 0, maxX: 0, maxY: 0 };
				const slot = {
					...slotFromLocalRect(bounds, rect, anchors),
					padding: l.slot?.padding,
					sizeRule: l.slot?.sizeRule,
					alignment: l.slot?.alignment,
					order: l.slot?.order
				};
				return applyTextAutoSize(l, { ...l, rect, slot }, l.rect, rect);
			})
		);
	}

	function deleteSelected() {
		if (!selectedIds.length) return;
		const next = deleteSubtree({ ...stageDoc, widgets: value.widgets }, selectedIds);
		emitStageLayers(next.layers);
		selectedIds = [];
	}

	function duplicateSelected() {
		const result = duplicateSubtree({ ...stageDoc, widgets: value.widgets }, selectedIds);
		emitStageLayers(result.doc.layers);
		selectedIds = result.newIds;
	}

	function bringFront() {
		const set = new Set(selectedIds);
		const byParent = new Map<string | null, string[]>();
		for (const l of stageDoc.layers) {
			if (!set.has(l.id)) continue;
			const pid = l.parentId ?? null;
			const list = byParent.get(pid) ?? [];
			list.push(l.id);
			byParent.set(pid, list);
		}
		let layers = stageDoc.layers;
		for (const [pid, ids] of byParent) {
			const siblings = layers
				.filter((l) => (l.parentId ?? null) === pid)
				.sort((a, b) => a.zIndex - b.zIndex)
				.map((l) => l.id);
			const rest = siblings.filter((id) => !set.has(id));
			const selected = siblings.filter((id) => set.has(id));
			layers = reorderSiblings(layers, pid, [...rest, ...selected]);
		}
		emitStageLayers(layers);
	}

	function sendBack() {
		const set = new Set(selectedIds);
		let layers = stageDoc.layers;
		const parents = new Set(
			stageDoc.layers.filter((l) => set.has(l.id)).map((l) => l.parentId ?? null)
		);
		for (const pid of parents) {
			const siblings = layers
				.filter((l) => (l.parentId ?? null) === pid)
				.sort((a, b) => a.zIndex - b.zIndex)
				.map((l) => l.id);
			const rest = siblings.filter((id) => !set.has(id));
			const selected = siblings.filter((id) => set.has(id));
			layers = reorderSiblings(layers, pid, [...selected, ...rest]);
		}
		emitStageLayers(layers);
	}

	function wrapSelected(kind: CanvasLayerKind, ids = selectedIds) {
		if (!ids.length) {
			toast.warning(ct('Select one or more layers to wrap'));
			return;
		}
		const result = wrapSelection(
			{ ...stageDoc, version: 2, widgets: value.widgets ?? [] },
			ids,
			kind
		);
		if (!result) {
			toast.warning(ct('Could not wrap selection'));
			return;
		}
		emitStageLayers(result.doc.layers);
		selectedIds = [result.wrapperId];
	}

	function groupSelected(ids = selectedIds) {
		wrapSelected('group', ids);
	}

	function ungroupSelected() {
		if (selectedIds.length !== 1) return;
		const id = selectedIds[0];
		const layer = stageDoc.layers.find((l) => l.id === id);
		if (!layer || (layer.kind !== 'group' && !isContainerKind(layer.kind))) return;
		const kids = stageDoc.layers.filter((l) => (l.parentId ?? null) === id).map((l) => l.id);
		const next = ungroupLayers({ ...stageDoc, version: 2, widgets: value.widgets ?? [] }, id);
		emitStageLayers(next.layers);
		selectedIds = kids;
	}

	/** Move selected layers out of their current parent (grandparent or root). */
	function detachSelected() {
		const rootSize = { width: stageDoc.width, height: stageDoc.height };
		let layers = stageDoc.layers;
		let changed = false;
		for (const id of selectedIds) {
			const layer = layers.find((l) => l.id === id);
			if (!layer?.parentId) continue;
			const parent = layers.find((l) => l.id === layer.parentId);
			const newParentId = parent?.parentId ?? null;
			layers = reparentLayer(layers, id, newParentId, rootSize);
			changed = true;
		}
		if (changed) emitStageLayers(layers);
	}

	function createWidgetSelected() {
		if (editingWidgetId) return;
		if (!selectedIds.length) {
			toast.warning(ct('Select one or more layers to create a widget'));
			return;
		}
		const result = createWidgetFromSelection(value, selectedIds, 'Widget');
		if (!result) {
			toast.warning(ct('Create Widget failed'), ct('Layers must share the same parent'));
			return;
		}
		emit(result.doc);
		selectedIds = [result.instanceId];
		toast.success(ct('Widget created'));
	}

	function handleWrapMenu(id: string) {
		if (id === 'group') groupSelected();
		else if (id === 'widget') createWidgetSelected();
		else if (id === 'detach') detachSelected();
		else if (id === 'ungroup') ungroupSelected();
		else wrapSelected(id as CanvasLayerKind);
	}

	function handleCtx(id: string) {
		const targetId = ctxLayerId;
		const focusIds = targetId && !selectedIds.includes(targetId) ? [targetId] : selectedIds;
		if (targetId && !selectedIds.includes(targetId)) selectedIds = [targetId];
		if (id === 'duplicate') duplicateSelected();
		else if (id === 'copy') copySelected();
		else if (id === 'paste') pasteClipboard();
		else if (id === 'copy-style') copyStyle();
		else if (id === 'paste-style') pasteStyle();
		else if (id === 'forward') stepOrder(1);
		else if (id === 'backward') stepOrder(-1);
		else if (id === 'delete') deleteSelected();
		else if (id === 'bring-front') bringFront();
		else if (id === 'send-back') sendBack();
		else if (id === 'group') groupSelected(focusIds);
		else if (id === 'ungroup') ungroupSelected();
		else if (id === 'detach') detachSelected();
		else if (id.startsWith('wrap-')) wrapSelected(id.slice(5) as CanvasLayerKind, focusIds);
		else if (id === 'create-widget') createWidgetSelected();
		else if (id === 'lock') {
			const set = new Set(selectedIds);
			emitStageLayers(
				stageDoc.layers.map((l) => (set.has(l.id) ? { ...l, locked: !l.locked } : l))
			);
		} else if (id === 'hide') {
			const set = new Set(selectedIds);
			emitStageLayers(stageDoc.layers.map((l) => (set.has(l.id) ? { ...l, visible: false } : l)));
			selectedIds = [];
		}
	}

	function handleBulk(id: string) {
		if (id === 'duplicate') duplicateSelected();
		else if (id === 'delete') deleteSelected();
		else if (id === 'lock') {
			const set = new Set(selectedIds);
			emitStageLayers(stageDoc.layers.map((l) => (set.has(l.id) ? { ...l, locked: true } : l)));
		} else if (id === 'hide') {
			const set = new Set(selectedIds);
			emitStageLayers(stageDoc.layers.map((l) => (set.has(l.id) ? { ...l, visible: false } : l)));
			selectedIds = [];
		} else if (id === 'front') bringFront();
		else if (id === 'back') sendBack();
		else if (id === 'distribute-h') distributeSelected('x');
		else if (id === 'distribute-v') distributeSelected('y');
		else if (id === 'group') groupSelected();
		else if (id === 'detach') detachSelected();
		else if (id === 'ungroup') ungroupSelected();
		else if (id === 'widget') createWidgetSelected();
		else if (
			[
				'border',
				'overlay',
				'canvasPanel',
				'hBox',
				'vBox',
				'scrollBox',
				'wrapBox',
				'uniformGrid',
				'sizeBox'
			].includes(id)
		) {
			wrapSelected(id as CanvasLayerKind);
		}
	}

	function selectFromList(id: string, e?: MouseEvent) {
		if (e?.shiftKey || e?.metaKey || e?.ctrlKey) {
			const set = new Set(selectedIds);
			if (set.has(id)) set.delete(id);
			else set.add(id);
			selectedIds = [...set];
		} else {
			selectedIds = [id];
		}
	}

	function isEditingText(target: EventTarget | null): boolean {
		if (!(target instanceof HTMLElement)) return false;
		if (target.isContentEditable || target.closest('[contenteditable="true"]')) return true;
		const field = target.closest('textarea, select, input');
		if (!field) return false;
		if (field instanceof HTMLTextAreaElement || field instanceof HTMLSelectElement) return true;
		if (field instanceof HTMLInputElement) {
			const type = (field.type || 'text').toLowerCase();
			return (
				type !== 'number' &&
				type !== 'range' &&
				type !== 'checkbox' &&
				type !== 'radio' &&
				type !== 'button' &&
				type !== 'hidden'
			);
		}
		return false;
	}

	function handleKeydown(e: KeyboardEvent) {
		const t = e.target as HTMLElement | null;
		const arrow =
			e.key === 'ArrowLeft' ||
			e.key === 'ArrowRight' ||
			e.key === 'ArrowUp' ||
			e.key === 'ArrowDown';
		if (arrow && selectedIds.length && !isEditingText(e.target)) {
			if (drawMode) return;
			e.preventDefault();
			const dirX: -1 | 0 | 1 = e.key === 'ArrowLeft' ? -1 : e.key === 'ArrowRight' ? 1 : 0;
			const dirY: -1 | 0 | 1 = e.key === 'ArrowUp' ? -1 : e.key === 'ArrowDown' ? 1 : 0;
			nudgeSelected(dirX, dirY, e.shiftKey);
			return;
		}
		if (editingTextId && e.key === 'Escape') {
			e.preventDefault();
			(document.activeElement as HTMLElement | null)?.blur?.();
			editingTextId = null;
			return;
		}
		if (t?.closest?.('input, textarea, select, [contenteditable="true"]')) return;

		if (drawMode) {
			if (e.key === 'Escape') drawMode = false;
			return;
		}

		if (e.key === 'Delete' || e.key === 'Backspace') {
			if (!selectedIds.length) return;
			e.preventDefault();
			deleteSelected();
		}
		if ((e.metaKey || e.ctrlKey) && !e.shiftKey && e.key.toLowerCase() === 'c') {
			if (window.getSelection()?.toString()) return;
			e.preventDefault();
			copySelected();
			return;
		}
		if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'x') {
			e.preventDefault();
			cutSelected();
			return;
		}
		if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'v' && clipboard?.length) {
			e.preventDefault();
			pasteClipboard();
			return;
		}
		if ((e.metaKey || e.ctrlKey) && (e.key === ']' || e.key === '}')) {
			e.preventDefault();
			if (e.shiftKey) bringFront();
			else stepOrder(1);
			return;
		}
		if ((e.metaKey || e.ctrlKey) && (e.key === '[' || e.key === '{')) {
			e.preventDefault();
			if (e.shiftKey) sendBack();
			else stepOrder(-1);
			return;
		}
		if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'd') {
			e.preventDefault();
			duplicateSelected();
		}
		if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'g') {
			e.preventDefault();
			if (e.shiftKey) ungroupSelected();
			else groupSelected();
		}
		if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'z') {
			e.preventDefault();
			if (e.shiftKey) redo();
			else undo();
			return;
		}
		if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'y') {
			e.preventDefault();
			redo();
			return;
		}
		if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'a') {
			e.preventDefault();
			// Contextual select: siblings under shared parent, or root layers
			if (selectedIds.length === 1) {
				const cur = stageDoc.layers.find((l) => l.id === selectedIds[0]);
				const pid = cur?.parentId ?? null;
				selectedIds = stageDoc.layers.filter((l) => (l.parentId ?? null) === pid).map((l) => l.id);
			} else if (selectedIds.length > 1) {
				const parents = new Set(
					selectedIds.map((id) => stageDoc.layers.find((l) => l.id === id)?.parentId ?? null)
				);
				if (parents.size === 1) {
					const pid = [...parents][0];
					selectedIds = stageDoc.layers
						.filter((l) => (l.parentId ?? null) === pid)
						.map((l) => l.id);
				} else {
					selectedIds = stageDoc.layers
						.filter((l) => (l.parentId ?? null) === null)
						.map((l) => l.id);
				}
			} else {
				selectedIds = stageDoc.layers.filter((l) => (l.parentId ?? null) === null).map((l) => l.id);
			}
			return;
		}
		if ((e.metaKey || e.ctrlKey) && (e.key === '=' || e.key === '+')) {
			e.preventDefault();
			setZoom(zoom + 0.1);
		}
		if ((e.metaKey || e.ctrlKey) && e.key === '-') {
			e.preventDefault();
			setZoom(zoom - 0.1);
		}
		if ((e.metaKey || e.ctrlKey) && e.key === '0') {
			e.preventDefault();
			setZoom(1);
		}
		if (e.key === 'Escape') {
			if (drawMode) {
				drawMode = false;
				return;
			}
			if (selectedIds.length) {
				selectedIds = [];
				return;
			}
			if (editingWidgetId) {
				exitWidgetEdit();
				return;
			}
		}
	}

	async function handleExport(format: CanvasExportFormat) {
		if (exporting) return;
		exporting = true;
		try {
			if (format === 'json') {
				const blob = new Blob([JSON.stringify(value, null, 2)], { type: 'application/json' });
				onexport?.({ format: 'json', document: value, blob });
				downloadBlob(blob, 'canvas-document.json');
				return;
			}
			const blob = await exportCanvasBlob(projectPage(value, resolvedPageId), format);
			onexport?.({ format, document: projectPage(value, resolvedPageId), blob });
			downloadBlob(blob, format === 'jpeg' ? 'canvas.jpg' : 'canvas.png');
		} catch (err) {
			console.error('Canvas export failed', err);
		} finally {
			exporting = false;
		}
	}

	function exitWidgetEdit() {
		if (!editingWidgetId) return;
		editingWidgetId = null;
		history = createCanvasHistory(value);
		selectedIds = selectedIds.filter((id) => value.layers.some((l) => l.id === id));
	}

	function enterWidgetEdit(definitionId: string) {
		const def = (value.widgets ?? []).find((w) => w.id === definitionId);
		if (!def) return;
		editingWidgetId = definitionId;
		history = createCanvasHistory(value);
		const roots = def.layers.filter((l) => (l.parentId ?? null) === null);
		selectedIds = roots.length ? [roots.sort((a, b) => a.zIndex - b.zIndex)[0].id] : [];
		zoom = 1;
		sidebarTab = 'elements';
	}

	function deleteWidget(definitionId: string) {
		const next = deleteWidgetDefinition(value, definitionId);
		if (editingWidgetId === definitionId) {
			exitWidgetEdit();
			selectedIds = [];
		} else {
			selectedIds = selectedIds.filter((id) => next.layers.some((l) => l.id === id));
		}
		emit(next);
	}

	function renameWidget(definitionId: string) {
		const def = (value.widgets ?? []).find((w) => w.id === definitionId);
		if (!def) return;
		const name = window.prompt(ct('Widget name'), def.name);
		if (name == null) return;
		emit(renameWidgetDefinition(value, definitionId, name));
	}

	function duplicateWidget(definitionId: string) {
		const result = duplicateWidgetDefinition(value, definitionId);
		if (!result) return;
		emit(result.doc);
		toast.success(ct('Widget duplicated'));
	}

	function commitText(id: string, text: string) {
		const layer = stageDoc.layers.find((l) => l.id === id);
		editingTextId = null;
		if (!layer || (layer.text ?? '') === text) return;
		patchLayer({ ...layer, text });
	}

	function onMenu(id: string, _parentId: string, checked?: boolean) {
		if (id === 'export-png') void handleExport('png');
		else if (id === 'export-jpeg') void handleExport('jpeg');
		else if (id === 'undo') undo();
		else if (id === 'redo') redo();
		else if (id === 'delete') deleteSelected();
		else if (id === 'cut') cutSelected();
		else if (id === 'copy') copySelected();
		else if (id === 'paste') pasteClipboard();
		else if (id === 'duplicate') duplicateSelected();
		else if (id === 'copy-style') copyStyle();
		else if (id === 'paste-style') pasteStyle();
		else if (id === 'select-all')
			selectedIds = stageDoc.layers.filter((l) => (l.parentId ?? null) === null).map((l) => l.id);
		else if (id === 'bring-front') bringFront();
		else if (id === 'forward') stepOrder(1);
		else if (id === 'backward') stepOrder(-1);
		else if (id === 'send-back') sendBack();
		else if (id === 'distribute-h') distributeSelected('x');
		else if (id === 'distribute-v') distributeSelected('y');
		else if (id === 'grid' && checked !== undefined) showGrid = checked;
		else if (id === 'snap' && checked !== undefined) snap = checked;
		else if (id === 'guides' && checked !== undefined) showGuides = checked;
		else if (id === 'panels' && checked !== undefined) {
			showSidebar = checked;
			showInspector = checked;
		} else if (id === 'desktop') stageFrame = stageFrame === 'desktop' ? 'edit' : 'desktop';
		else if (id === 'tablet') stageFrame = stageFrame === 'tablet' ? 'edit' : 'tablet';
		else if (id === 'mobile') stageFrame = stageFrame === 'mobile' ? 'edit' : 'mobile';
	}

	function enterLayer(id: string) {
		const layer = stageDoc.layers.find((l) => l.id === id);
		if (!layer) return;
		if (layer.kind === 'text' || layer.kind === 'sticky') {
			selectedIds = [id];
			editingTextId = id;
			return;
		}
		editingTextId = null;
		if (layer.kind === 'widget' && layer.definitionId && !editingWidgetId) {
			enterWidgetEdit(layer.definitionId);
			return;
		}
		// Double-click a scene child that lives under a widget instance → enter that blueprint
		if (!editingWidgetId && layer.parentId) {
			const parent = stageDoc.layers.find((l) => l.id === layer.parentId);
			if (parent?.kind === 'widget' && parent.definitionId) {
				enterWidgetEdit(parent.definitionId);
				return;
			}
		}
		selectedIds = [id];
	}
</script>

<svelte:window onkeydowncapture={handleKeydown} />

<div class={['min-h-0 relative flex h-full flex-col', className]}>
	{#if mode !== 'frame' && showMenu}
		<Menubar items={menuItems} onselect={onMenu} />
	{/if}
	<header
		class="gap-3 border-border bg-neutral-100 px-3 py-2 dark:bg-neutral-900 relative flex shrink-0 items-center border-b"
	>
		<div class="min-w-0 gap-2 flex items-center">
			{#if editingWidget}
				<button
					type="button"
					class="gap-1 rounded-md px-1.5 py-1 text-xs font-medium text-secondary hover:bg-surface-overlay inline-flex items-center"
					onclick={() => {
						exitWidgetEdit();
						selectedIds = [];
					}}
				>
					<ChevronLeft class="h-3.5 w-3.5" />
					{ct('Scene')}
				</button>
				<span class="text-muted">/</span>
				<span class="text-sm font-semibold text-primary truncate">{editingWidget.name}</span>
			{:else}
				<span class="text-sm font-semibold text-primary sm:inline hidden">{ct('Canvas')}</span>
				<Select
					size="sm"
					class="min-w-52"
					listboxMinWidth={320}
					options={presetOptions}
					value={presetValue}
					onchange={(id) => {
						if (id !== 'custom') applyPreset(id);
					}}
				/>
				<Tooltip
					content={resizeContent
						? ct('Resize content to the new size')
						: ct('Keep content in place')}
				>
					<IconButton
						label={ct('Resize content')}
						size="sm"
						aria-pressed={resizeContent}
						onclick={() => (resizeContent = !resizeContent)}
						class={resizeContent ? toolOn : undefined}
					>
						<Scaling class="h-3.5 w-3.5" />
					</IconButton>
				</Tooltip>
			{/if}
		</div>

		<div class="h-5 bg-border sm:block hidden w-px"></div>

		<div class="rounded-lg border-border bg-surface p-0.5 flex items-center border">
			<IconButton label={ct('Zoom out')} size="sm" onclick={() => setZoom(zoom - 0.1)}>
				<ZoomOut class="h-3.5 w-3.5" />
			</IconButton>
			<button
				type="button"
				class="min-w-11 rounded-md px-1 py-1 font-mono text-secondary hover:bg-surface-overlay text-[11px] tabular-nums"
				onclick={() => setZoom(1)}
				title={ct('Fit to view')}
			>
				{zoomLabel}
			</button>
			<IconButton label={ct('Zoom in')} size="sm" onclick={() => setZoom(zoom + 0.1)}>
				<ZoomIn class="h-3.5 w-3.5" />
			</IconButton>
		</div>

		<div class="rounded-lg border-border bg-surface p-0.5 flex items-center border">
			<IconButton label={ct('Undo')} size="sm" disabled={!canUndo} onclick={undo}>
				<Undo2 class="h-3.5 w-3.5" />
			</IconButton>
			<IconButton label={ct('Redo')} size="sm" disabled={!canRedo} onclick={redo}>
				<Redo2 class="h-3.5 w-3.5" />
			</IconButton>
		</div>

		<div class="rounded-lg border-border bg-surface p-0.5 flex items-center border">
			<Tooltip content={ct('Toggle grid')}>
				<IconButton
					label={ct('Toggle grid')}
					size="sm"
					aria-pressed={showGrid}
					onclick={(e) => {
						showGrid = !showGrid;
						(e.currentTarget as HTMLButtonElement).blur();
					}}
					class={showGrid ? toolOn : undefined}
				>
					<Grid3x3 class="h-3.5 w-3.5" />
				</IconButton>
			</Tooltip>
			{#if showGrid}
				<Select
					size="sm"
					class="w-20"
					listboxMinWidth={96}
					options={gridSizeOptions}
					value={String(cellSize)}
					onchange={(v) => (cellSize = Number(v))}
				/>
			{/if}
			<Tooltip content={ct('Snap to grid & guides')}>
				<IconButton
					label={ct('Toggle snap')}
					size="sm"
					aria-pressed={snap}
					onclick={(e) => {
						snap = !snap;
						(e.currentTarget as HTMLButtonElement).blur();
					}}
					class={snap ? toolOn : undefined}
				>
					<Magnet class="h-3.5 w-3.5" />
				</IconButton>
			</Tooltip>
		</div>

		<div class="h-5 bg-border sm:block hidden w-px"></div>

		<div class="gap-0.5 flex items-center">
			<Tooltip content={drawMode ? ct('Exit pen tool (Esc)') : ct('Pen — draw path / shape')}>
				<IconButton
					label={ct('Pen tool')}
					size="sm"
					onclick={() => (drawMode = !drawMode)}
					class={drawMode ? toolOn : undefined}
				>
					<Pencil class="h-3.5 w-3.5" />
				</IconButton>
			</Tooltip>
		</div>

		<div class="h-5 bg-border sm:block hidden w-px"></div>

		<div class="gap-0.5 flex items-center">
			<Tooltip content={showGuides ? ct('Hide guides') : ct('Show guides')}>
				<IconButton
					label={ct('Toggle guides')}
					size="sm"
					onclick={() => (showGuides = !showGuides)}
					class={showGuides ? toolOn : undefined}
				>
					<Eye class="h-3.5 w-3.5" />
				</IconButton>
			</Tooltip>
			<Tooltip content={ct('Add vertical guide')}>
				<IconButton label={ct('Add vertical guide')} size="sm" onclick={() => addGuide('vertical')}>
					<SeparatorVertical class="h-3.5 w-3.5" />
				</IconButton>
			</Tooltip>
			<Tooltip content={ct('Add horizontal guide')}>
				<IconButton
					label={ct('Add horizontal guide')}
					size="sm"
					onclick={() => addGuide('horizontal')}
				>
					<SeparatorHorizontal class="h-3.5 w-3.5" />
				</IconButton>
			</Tooltip>
			<Tooltip content={value.guidesLocked ? ct('Unlock guides') : ct('Lock guides')}>
				<IconButton
					label={value.guidesLocked ? ct('Unlock guides') : ct('Lock guides')}
					size="sm"
					onclick={toggleGuidesLocked}
					class={value.guidesLocked ? toolOn : undefined}
				>
					{#if value.guidesLocked}
						<Lock class="h-3.5 w-3.5" />
					{:else}
						<Unlock class="h-3.5 w-3.5" />
					{/if}
				</IconButton>
			</Tooltip>
		</div>

		{#if selectedIds.length}
			<div class="h-5 bg-border md:block hidden w-px"></div>
			<div class="gap-1 md:flex hidden items-center">
				<DropdownMenu
					size="sm"
					align="start"
					label={ct('Align')}
					items={alignItems}
					onselect={(id) => alignSelected(id as CanvasAlign | 'distribute-h' | 'distribute-v')}
				>
					{#snippet trigger()}
						<span class="gap-1.5 text-xs font-medium text-secondary inline-flex items-center">
							<AlignHorizontalJustifyCenter class="h-3.5 w-3.5" />
							{ct('Align')}
						</span>
					{/snippet}
				</DropdownMenu>
				<DropdownMenu
					size="sm"
					align="start"
					label={ct('Group')}
					items={wrapItems}
					onselect={handleWrapMenu}
				>
					{#snippet trigger()}
						<span class="gap-1.5 text-xs font-medium text-secondary inline-flex items-center">
							<Group class="h-3.5 w-3.5" />
							{ct('Group')}
						</span>
					{/snippet}
				</DropdownMenu>
			</div>
		{/if}

		<div
			class={[
				'inset-y-0 pointer-events-none absolute left-1/2 -translate-x-1/2 items-center',
				showFrames ? 'hidden min-[1700px]:flex' : 'hidden'
			]}
		>
			<div
				class="border-border bg-neutral-50 p-0.5 dark:bg-neutral-800 rounded-lg pointer-events-auto flex items-center border"
			>
				<button
					type="button"
					class={[
						'rounded-md px-2.5 py-1 text-xs font-medium',
						stageFrame === 'edit'
							? toolOn
							: 'text-neutral-600 hover:bg-neutral-200/70 dark:text-neutral-300 dark:hover:bg-neutral-700 dark:hover:text-neutral-50'
					]}
					aria-pressed={stageFrame === 'edit'}
					onclick={() => (stageFrame = 'edit')}
				>
					Lienzo
				</button>
				<button
					type="button"
					class={[
						'gap-1 rounded-md px-2.5 py-1 text-xs font-medium inline-flex items-center',
						stageFrame === 'desktop'
							? toolOn
							: 'text-neutral-600 hover:bg-neutral-200/70 dark:text-neutral-300 dark:hover:bg-neutral-700 dark:hover:text-neutral-50'
					]}
					aria-pressed={stageFrame === 'desktop'}
					onclick={() => (stageFrame = 'desktop')}
				>
					<Monitor class="h-3.5 w-3.5" />
					Escritorio
				</button>
				<button
					type="button"
					class={[
						'gap-1 rounded-md px-2.5 py-1 text-xs font-medium inline-flex items-center',
						stageFrame === 'tablet'
							? toolOn
							: 'text-neutral-600 hover:bg-neutral-200/70 dark:text-neutral-300 dark:hover:bg-neutral-700 dark:hover:text-neutral-50'
					]}
					aria-pressed={stageFrame === 'tablet'}
					onclick={() => (stageFrame = 'tablet')}
				>
					<Tablet class="h-3.5 w-3.5" />
					Tablet
				</button>
				<button
					type="button"
					class={[
						'gap-1 rounded-md px-2.5 py-1 text-xs font-medium inline-flex items-center',
						stageFrame === 'mobile'
							? toolOn
							: 'text-neutral-600 hover:bg-neutral-200/70 dark:text-neutral-300 dark:hover:bg-neutral-700 dark:hover:text-neutral-50'
					]}
					aria-pressed={stageFrame === 'mobile'}
					onclick={() => (stageFrame = 'mobile')}
				>
					<Smartphone class="h-3.5 w-3.5" />
					Móvil
				</button>
			</div>
		</div>

		<div class="gap-1 ml-auto flex items-center">
			<IconButton
				label={ct('Toggle sidebar')}
				size="sm"
				onclick={() => (showSidebar = !showSidebar)}
				class={!showSidebar ? 'text-muted' : undefined}
			>
				<PanelLeft class="h-3.5 w-3.5" />
			</IconButton>
			<IconButton
				label={ct('Toggle inspector')}
				size="sm"
				onclick={() => (showInspector = !showInspector)}
				class={!showInspector ? 'text-muted' : undefined}
			>
				<PanelRight class="h-3.5 w-3.5" />
			</IconButton>

			<DropdownMenu
				size="sm"
				align="end"
				label={ct('Export')}
				items={exportItems}
				disabled={exporting}
				onselect={(id) => handleExport(id as CanvasExportFormat)}
			>
				{#snippet trigger()}
					<span class="gap-1.5 px-1 text-xs font-medium inline-flex items-center">
						<Download class="h-3.5 w-3.5" />
						{exporting ? ct('Exporting…') : ct('Export')}
					</span>
				{/snippet}
			</DropdownMenu>
		</div>
	</header>

	<div class="min-h-0 relative flex-1">
		<EditorShell
			sidebarTitle={ct('Assets')}
			inspectorTitle={ct('Inspector')}
			workspaceTitle={ct('Artboard')}
			showBottom={false}
			{showSidebar}
			{showInspector}
			wrapSidebar={false}
			wrapInspector={true}
			wrapWorkspace={false}
			collapsiblePanels={false}
			sidebarSize={300}
			inspectorSize={300}
			sizeUnit="px"
			sidebarMin={220}
			sidebarMax={480}
			inspectorMin={240}
			inspectorMax={420}
			fullHeight
			class="rounded-none"
		>
			{#snippet sidebar()}
				<SplitPane
					orientation="vertical"
					bind:size={assetsSize}
					unit="percent"
					minSize={28}
					maxSize={78}
					revealOnHover
					class="h-full"
				>
					{#snippet start()}
						<div class="min-h-0 bg-surface-elevated flex h-full flex-col">
							<div class="gap-1 border-border p-2 flex shrink-0 border-b">
								<button
									type="button"
									class={[
										'rounded-md px-2 py-1.5 text-xs font-medium flex-1 transition-colors',
										sidebarTab === 'elements'
											? 'bg-brand-500 text-white'
											: 'text-secondary hover:bg-surface-overlay'
									]}
									onclick={() => (sidebarTab = 'elements')}
								>
									{ct('Elements')}
								</button>
								<button
									type="button"
									class={[
										'rounded-md px-2 py-1.5 text-xs font-medium flex-1 transition-colors',
										sidebarTab === 'widgets'
											? 'bg-brand-500 text-white'
											: 'text-secondary hover:bg-surface-overlay'
									]}
									onclick={() => (sidebarTab = 'widgets')}
								>
									{ct('Widgets')}
								</button>
								<button
									type="button"
									class={[
										'rounded-md px-2 py-1.5 text-xs font-medium flex-1 transition-colors',
										sidebarTab === 'uploads'
											? 'bg-brand-500 text-white'
											: 'text-secondary hover:bg-surface-overlay'
									]}
									onclick={() => (sidebarTab = 'uploads')}
								>
									{ct('Uploads')}
								</button>
							</div>
							<div class="min-h-0 flex-1 overflow-auto">
								{#if sidebarTab === 'elements'}
									<CanvasElementsPanel extra={panelExtra} onadd={addElement} />
								{:else if sidebarTab === 'widgets'}
									<div class="gap-2 p-3 flex flex-col">
										<p class="text-muted text-[11px]">
											{ct('Click to place · pencil to edit · dblclick name to rename')}
										</p>
										<label class="gap-2 text-secondary flex items-center text-[11px]">
											<input
												type="checkbox"
												class="rounded border-border"
												bind:checked={syncInstanceSizes}
											/>
											{ct('Match instance size when blueprint size changes')}
										</label>
										{#each value.widgets ?? [] as w (w.id)}
											<div
												class={[
													'gap-0.5 rounded-lg bg-surface px-1 py-1 text-xs flex items-center border',
													editingWidgetId === w.id
														? 'border-brand-500 ring-brand-500/30 ring-1'
														: 'border-border'
												]}
											>
												<button
													type="button"
													class="min-w-0 gap-2 rounded-md px-1.5 py-1.5 hover:bg-surface-overlay flex flex-1 items-center text-left"
													title={ct('Place instance on canvas')}
													onclick={() => {
														if (editingWidgetId) {
															enterWidgetEdit(w.id);
															return;
														}
														const next = placeWidgetInstance(value, w.id);
														if (next) {
															emit(next);
															const inst = next.layers[next.layers.length - 1];
															selectedIds = [inst.id];
														}
													}}
												>
													<Component class="h-4 w-4 text-brand-600 shrink-0" />
													<span class="min-w-0 font-medium flex-1 truncate" title={w.name}>
														{w.name}
													</span>
													<span class="text-muted shrink-0 text-[10px]">{w.width}×{w.height}</span>
												</button>
												<IconButton
													label={ct('Rename widget')}
													size="xs"
													onclick={(e) => {
														e.stopPropagation();
														renameWidget(w.id);
													}}
												>
													<TextCursorInput class="h-3.5 w-3.5" />
												</IconButton>
												<IconButton
													label={ct('Edit widget')}
													size="xs"
													onclick={(e) => {
														e.stopPropagation();
														enterWidgetEdit(w.id);
													}}
												>
													<Pencil class="h-3.5 w-3.5" />
												</IconButton>
												<IconButton
													label={ct('Duplicate widget')}
													size="xs"
													onclick={(e) => {
														e.stopPropagation();
														duplicateWidget(w.id);
													}}
												>
													<CopyPlus class="h-3.5 w-3.5" />
												</IconButton>
												<IconButton
													label={ct('Delete widget')}
													size="xs"
													onclick={(e) => {
														e.stopPropagation();
														deleteWidget(w.id);
													}}
												>
													<Trash2 class="h-3.5 w-3.5" />
												</IconButton>
											</div>
										{:else}
											<p class="py-6 text-xs text-muted text-center">
												Select layers and Create Widget, or Group → Create Widget
											</p>
										{/each}
									</div>
								{:else}
									<MediaAssetBrowser
										bind:assets
										selectedId={null}
										accept="image/*,video/*"
										helperText={ct('Images or video')}
										allowText={false}
										{onassetschange}
										onselect={(id) => {
											const asset = assets.find((a) => a.id === id);
											if (asset) addFromAsset(asset);
										}}
									/>
								{/if}
							</div>
						</div>
					{/snippet}
					{#snippet end()}
						<Panel title={ct('Layers')} collapsible={false} class="h-full border-0 shadow-none">
							<MediaLayerList
								layers={stageDoc.layers.map((l) => {
									if (l.kind !== 'widget' || !l.definitionId) return l;
									const def = (value.widgets ?? []).find((w) => w.id === l.definitionId);
									const namedSlotCount = def
										? def.layers.filter((x) => x.kind === 'namedSlot').length
										: 0;
									return { ...l, namedSlotCount };
								})}
								{selectedIds}
								onselect={selectFromList}
								ontogglevisible={(id) =>
									emitStageLayers(
										stageDoc.layers.map((l) => (l.id === id ? { ...l, visible: !l.visible } : l))
									)}
								ontogglelocked={(id) =>
									emitStageLayers(
										stageDoc.layers.map((l) => (l.id === id ? { ...l, locked: !l.locked } : l))
									)}
								onreorder={(ids, parentId) =>
									emitStageLayers(reorderSiblings(stageDoc.layers, parentId, ids))}
								onreparent={(layerId, newParentId) =>
									emitStageLayers(
										reparentLayer(stageDoc.layers, layerId, newParentId, {
											width: stageDoc.width,
											height: stageDoc.height
										})
									)}
								ondropelement={({ def, parentId }) => addElement(def, { parentId })}
								oneditwidget={(layerId) => {
									const layer = stageDoc.layers.find((l) => l.id === layerId);
									if (layer?.kind === 'widget' && layer.definitionId) {
										enterWidgetEdit(layer.definitionId);
									}
								}}
							/>
						</Panel>
					{/snippet}
				</SplitPane>
			{/snippet}

			{#snippet workspace()}
				<div class="min-h-0 flex h-full flex-col">
					<div class="min-h-0 relative flex-1">
						<MediaStage
							document={stageDoc}
							{selectedIds}
							{zoom}
							{showGrid}
							{showGuides}
							{snap}
							{cellSize}
							{drawMode}
							preview={stageFrame}
							expandWidgets={!editingWidget}
							onselect={(ids) => {
								if (editingTextId && !ids.includes(editingTextId)) {
									(document.activeElement as HTMLElement | null)?.blur?.();
									editingTextId = null;
								}
								selectedIds = ids;
							}}
							onzoom={setZoom}
							onlayerchange={patchLayer}
							ondocumentchange={(doc) => {
								if (editingWidget) {
									emitStageLayers(doc.layers, {
										width: doc.width,
										height: doc.height,
										background: doc.background
									});
								} else {
									emit(doc);
									if ((doc.guides?.length ?? 0) > 0) showGuides = true;
								}
							}}
							oncontextlayer={({ id, x, y }) => {
								ctxLayerId = id;
								ctxAnchor = { x, y };
								ctxOpen = true;
							}}
							ondropelement={({ def, x, y }) => addElement(def, { x, y })}
							ondrawcomplete={({ points, closed }) => {
								const layer = createPathFromDocPoints(points, {
									closed,
									zIndex: stageDoc.layers.length
								});
								addLayer(layer);
								drawMode = false;
							}}
							ondrawcancel={() => (drawMode = false)}
							onenterlayer={enterLayer}
							{editingTextId}
							ontextcommit={commitText}
						/>
						{#if selectedLayer && mode !== 'frame'}
							<div class="inset-x-0 top-3 pointer-events-none absolute z-30 flex justify-center">
								<CanvasQuickDock
									layer={selectedLayer}
									onpatch={patchLayer}
									onduplicate={duplicateSelected}
									ondelete={deleteSelected}
								/>
							</div>
						{/if}
						<div class="inset-x-0 bottom-3 pointer-events-none absolute z-20 flex justify-center">
							{#if mode !== 'frame' && !editingWidget}
								<div class="pointer-events-auto">
									<CanvasPageStrip
										pages={designPages}
										activeId={resolvedPageId}
										onselect={showPage}
										onduplicate={duplicatePage}
										ondelete={deletePage}
										onmove={movePage}
										onadd={addPage}
									/>
								</div>
							{/if}
						</div>
					</div>
				</div>
			{/snippet}

			{#snippet inspector()}
				<CanvasInspector
					{brandColors}
					{fonts}
					document={editingWidget ? stageDoc : value}
					layer={selectedLayer}
					selectionCount={selectedIds.length}
					widgetDefinition={editingWidget}
					ondocumentchange={(doc) => {
						if (editingWidget) {
							emitStageLayers(doc.layers, {
								width: doc.width,
								height: doc.height,
								background: doc.background
							});
						} else {
							emit(doc);
						}
					}}
					onchange={patchLayer}
					onalign={alignSelected}
					onexpose={({ layerId, field, exposed, label }) => {
						if (!editingWidgetId) return;
						emit(
							updateWidgetDefinition(value, editingWidgetId, (d) =>
								setExposedProp(d, layerId, field, exposed, label)
							)
						);
					}}
					onoverride={({ propId, value: v }) => {
						if (!selectedLayer || selectedLayer.kind !== 'widget') return;
						emit(setInstanceOverride(value, selectedLayer.id, propId, v));
					}}
					oneditwidget={(definitionId) => {
						enterWidgetEdit(definitionId);
					}}
					onbreakwidget={() => {
						if (!selectedLayer || selectedLayer.kind !== 'widget') return;
						emit(breakWidgetInstance(value, selectedLayer.id));
						selectedIds = [];
					}}
				/>
			{/snippet}
		</EditorShell>

		{#if selectedIds.length > 1}
			<div class="inset-x-0 bottom-16 px-4 pointer-events-none absolute z-30 flex justify-center">
				<div class="pointer-events-auto">
					<BulkActionBar
						count={selectedIds.length}
						label={`${selectedIds.length} ${ct('layers selected')}`}
						itemLabel={ct('layer')}
						itemLabelPlural={ct('layers')}
						placement="dock"
						compact
						showSelectAll={false}
						maxPrimary={5}
						hint={ct('⌘G group · Shift+click add · Esc clears')}
						actions={[
							{ id: 'group', label: ct('Group'), icon: Group, variant: 'ghost' },
							{ id: 'duplicate', label: ct('Duplicate'), icon: Copy, variant: 'ghost' },
							{ id: 'front', label: ct('Bring to front'), icon: BringToFront, variant: 'ghost' },
							{ id: 'back', label: ct('Send to back'), icon: ArrowDownToLine, variant: 'ghost' },
							{ id: 'detach', label: ct('Remove from parent'), icon: Ungroup, variant: 'ghost' },
							{ id: 'lock', label: ct('Lock'), icon: Lock, variant: 'ghost', overflow: true },
							{ id: 'hide', label: ct('Hide'), icon: EyeOff, variant: 'ghost', overflow: true },
							{
								id: 'delete',
								label: ct('Delete'),
								icon: Trash2,
								variant: 'destructive',
								confirm: true,
								overflow: true
							}
						]}
						onaction={handleBulk}
						onclear={() => (selectedIds = [])}
					>
						{#snippet extra()}
							<Dock size="mini">
								{#each selectionAlignDock as action (action.id)}
									{@const Icon = action.icon}
									<Tooltip content={action.label} side="top">
										<DockItem
											size="mini"
											ariaLabel={action.label}
											onclick={() => alignSelected(action.id as CanvasAlign)}
										>
											<Icon class="h-3.5 w-3.5" />
										</DockItem>
									</Tooltip>
								{/each}
							</Dock>
							<DropdownMenu
								size="sm"
								align="start"
								side="top"
								label={ct('Add parent')}
								items={wrapItems}
								onselect={handleWrapMenu}
							>
								{#snippet trigger()}
									<Tooltip content={ct('Wrap in parent')} side="top">
										<span
											class="h-7 w-7 rounded-md text-secondary hover:bg-surface-overlay hover:text-primary inline-flex items-center justify-center"
											aria-label={ct('Wrap in parent')}
										>
											<Group class="h-3.5 w-3.5" />
										</span>
									</Tooltip>
								{/snippet}
							</DropdownMenu>
						{/snippet}
					</BulkActionBar>
				</div>
			</div>
		{/if}
	</div>
</div>

<ContextMenu
	items={ctxItems}
	bind:open={ctxOpen}
	bind:anchor={ctxAnchor}
	searchable
	searchPlaceholder={ct('Filter actions…')}
	onselect={handleCtx}
/>
