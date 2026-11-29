<script lang="ts">
	import { ct } from '$lib/utils/canvasI18n.js';
	import { onMount, setContext } from 'svelte';
	import MediaLayerItem from '$lib/components/molecules/MediaLayerItem/MediaLayerItem.svelte';
	import MarqueeRect from '$lib/components/atoms/MarqueeRect/MarqueeRect.svelte';
	import WidgetFrame from '$lib/components/molecules/WidgetFrame/WidgetFrame.svelte';
	import {
		WIDGET_CANVAS_CONTEXT,
		snapToGrid,
		snapWidgetRect,
		clampWidgetRect,
		type WidgetCanvasContext,
		type WidgetRect
	} from '$lib/components/molecules/WidgetCanvas/widgetCanvasContext.js';
	import {
		attachMarqueeSelect,
		mergeMarqueeItemsById,
		resolveMarqueeSelection,
		type MarqueeRect as MarqueeBox
	} from '$lib/utils/marqueeSelect.js';
	import {
		createCanvasGuide,
		INSTAGRAM_GRID,
		pathPointsToDoc,
		rebakePathLayer,
		snapLayerRect,
		snapRectToGuides,
		type CanvasDocument,
		type CanvasGuide,
		type CanvasGuideOrientation,
		type CanvasLayer
	} from '$lib/utils/canvasDocument.js';
	import {
		applyScrollBoxOffsets,
		computeAbsoluteRects,
		enclosingGroupId,
		fitGroupsToChildren,
		isEffectivelyLocked,
		isEffectivelyVisible,
		isLayoutPositionLocked,
		isLayoutSizeLocked,
		isMarqueePassThroughKind,
		layerFromAbsoluteRect,
		paintTransformForLayer,
		scaleSubtreeAbsolute,
		scaleSelectionAbsolute,
		shouldAutoSizeChildren,
		unionAbsRect,
		isContainerKind,
		scrollBoxOverflow,
		scrollBarMetrics,
		selectionAncestorIds,
		clipPathForLayer,
		clampDeltaToKeepUnion,
		getAncestors,
		selectedAncestorId,
		topLevelSelectedIds,
		translateSelectionAbsolute
	} from '$lib/utils/canvasHierarchy.js';
	import { flattenLayersWithWidgets } from '$lib/utils/canvasWidget.js';
	import { backgroundAlpha } from '$lib/utils/canvasExport.js';
	import {
		CANVAS_ELEMENT_MIME,
		type CanvasElementDef
	} from '$lib/components/molecules/CanvasElementsPanel/CanvasElementsPanel.svelte';

	interface MediaStageProps {
		document: CanvasDocument;
		selectedIds?: string[];
		/** Multiplier on fit-to-view scale (1 = fit). */
		zoom?: number;
		showGrid?: boolean;
		showGuides?: boolean;
		snap?: boolean;
		cellSize?: number;
		/** Pen tool: click to place points, dblclick / Enter to finish, click first point to close. */
		drawMode?: boolean;
		/** Expand widget instances into resolved children for preview. */
		expandWidgets?: boolean;
		class?: string;
		onselect?: (ids: string[]) => void;
		onzoom?: (zoom: number) => void;
		onlayerchange?: (layer: CanvasLayer) => void;
		ondocumentchange?: (doc: CanvasDocument) => void;
		oncontextlayer?: (payload: { id: string; x: number; y: number }) => void;
		/** Drop an element from the Elements panel onto the artboard. */
		ondropelement?: (payload: { def: CanvasElementDef; x: number; y: number }) => void;
		ondrawcomplete?: (payload: { points: { x: number; y: number }[]; closed: boolean }) => void;
		ondrawcancel?: () => void;
		/** Double-click a widget instance or container. */
		onenterlayer?: (id: string) => void;
		/** Text or note layer currently being typed into. */
		editingTextId?: string | null;
		ontextcommit?: (id: string, text: string) => void;
		/**
		 * Device preview. Rulers stay on the workspace edges.
		 * Only the artboard changes size.
		 */
		preview?: 'edit' | 'desktop' | 'tablet' | 'mobile';
	}

	let {
		document: doc,
		selectedIds = [],
		zoom = 1,
		showGrid = false,
		showGuides = true,
		snap = true,
		cellSize = 8,
		drawMode = false,
		expandWidgets = true,
		class: className = '',
		onselect,
		onzoom,
		onlayerchange,
		ondocumentchange,
		oncontextlayer,
		ondropelement,
		ondrawcomplete,
		ondrawcancel,
		onenterlayer,
		editingTextId = null,
		ontextcommit,
		preview = 'edit'
	}: MediaStageProps = $props();

	let viewportEl = $state<HTMLDivElement | null>(null);
	let artboardEl = $state<HTMLDivElement | null>(null);
	let stageEl = $state<HTMLDivElement | null>(null);
	let vw = $state(0);
	let vh = $state(0);
	/** Artboard top-left relative to the visible scroll viewport (updates on scroll/zoom). */
	let boardScreenX = $state(0);
	let boardScreenY = $state(0);
	let marquee = $state<MarqueeBox | null>(null);
	let skipClearClick = false;
	let draggingGuideId = $state<string | null>(null);
	/** Full-stage guide line while dragging (screen coords relative to stage). */
	let guidePreview = $state<{
		orientation: CanvasGuideOrientation;
		x: number;
		y: number;
	} | null>(null);
	let draftPoints = $state<{ x: number; y: number }[]>([]);
	let draftCursor = $state<{ x: number; y: number } | null>(null);
	let activePathPoint = $state<number | null>(null);
	/** Local layer edits while dragging — commit to document on pointer up. */
	let draftLayers = $state<CanvasLayer[] | null>(null);
	let interactCount = $state(0);

	const RULER_TOP = 20;
	/** Wide enough for upright major labels (e.g. 1000) beside ticks. */
	const RULER_LEFT = 36;
	const PAD = 48;
	const workingLayers = $derived(draftLayers ?? doc.layers);
	const displayLayers = $derived(
		expandWidgets ? flattenLayersWithWidgets(workingLayers, doc.widgets ?? []) : workingLayers
	);
	const absMap = $derived(
		computeAbsoluteRects(displayLayers, { width: doc.width, height: doc.height })
	);
	/** Ephemeral scroll offsets for scrollBox preview (not persisted). */
	let scrollOffsets = $state<Map<string, { x: number; y: number }>>(new Map());
	const paintAbsMap = $derived(applyScrollBoxOffsets(displayLayers, absMap, scrollOffsets));
	const sorted = $derived.by(() => {
		const out: typeof displayLayers = [];
		const walk = (parentId: string | null) => {
			const kids = displayLayers
				.filter((l) => (l.parentId ?? null) === parentId)
				.sort((a, b) => a.zIndex - b.zIndex);
			for (const k of kids) {
				out.push(k);
				walk(k.id);
			}
		};
		walk(null);
		return out;
	});
	const layerById = $derived(new Map(displayLayers.map((l) => [l.id, l])));
	const effectivelyVisible = $derived.by(() => {
		const set = new Set<string>();
		for (const l of displayLayers) {
			if (isEffectivelyVisible(displayLayers, l.id, layerById)) set.add(l.id);
		}
		return set;
	});
	const selectedSet = $derived(new Set(selectedIds));
	const sceneLayerIds = $derived(new Set(workingLayers.map((l) => l.id)));
	const ancestorOutlineIds = $derived(selectionAncestorIds(workingLayers, selectedIds));
	const workingById = $derived(new Map(workingLayers.map((l) => [l.id, l])));

	function resolveSelectableId(id: string): string {
		if (sceneLayerIds.has(id)) return id;
		const host = id.split('::')[0];
		return sceneLayerIds.has(host) ? host : id;
	}
	const guides = $derived(doc.guides ?? []);
	const guidesLocked = $derived(!!doc.guidesLocked);
	const artboardTransparent = $derived(backgroundAlpha(doc.background) < 0.999);
	const selectedPath = $derived(
		selectedIds.length === 1
			? (workingLayers.find((l) => l.id === selectedIds[0] && l.kind === 'path') ?? null)
			: null
	);

	const selectionBounds = $derived.by(() => {
		if (selectedIds.length < 2) return null;
		return unionAbsRect(paintAbsMap, selectedIds);
	});
	let selectionLive = $state<{ x: number; y: number; w: number; h: number } | null>(null);
	let selectionBaseLayers = $state<CanvasLayer[] | null>(null);
	let selectionBaseBox = $state<{ x: number; y: number; w: number; h: number } | null>(null);
	/** Snapshot for rigid multi-select drag (from pointer-down, not last frame). */
	let moveBaseLayers = $state<CanvasLayer[] | null>(null);
	let moveBaseAbs = $state<Map<string, { x: number; y: number; w: number; h: number }> | null>(
		null
	);
	const selectionFrame = $derived(selectionLive ?? selectionBounds);

	const previewMaxW = $derived(
		preview === 'mobile' ? 390 : preview === 'tablet' ? 834 : preview === 'desktop' ? 1280 : 0
	);

	const fitScale = $derived.by(() => {
		if (vw <= 0 || vh <= 0) return 1;
		const availW = previewMaxW > 0 ? Math.min(vw - PAD * 2, previewMaxW) : vw - PAD * 2;
		const sx = availW / doc.width;
		const sy = (vh - PAD * 2) / doc.height;
		return Math.max(0.05, Math.min(sx, sy, 1));
	});

	const scale = $derived(Math.min(4, Math.max(0.1, fitScale * zoom)));
	const boardW = $derived(doc.width * scale);
	const boardH = $derived(doc.height * scale);

	const guideSnapList = $derived(
		guides.map((g) => ({ orientation: g.orientation, position: g.position }))
	);

	/** 3×3 Instagram tiles: the cut lines need to read above the alignment grid. */
	const instagramCuts = $derived(
		doc.width === INSTAGRAM_GRID.width && doc.height === INSTAGRAM_GRID.height
	);
	const instagramCells = $derived.by(() => {
		if (!instagramCuts) return [];
		const cells: { n: number; x: number; y: number }[] = [];
		const total = INSTAGRAM_GRID.rows * INSTAGRAM_GRID.cols;
		for (let row = 0; row < INSTAGRAM_GRID.rows; row++) {
			for (let col = 0; col < INSTAGRAM_GRID.cols; col++) {
				cells.push({
					n: total - (row * INSTAGRAM_GRID.cols + col),
					x: col * INSTAGRAM_GRID.cellWidth,
					y: row * INSTAGRAM_GRID.cellHeight
				});
			}
		}
		return cells;
	});

	type RulerTick = { pos: number; level: 'major' | 'mid' | 'minor' };

	/** Nice major step so labels sit ~56–80px apart on screen. */
	function majorStepForScale(s: number) {
		const targetDoc = 64 / Math.max(0.05, s);
		const nice = [1, 2, 5, 10, 20, 25, 50, 100, 200, 250, 500, 1000, 2000, 5000];
		let best = nice[nice.length - 1];
		for (const n of nice) {
			if (n >= targetDoc) {
				best = n;
				break;
			}
			best = n;
		}
		return best;
	}

	function buildTicks(length: number, s: number): RulerTick[] {
		const major = majorStepForScale(s);
		const mid = major / 2;
		const minor = major / 10;
		const ticks: RulerTick[] = [];
		const eps = minor / 4;
		for (let p = 0; p <= length + eps; p += minor) {
			const pos = Math.round(p * 1000) / 1000;
			if (pos > length) break;
			const nearMajor = Math.abs(pos % major) < eps || Math.abs((pos % major) - major) < eps;
			const nearMid = Math.abs(pos % mid) < eps || Math.abs((pos % mid) - mid) < eps;
			ticks.push({
				pos,
				level: nearMajor ? 'major' : nearMid ? 'mid' : 'minor'
			});
		}
		return ticks;
	}

	const rulerTicksX = $derived(buildTicks(doc.width, scale));
	const rulerTicksY = $derived(buildTicks(doc.height, scale));

	/** Tick position inside the top / left ruler strips (aligned with the scroll viewport). */
	function tickX(docPos: number) {
		return boardScreenX + docPos * scale;
	}
	function tickY(docPos: number) {
		return boardScreenY + docPos * scale;
	}

	const api: WidgetCanvasContext = {
		get showGrid() {
			return showGrid;
		},
		get snap() {
			return snap;
		},
		get cellSize() {
			return cellSize;
		},
		get autoCells() {
			return 8;
		},
		get cellSizeMode() {
			return 'fixed' as const;
		},
		get scale() {
			return scale;
		},
		getBounds() {
			return { width: doc.width, height: doc.height };
		},
		snapValue(value: number) {
			return snapToGrid(value, cellSize, snap);
		},
		snapRect(rect: WidgetRect, minW: number, minH: number) {
			let r = snapWidgetRect(rect, cellSize, snap, minW, minH);
			if (guideSnapList.length) {
				const snapped = snapRectToGuides(r, guideSnapList, 8);
				r = { ...r, x: snapped.x, y: snapped.y };
			}
			return r;
		},
		clampRect(rect: WidgetRect, minW: number, minH: number) {
			const sized = {
				...rect,
				w: Math.max(minW, rect.w),
				h: Math.max(minH, rect.h)
			};
			// Snap on = stay on the artboard. Snap off = free, including off-canvas.
			if (!snap) return sized;
			return clampWidgetRect(sized, { width: doc.width, height: doc.height }, minW, minH);
		}
	};

	setContext(WIDGET_CANVAS_CONTEXT, api);

	const gridOverlayStyle = $derived.by(() => {
		const cell = Math.max(4, cellSize);
		const major = cell * 5;
		const line = 1 / Math.max(0.05, scale);
		const fine = 'color-mix(in oklab, #171717 28%, transparent)';
		const bold = 'color-mix(in oklab, #171717 48%, transparent)';
		return [
			`background-image:`,
			`linear-gradient(to right, ${fine} ${line}px, transparent ${line}px),`,
			`linear-gradient(to bottom, ${fine} ${line}px, transparent ${line}px),`,
			`linear-gradient(to right, ${bold} ${line}px, transparent ${line}px),`,
			`linear-gradient(to bottom, ${bold} ${line}px, transparent ${line}px);`,
			`background-size:${cell}px ${cell}px, ${cell}px ${cell}px, ${major}px ${major}px, ${major}px ${major}px;`
		].join('');
	});

	function syncBoardScreen() {
		if (!viewportEl || !artboardEl) return;
		const v = viewportEl.getBoundingClientRect();
		const a = artboardEl.getBoundingClientRect();
		boardScreenX = a.left - v.left;
		boardScreenY = a.top - v.top;
	}

	function patchGuides(next: CanvasGuide[], locked = guidesLocked) {
		ondocumentchange?.({ ...doc, guides: next, guidesLocked: locked });
	}

	function absToLocalUpdate(layer: CanvasLayer, absRect: WidgetRect): CanvasLayer {
		const parentId = layer.parentId ?? null;
		const parentAbs = parentId ? (absMap.get(parentId) ?? null) : null;
		const parentLayer = parentId ? (workingLayers.find((l) => l.id === parentId) ?? null) : null;
		return layerFromAbsoluteRect(layer, absRect, parentAbs, parentLayer, {
			width: doc.width,
			height: doc.height
		});
	}

	function commitDraft() {
		if (!draftLayers) return;
		const layers = fitGroupsToChildren(draftLayers, { width: doc.width, height: doc.height });
		draftLayers = null;
		ondocumentchange?.({ ...doc, layers });
	}

	function commitGroupGeometry(next: CanvasLayer[]) {
		if (interactCount > 0) {
			draftLayers = next;
			return;
		}
		draftLayers = fitGroupsToChildren(next, { width: doc.width, height: doc.height });
		commitDraft();
	}

	function clearMoveSnapshot() {
		moveBaseLayers = null;
		moveBaseAbs = null;
	}

	function handleLayerInteract(active: boolean) {
		if (active) {
			interactCount += 1;
			if (!moveBaseLayers) {
				moveBaseLayers = workingLayers;
				moveBaseAbs = new Map(absMap);
			}
			return;
		}
		interactCount = Math.max(0, interactCount - 1);
		if (interactCount === 0) {
			clearMoveSnapshot();
			commitDraft();
		}
	}

	function cancelLayerDraft() {
		draftLayers = null;
		interactCount = 0;
		selectionBaseLayers = null;
		selectionBaseBox = null;
		selectionLive = null;
		clearMoveSnapshot();
	}

	function isLayoutLocked(layer: CanvasLayer): boolean {
		return isLayoutPositionLocked(workingLayers, layer.id, workingById);
	}

	function isSizeLocked(layer: CanvasLayer): boolean {
		return isLayoutSizeLocked(workingLayers, layer.id, workingById);
	}

	function layerLocked(layer: CanvasLayer): boolean {
		const realId = resolveSelectableId(layer.id);
		return isEffectivelyLocked(workingLayers, realId, workingById);
	}

	function handleRect(layer: CanvasLayer, rect: WidgetRect) {
		if (!sceneLayerIds.has(layer.id)) return;
		if (layerLocked(layer)) return;
		const positionLocked = isLayoutLocked(layer);
		const sizeLocked = isSizeLocked(layer);
		if (positionLocked && sizeLocked) return;
		const layers = draftLayers ?? doc.layers;
		const source = layers.find((l) => l.id === layer.id);
		if (!source) return;

		const textLike = source.kind === 'text' || source.kind === 'sticky';
		const minW = source.kind === 'line' || source.kind === 'arrow' ? 24 : textLike ? 8 : 40;
		const minH = source.kind === 'line' ? 2 : textLike ? 8 : 24;
		let nextAbs = snapLayerRect(
			{ x: rect.x, y: rect.y, w: rect.w, h: rect.h },
			cellSize,
			snap,
			{ width: doc.width, height: doc.height },
			minW,
			minH,
			guideSnapList,
			8,
			false
		);
		if (textLike && (source.autoSize ?? source.kind === 'text')) {
			// El tamaño lo pone el texto; la rejilla solo coloca.
			nextAbs = { ...nextAbs, w: rect.w, h: rect.h };
		}

		const prevAbs = absMap.get(source.id) ?? source.rect;
		if (positionLocked) {
			nextAbs = { ...nextAbs, x: prevAbs.x, y: prevAbs.y };
		}
		if (sizeLocked) {
			nextAbs = { ...nextAbs, w: prevAbs.w, h: prevAbs.h };
		}
		const dx = nextAbs.x - prevAbs.x;
		const dy = nextAbs.y - prevAbs.y;
		const moving = Math.abs(nextAbs.w - prevAbs.w) < 0.5 && Math.abs(nextAbs.h - prevAbs.h) < 0.5;
		if (moving && Math.abs(dx) < 0.01 && Math.abs(dy) < 0.01) return;
		const ancestorSelected = selectedAncestorId(workingLayers, source.id, selectedSet);
		const groupMove =
			moving &&
			!positionLocked &&
			(selectedIds.length > 1 || !!ancestorSelected) &&
			(selectedSet.has(source.id) || !!ancestorSelected) &&
			(Math.abs(dx) > 0.01 || Math.abs(dy) > 0.01);

		if (groupMove) {
			const baseLayers = moveBaseLayers ?? layers;
			const baseAbs = moveBaseAbs ?? absMap;
			const start = baseAbs.get(source.id) ?? source.rect;
			let moveDx = nextAbs.x - start.x;
			let moveDy = nextAbs.y - start.y;
			const movableIds = selectedIds.filter(
				(id) =>
					!isEffectivelyLocked(workingLayers, id, workingById) &&
					!isLayoutPositionLocked(workingLayers, id, workingById)
			);
			if (snap) {
				const top = topLevelSelectedIds(baseLayers, movableIds);
				const union = unionAbsRect(baseAbs, top);
				if (union) {
					const clamped = clampDeltaToKeepUnion(union, moveDx, moveDy, {
						width: doc.width,
						height: doc.height
					});
					moveDx = clamped.dx;
					moveDy = clamped.dy;
				}
			}
			commitGroupGeometry(
				translateSelectionAbsolute(
					baseLayers,
					movableIds,
					moveDx,
					moveDy,
					{ width: doc.width, height: doc.height },
					baseAbs
				)
			);
			return;
		}

		const sizeChanged = !moving;
		const rootSize = { width: doc.width, height: doc.height };
		let nextLayers = layers;
		if (sizeChanged && shouldAutoSizeChildren(source)) {
			nextLayers = scaleSubtreeAbsolute(layers, source.id, prevAbs, nextAbs, rootSize);
		} else if (sizeChanged && isContainerKind(source.kind)) {
			nextLayers = scaleSubtreeAbsolute(layers, source.id, prevAbs, nextAbs, rootSize, {
				scaleDescendants: false
			});
		} else {
			// Texto auto: la letra la escala MediaLayerItem desde el ancho (esquinas). Aquí solo el rect.
			const updated = absToLocalUpdate(source, nextAbs);
			nextLayers = layers.map((l) => (l.id === updated.id ? updated : l));
		}
		commitGroupGeometry(nextLayers);
	}

	function handleSelectionInteract(active: boolean) {
		handleLayerInteract(active);
		if (active && selectionBounds) {
			selectionBaseLayers = workingLayers;
			selectionBaseBox = { ...selectionBounds };
			selectionLive = { ...selectionBounds };
			return;
		}
		selectionBaseLayers = null;
		selectionBaseBox = null;
		selectionLive = null;
	}

	function handleSelectionRect(rect: { x: number; y: number; w: number; h: number }) {
		selectionLive = rect;
		if (!selectionBaseLayers || !selectionBaseBox) return;
		commitGroupGeometry(
			scaleSelectionAbsolute(selectionBaseLayers, selectedIds, selectionBaseBox, rect, {
				width: doc.width,
				height: doc.height
			})
		);
	}

	function groupedChildPassthrough(layer: CanvasLayer): boolean {
		if (getAncestors(workingLayers, layer.id).some((a) => selectedSet.has(a.id))) return true;
		if (selectedSet.has(layer.id)) return false;
		return !!enclosingGroupId(workingLayers, layer.id);
	}

	function selectLayer(id: string, e: MouseEvent) {
		e.stopPropagation();
		let realId = resolveSelectableId(id);
		if (e.metaKey || e.ctrlKey) {
			const hit = pickLayerAtDoc(clientToDoc(e.clientX, e.clientY));
			if (hit) realId = resolveSelectableId(hit);
			const set = new Set(selectedIds);
			if (set.has(realId)) set.delete(realId);
			else set.add(realId);
			onselect?.([...set]);
			return;
		}
		if (e.shiftKey) {
			const set = new Set(selectedIds);
			if (set.has(realId)) set.delete(realId);
			else set.add(realId);
			onselect?.([...set]);
			return;
		}
		// Keep multi-selection when clicking an already-selected item (group drag).
		if (selectedSet.has(realId)) return;
		onselect?.([realId]);
	}

	function clearSelectionIfEmptyClick(e?: MouseEvent) {
		if (skipClearClick) {
			skipClearClick = false;
			return;
		}
		if (e) {
			const t = e.target as HTMLElement | null;
			if (
				t?.closest(
					'[data-layer-item], [data-layer-frame], [data-resize-handle], [data-guide], [data-ruler]'
				)
			) {
				return;
			}
		}
		onselect?.([]);
	}

	function hasElementDrag(dt: DataTransfer | null) {
		if (!dt) return false;
		return [...dt.types].includes(CANVAS_ELEMENT_MIME);
	}

	function handleElementDragOver(e: DragEvent) {
		if (!hasElementDrag(e.dataTransfer)) return;
		e.preventDefault();
		if (e.dataTransfer) e.dataTransfer.dropEffect = 'copy';
	}

	function handleElementDrop(e: DragEvent) {
		if (!hasElementDrag(e.dataTransfer)) return;
		e.preventDefault();
		e.stopPropagation();
		const raw = e.dataTransfer?.getData(CANVAS_ELEMENT_MIME);
		if (!raw || !ondropelement) return;
		try {
			const def = JSON.parse(raw) as CanvasElementDef;
			const pt = clientToDoc(e.clientX, e.clientY);
			ondropelement({ def, x: pt.x, y: pt.y });
		} catch {
			/* ignore bad payload */
		}
	}

	function layerHitBoxes(): { id: string; x: number; y: number; width: number; height: number }[] {
		if (!artboardEl || !viewportEl) return [];
		const vRect = viewportEl.getBoundingClientRect();
		const aRect = artboardEl.getBoundingClientRect();
		const originX = aRect.left - vRect.left + viewportEl.scrollLeft;
		const originY = aRect.top - vRect.top + viewportEl.scrollTop;
		const s = scale;
		const items = sorted
			.filter((l) => {
				if (!effectivelyVisible.has(l.id)) return false;
				const realId = resolveSelectableId(l.id);
				if (!sceneLayerIds.has(realId)) return false;
				if (isEffectivelyLocked(workingLayers, realId, workingById)) return false;
				// Don't always rubber-band-select the full-bleed root panel.
				const scene = workingLayers.find((x) => x.id === realId);
				if (scene?.kind === 'canvasPanel') return false;
				return true;
			})
			.map((l) => {
				const r = paintAbsMap.get(l.id) ?? absMap.get(l.id) ?? l.rect;
				return {
					id: resolveSelectableId(l.id),
					x: originX + r.x * s,
					y: originY + r.y * s,
					width: r.w * s,
					height: r.h * s
				};
			});
		// Flattened widgets emit host + synthetic children with the same selectable id.
		return mergeMarqueeItemsById(items);
	}

	function clientToDoc(clientX: number, clientY: number) {
		if (!artboardEl) return { x: 0, y: 0 };
		const aRect = artboardEl.getBoundingClientRect();
		return {
			x: (clientX - aRect.left) / scale,
			y: (clientY - aRect.top) / scale
		};
	}

	/** Topmost selectable layer at a document point (deepest in paint order). */
	function pickLayerAtDoc(pt: { x: number; y: number }): string | null {
		for (let i = sorted.length - 1; i >= 0; i--) {
			const l = sorted[i];
			if (!effectivelyVisible.has(l.id) || isEffectivelyLocked(workingLayers, l.id, workingById)) {
				continue;
			}
			const selectable = resolveSelectableId(l.id);
			if (!sceneLayerIds.has(l.id) && !sceneLayerIds.has(selectable)) continue;
			const r = paintAbsMap.get(l.id) ?? l.rect;
			if (pt.x >= r.x && pt.x <= r.x + r.w && pt.y >= r.y && pt.y <= r.y + r.h) {
				return selectable;
			}
		}
		return null;
	}

	function findScrollBoxAtDoc(pt: { x: number; y: number }): string | null {
		const byId = new Map(displayLayers.map((l) => [l.id, l]));
		for (let i = sorted.length - 1; i >= 0; i--) {
			const l = sorted[i];
			if (!effectivelyVisible.has(l.id)) continue;
			const r = paintAbsMap.get(l.id) ?? absMap.get(l.id);
			if (!r) continue;
			if (pt.x < r.x || pt.x > r.x + r.w || pt.y < r.y || pt.y > r.y + r.h) continue;
			let cur: typeof l | undefined = l;
			while (cur) {
				if (cur.kind === 'scrollBox') return cur.id;
				cur = cur.parentId ? byId.get(cur.parentId) : undefined;
			}
		}
		return null;
	}

	function handleScrollWheel(e: WheelEvent) {
		if (drawMode) return;
		const pt = clientToDoc(e.clientX, e.clientY);
		const boxId = findScrollBoxAtDoc(pt);
		if (!boxId) return;
		setScrollOffset(
			boxId,
			{
				x: (scrollOffsets.get(boxId)?.x ?? 0) + e.deltaX,
				y: (scrollOffsets.get(boxId)?.y ?? 0) + e.deltaY
			},
			e
		);
	}

	function setScrollOffset(boxId: string, raw: { x: number; y: number }, e?: WheelEvent) {
		const { maxX, maxY } = scrollBoxOverflow(boxId, displayLayers, absMap);
		if (maxX <= 0 && maxY <= 0) return;
		const cur = scrollOffsets.get(boxId) ?? { x: 0, y: 0 };
		const next = {
			x: Math.min(maxX, Math.max(0, raw.x)),
			y: Math.min(maxY, Math.max(0, raw.y))
		};
		if (next.x === cur.x && next.y === cur.y) return;
		e?.preventDefault();
		e?.stopPropagation();
		const map = new Map(scrollOffsets);
		map.set(boxId, next);
		scrollOffsets = map;
	}

	function beginScrollThumbDrag(
		boxId: string,
		axis: 'x' | 'y',
		chrome: { x: number; y: number; maxX: number; maxY: number },
		vMetrics: ReturnType<typeof scrollBarMetrics>,
		hMetrics: ReturnType<typeof scrollBarMetrics>,
		e: PointerEvent
	) {
		e.stopPropagation();
		e.preventDefault();
		const thumb = e.currentTarget as HTMLElement;
		const track = thumb.parentElement;
		if (!track) return;
		thumb.setPointerCapture(e.pointerId);

		const move = (ev: PointerEvent) => {
			const rect = track.getBoundingClientRect();
			if (axis === 'y' && vMetrics) {
				const travel = Math.max(0, rect.height - vMetrics.thumb);
				const y = ev.clientY - rect.top - vMetrics.thumb / 2;
				const ratio = travel > 0 ? Math.min(1, Math.max(0, y / travel)) : 0;
				setScrollOffset(boxId, { x: chrome.x, y: ratio * chrome.maxY });
			} else if (axis === 'x' && hMetrics) {
				const travel = Math.max(0, rect.width - hMetrics.thumb);
				const x = ev.clientX - rect.left - hMetrics.thumb / 2;
				const ratio = travel > 0 ? Math.min(1, Math.max(0, x / travel)) : 0;
				setScrollOffset(boxId, { x: ratio * chrome.maxX, y: chrome.y });
			}
		};
		const up = (ev: PointerEvent) => {
			thumb.releasePointerCapture(ev.pointerId);
			thumb.removeEventListener('pointermove', move);
			thumb.removeEventListener('pointerup', up);
			thumb.removeEventListener('pointercancel', up);
		};
		thumb.addEventListener('pointermove', move);
		thumb.addEventListener('pointerup', up);
		thumb.addEventListener('pointercancel', up);
	}

	function jumpScrollTrack(
		boxId: string,
		axis: 'x' | 'y',
		chrome: { x: number; y: number; maxX: number; maxY: number },
		vMetrics: ReturnType<typeof scrollBarMetrics>,
		hMetrics: ReturnType<typeof scrollBarMetrics>,
		e: PointerEvent
	) {
		if ((e.target as HTMLElement).dataset.scrollThumb) return;
		e.stopPropagation();
		const track = e.currentTarget as HTMLElement;
		const rect = track.getBoundingClientRect();
		if (axis === 'y' && vMetrics) {
			const travel = Math.max(0, rect.height - vMetrics.thumb);
			const y = e.clientY - rect.top - vMetrics.thumb / 2;
			const ratio = travel > 0 ? Math.min(1, Math.max(0, y / travel)) : 0;
			setScrollOffset(boxId, { x: chrome.x, y: ratio * chrome.maxY });
		} else if (axis === 'x' && hMetrics) {
			const travel = Math.max(0, rect.width - hMetrics.thumb);
			const x = e.clientX - rect.left - hMetrics.thumb / 2;
			const ratio = travel > 0 ? Math.min(1, Math.max(0, x / travel)) : 0;
			setScrollOffset(boxId, { x: ratio * chrome.maxX, y: chrome.y });
		}
	}

	function snapDocPoint(pt: { x: number; y: number }) {
		if (!snap) return pt;
		return {
			x: Math.round(pt.x / cellSize) * cellSize,
			y: Math.round(pt.y / cellSize) * cellSize
		};
	}

	function finishDraft(closed: boolean) {
		if (draftPoints.length < 2) {
			draftPoints = [];
			draftCursor = null;
			ondrawcancel?.();
			return;
		}
		const points = [...draftPoints];
		draftPoints = [];
		draftCursor = null;
		ondrawcomplete?.({ points, closed });
	}

	function cancelDraft() {
		draftPoints = [];
		draftCursor = null;
		ondrawcancel?.();
	}

	function handleDrawClick(e: MouseEvent) {
		if (!drawMode) return;
		e.preventDefault();
		e.stopPropagation();
		const raw = clientToDoc(e.clientX, e.clientY);
		const pt = snapDocPoint(raw);
		if (draftPoints.length >= 3) {
			const first = draftPoints[0];
			const dist = Math.hypot(pt.x - first.x, pt.y - first.y);
			if (dist <= 12 / scale) {
				finishDraft(true);
				return;
			}
		}
		draftPoints = [...draftPoints, pt];
	}

	function handleDrawMove(e: MouseEvent) {
		if (!drawMode || !draftPoints.length) {
			draftCursor = null;
			return;
		}
		draftCursor = snapDocPoint(clientToDoc(e.clientX, e.clientY));
	}

	function handleDrawDblClick(e: MouseEvent) {
		if (!drawMode) return;
		e.preventDefault();
		e.stopPropagation();
		finishDraft(false);
	}

	function pathAbsRect(layer: CanvasLayer) {
		return paintAbsMap.get(layer.id) ?? absMap.get(layer.id) ?? layer.rect;
	}

	function pathAbsPoints(layer: CanvasLayer) {
		return pathPointsToDoc(layer, pathAbsRect(layer));
	}

	function commitPathDocPoints(layer: CanvasLayer, docPoints: { x: number; y: number }[]) {
		const baked = rebakePathLayer(layer, docPoints);
		// rebake yields an absolute rect; convert back to parent-local for the document.
		const localized = absToLocalUpdate(
			{ ...layer, points: baked.points, closed: baked.closed },
			baked.rect
		);
		onlayerchange?.({
			...localized,
			points: baked.points,
			closed: baked.closed
		});
	}

	function beginPathPointDrag(index: number, e: PointerEvent) {
		if (!selectedPath || isEffectivelyLocked(workingLayers, selectedPath.id, workingById)) return;
		e.preventDefault();
		e.stopPropagation();
		activePathPoint = index;
		const meta = selectedPath;
		const working = pathAbsPoints(meta);
		const target = e.currentTarget as HTMLElement;
		target.setPointerCapture(e.pointerId);
		const onMove = (ev: PointerEvent) => {
			working[index] = snapDocPoint(clientToDoc(ev.clientX, ev.clientY));
			commitPathDocPoints(
				meta,
				working.map((p) => ({ ...p }))
			);
		};
		const onUp = () => {
			try {
				target.releasePointerCapture(e.pointerId);
			} catch {
				/* ignore */
			}
			window.removeEventListener('pointermove', onMove);
			window.removeEventListener('pointerup', onUp);
		};
		window.addEventListener('pointermove', onMove);
		window.addEventListener('pointerup', onUp);
	}

	function insertPathPoint(afterIndex: number, e: MouseEvent) {
		if (!selectedPath || isEffectivelyLocked(workingLayers, selectedPath.id, workingById)) return;
		e.preventDefault();
		e.stopPropagation();
		const docs = pathAbsPoints(selectedPath);
		const pt = snapDocPoint(clientToDoc(e.clientX, e.clientY));
		docs.splice(afterIndex + 1, 0, pt);
		commitPathDocPoints(selectedPath, docs);
	}

	function removeActivePathPoint() {
		if (
			!selectedPath ||
			isEffectivelyLocked(workingLayers, selectedPath.id, workingById) ||
			activePathPoint == null
		)
			return;
		const docs = pathAbsPoints(selectedPath);
		if (docs.length <= 2) return;
		docs.splice(activePathPoint, 1);
		activePathPoint = null;
		commitPathDocPoints(selectedPath, docs);
	}

	$effect(() => {
		if (!drawMode) {
			draftPoints = [];
			draftCursor = null;
		}
	});

	$effect(() => {
		if (!selectedPath) activePathPoint = null;
	});

	function clampGuidePos(orientation: CanvasGuideOrientation, pos: number) {
		const max = orientation === 'vertical' ? doc.width : doc.height;
		let p = Math.min(Math.max(0, pos), max);
		if (snap) p = snapToGrid(p, cellSize, true);
		return p;
	}

	function setGuidePreview(orientation: CanvasGuideOrientation, clientX: number, clientY: number) {
		if (!artboardEl) return;
		const r = artboardEl.getBoundingClientRect();
		guidePreview = {
			orientation,
			x: clientX - r.left,
			y: clientY - r.top
		};
	}

	function beginGuideDrag(guide: CanvasGuide, e: PointerEvent) {
		if (guidesLocked || guide.locked) return;
		e.preventDefault();
		e.stopPropagation();
		draggingGuideId = guide.id;
		setGuidePreview(guide.orientation, e.clientX, e.clientY);
		const target = e.currentTarget as HTMLElement;
		target.setPointerCapture(e.pointerId);

		const onMove = (ev: PointerEvent) => {
			setGuidePreview(guide.orientation, ev.clientX, ev.clientY);
			const pt = clientToDoc(ev.clientX, ev.clientY);
			const pos = clampGuidePos(guide.orientation, guide.orientation === 'vertical' ? pt.x : pt.y);
			patchGuides(guides.map((g) => (g.id === guide.id ? { ...g, position: pos } : g)));
		};
		const onUp = (ev: PointerEvent) => {
			draggingGuideId = null;
			guidePreview = null;
			try {
				target.releasePointerCapture(ev.pointerId);
			} catch {
				/* ignore */
			}
			window.removeEventListener('pointermove', onMove);
			window.removeEventListener('pointerup', onUp);
		};
		window.addEventListener('pointermove', onMove);
		window.addEventListener('pointerup', onUp);
	}

	/** Drag from ruler: live full-stage preview, commit guide on release. */
	function beginRulerDrag(orientation: CanvasGuideOrientation, e: PointerEvent) {
		e.preventDefault();
		e.stopPropagation();
		setGuidePreview(orientation, e.clientX, e.clientY);

		const onMove = (ev: PointerEvent) => {
			setGuidePreview(orientation, ev.clientX, ev.clientY);
		};
		const onUp = (ev: PointerEvent) => {
			const pt = clientToDoc(ev.clientX, ev.clientY);
			const pos = clampGuidePos(orientation, orientation === 'vertical' ? pt.x : pt.y);
			patchGuides([...guides, createCanvasGuide(orientation, pos)], false);
			guidePreview = null;
			window.removeEventListener('pointermove', onMove);
			window.removeEventListener('pointerup', onUp);
		};
		window.addEventListener('pointermove', onMove);
		window.addEventListener('pointerup', onUp);
	}

	function removeGuide(id: string) {
		const guide = guides.find((g) => g.id === id);
		if (!guide || guidesLocked || guide.locked) return;
		patchGuides(guides.filter((g) => g.id !== id));
	}

	onMount(() => {
		if (!viewportEl) return;
		const el = viewportEl;
		const ro = new ResizeObserver(() => {
			vw = el.clientWidth;
			vh = el.clientHeight;
			requestAnimationFrame(syncBoardScreen);
		});
		ro.observe(el);
		vw = el.clientWidth;
		vh = el.clientHeight;
		requestAnimationFrame(syncBoardScreen);

		const onScroll = () => syncBoardScreen();
		el.addEventListener('scroll', onScroll, { passive: true });

		const disposeMarquee = attachMarqueeSelect(el, {
			getItems: () => layerHitBoxes(),
			shouldIgnore: (target) => {
				if (drawMode) return true;
				if (!(target instanceof Element)) return false;
				if (
					target.closest(
						'[data-resize-handle], [data-guide], [data-ruler], [data-path-point], button, input, textarea'
					)
				) {
					return true;
				}
				const frame = target.closest('[data-layer-frame]');
				if (!frame) return false;
				const id = frame.getAttribute('data-layer-frame');
				if (!id) return true;
				const realId = resolveSelectableId(id);
				const scene = workingLayers.find((l) => l.id === realId);
				// Full-bleed / layout shells: empty drag = marquee. Selected non-root
				// shells still drag-move. Root canvasPanel always marquees.
				if (scene && isMarqueePassThroughKind(scene.kind)) {
					if (scene.kind === 'canvasPanel') return false;
					return selectedSet.has(realId);
				}
				return true;
			},
			onRect: (r) => (marquee = r),
			onDrag: ({ ids, modifier }) => {
				onselect?.(resolveMarqueeSelection(ids, selectedIds, modifier));
			},
			onSelect: ({ ids, modifier }) => {
				skipClearClick = true;
				onselect?.(resolveMarqueeSelection(ids, selectedIds, modifier));
				requestAnimationFrame(() => {
					requestAnimationFrame(() => {
						skipClearClick = false;
					});
				});
			}
		});

		const onWheel = (e: WheelEvent) => {
			if (e.ctrlKey || e.metaKey) {
				e.preventDefault();
				const intensity = Math.min(0.25, Math.abs(e.deltaY) / 400);
				const step = (e.deltaY > 0 ? -1 : 1) * Math.max(0.05, intensity);
				onzoom?.(Math.round((zoom + step) * 100) / 100);
				return;
			}
			e.preventDefault();
			el.scrollLeft += e.deltaX || e.deltaY;
			el.scrollTop += e.deltaY;
		};
		el.addEventListener('wheel', onWheel, { passive: false });

		let panX = 0;
		let panY = 0;
		let panning = false;
		const onPointerDown = (e: PointerEvent) => {
			if (e.button !== 1) return;
			e.preventDefault();
			panning = true;
			panX = e.clientX;
			panY = e.clientY;
			el.setPointerCapture(e.pointerId);
		};
		const onPointerMove = (e: PointerEvent) => {
			if (!panning) return;
			el.scrollLeft -= e.clientX - panX;
			el.scrollTop -= e.clientY - panY;
			panX = e.clientX;
			panY = e.clientY;
		};
		const onPointerUp = (e: PointerEvent) => {
			if (!panning) return;
			panning = false;
			try {
				el.releasePointerCapture(e.pointerId);
			} catch {
				/* ignore */
			}
		};
		el.addEventListener('pointerdown', onPointerDown);
		el.addEventListener('pointermove', onPointerMove);
		el.addEventListener('pointerup', onPointerUp);
		el.addEventListener('auxclick', (e) => {
			if (e.button === 1) e.preventDefault();
		});

		return () => {
			ro.disconnect();
			disposeMarquee();
			el.removeEventListener('scroll', onScroll);
			el.removeEventListener('wheel', onWheel);
			el.removeEventListener('pointerdown', onPointerDown);
			el.removeEventListener('pointermove', onPointerMove);
			el.removeEventListener('pointerup', onPointerUp);
		};
	});

	$effect(() => {
		// Re-measure when zoom / board size changes
		scale;
		boardW;
		boardH;
		queueMicrotask(syncBoardScreen);
	});
</script>

<svelte:window
	onblur={() => {
		if (draftLayers) cancelLayerDraft();
	}}
	onkeydown={(e) => {
		const t = e.target as HTMLElement | null;
		if (t && (t.tagName === 'INPUT' || t.tagName === 'TEXTAREA' || t.isContentEditable)) return;
		if (drawMode) {
			if (e.key === 'Escape') {
				e.preventDefault();
				cancelDraft();
			} else if (e.key === 'Enter') {
				e.preventDefault();
				finishDraft(false);
			}
			return;
		}
		if (e.key === 'Escape' && draftLayers) {
			e.preventDefault();
			cancelLayerDraft();
			return;
		}
		if ((e.key === 'Delete' || e.key === 'Backspace') && e.altKey && activePathPoint != null) {
			e.preventDefault();
			removeActivePathPoint();
		}
	}}
/>

<div bind:this={stageEl} class={['min-h-0 relative flex h-full w-full flex-col', className]}>
	<!-- Top ruler — slim, crisp ticks -->
	<div
		class="border-black/10 dark:border-white/10 relative z-30 flex shrink-0 border-b bg-[#eceff3] dark:bg-[#1e2329]"
	>
		<div
			class="border-black/10 dark:border-white/10 shrink-0 border-r bg-[#e2e6eb] dark:bg-[#181c21]"
			style:width={`${RULER_LEFT}px`}
			style:height={`${RULER_TOP}px`}
		></div>
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div
			data-ruler="x"
			class="min-w-0 relative flex-1 cursor-ns-resize overflow-hidden"
			style:height={`${RULER_TOP}px`}
			title={ct('Drag down to add a horizontal guide')}
			onpointerdown={(e) => {
				if (e.button !== 0) return;
				beginRulerDrag('horizontal', e);
			}}
		>
			<svg class="inset-0 absolute h-full w-full" aria-hidden="true">
				{#each rulerTicksX as tick (tick.pos)}
					{@const left = tickX(tick.pos)}
					{#if left >= -8 && left <= (vw || 0) + 8}
						<line
							x1={left}
							x2={left}
							y1={tick.level === 'major' ? 5 : tick.level === 'mid' ? 9 : 12}
							y2={RULER_TOP}
							stroke="currentColor"
							class={tick.level === 'major'
								? 'text-slate-500 dark:text-slate-400'
								: tick.level === 'mid'
									? 'text-slate-400/80 dark:text-slate-500'
									: 'text-slate-300 dark:text-slate-600'}
							stroke-width="1"
						/>
						{#if tick.level === 'major'}
							<text
								x={left + 3}
								y="9"
								class="fill-slate-600 dark:fill-slate-300"
								font-size="9"
								font-family="ui-monospace, SFMono-Regular, Menlo, monospace"
							>
								{Math.round(tick.pos)}
							</text>
						{/if}
					{/if}
				{/each}
			</svg>
		</div>
	</div>

	<div class="min-h-0 min-w-0 flex flex-1">
		<!-- Left ruler — upright labels (not rotated) so digits stay readable -->
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div
			data-ruler="y"
			class="border-black/10 dark:border-white/10 relative z-30 shrink-0 cursor-ew-resize overflow-hidden border-r bg-[#eceff3] dark:bg-[#1e2329]"
			style:width={`${RULER_LEFT}px`}
			title={ct('Drag right to add a vertical guide')}
			onpointerdown={(e) => {
				if (e.button !== 0) return;
				beginRulerDrag('vertical', e);
			}}
		>
			<svg class="inset-0 pointer-events-none absolute h-full w-full" aria-hidden="true">
				{#each rulerTicksY as tick (tick.pos)}
					{@const top = tickY(tick.pos)}
					{#if top >= -8 && top <= (vh || 0) + 8}
						<line
							y1={top}
							y2={top}
							x1={tick.level === 'major' ? 22 : tick.level === 'mid' ? 28 : 31}
							x2={RULER_LEFT}
							stroke="currentColor"
							class={tick.level === 'major'
								? 'text-slate-500 dark:text-slate-400'
								: tick.level === 'mid'
									? 'text-slate-400/80 dark:text-slate-500'
									: 'text-slate-300 dark:text-slate-600'}
							stroke-width="1"
						/>
					{/if}
				{/each}
			</svg>
			{#each rulerTicksY as tick (tick.pos)}
				{#if tick.level === 'major'}
					{@const top = tickY(tick.pos)}
					{#if top >= 4 && top <= (vh || 0) - 2}
						<span
							class="left-0.5 font-mono text-slate-700 dark:text-slate-200 pointer-events-none absolute w-[20px] text-right text-[9px] leading-none tabular-nums"
							style:top={`${top}px`}
							style:transform="translateY(-50%)"
						>
							{Math.round(tick.pos)}
						</span>
					{/if}
				{/if}
			{/each}
		</div>

		<!-- Scrollable canvas viewport -->
		<!-- svelte-ignore a11y_no_static_element_interactions -->
		<div
			bind:this={viewportEl}
			class="min-h-0 min-w-0 bg-neutral-200 dark:bg-neutral-950 relative flex-1 overflow-auto"
			role="presentation"
			onclick={clearSelectionIfEmptyClick}
			ondragover={handleElementDragOver}
			ondrop={handleElementDrop}
		>
			<div
				class="flex items-center justify-center"
				style:min-width="100%"
				style:min-height="100%"
				style:width={`${Math.max(vw || 0, boardW + PAD * 2)}px`}
				style:height={`${Math.max(vh || 0, boardH + PAD * 2)}px`}
			>
				<div
					class={[
						'relative shrink-0',
						preview === 'desktop' && 'rounded-xl border-border shadow-lg border',
						preview === 'tablet' &&
							'border-neutral-800 shadow-lg bg-neutral-900 p-1.5 rounded-[1.25rem] border-8',
						preview === 'mobile' &&
							'border-neutral-800 shadow-lg bg-neutral-900 p-1.5 rounded-[1.75rem] border-8'
					]}
				>
					<!-- svelte-ignore a11y_no_static_element_interactions -->
					<!-- svelte-ignore a11y_click_events_have_key_events -->
					<div
						bind:this={artboardEl}
						onwheel={handleScrollWheel}
						onclick={(e) => {
							e.stopPropagation();
							if (drawMode) {
								handleDrawClick(e);
								return;
							}
							clearSelectionIfEmptyClick(e);
						}}
						ondblclick={(e) => {
							if (drawMode) {
								handleDrawDblClick(e);
								return;
							}
							const pt = clientToDoc(e.clientX, e.clientY);
							const hit = pickLayerAtDoc(pt);
							if (hit) onenterlayer?.(hit);
						}}
						onmousemove={handleDrawMove}
						class={[
							'ring-black/10 relative shrink-0 overflow-visible shadow-[0_8px_40px_rgba(15,23,42,0.18)] ring-1',
							drawMode && 'cursor-crosshair'
						]}
						style:width={`${boardW}px`}
						style:height={`${boardH}px`}
					>
						<div
							class="left-0 top-0 absolute origin-top-left overflow-visible"
							style:width={`${doc.width}px`}
							style:height={`${doc.height}px`}
							style:transform={`scale(${scale})`}
						>
							<!-- Artboard surface (clipped). Layers sit above and may overhang like a compositor. -->
							<div class="inset-0 pointer-events-none absolute overflow-hidden" aria-hidden="true">
								{#if artboardTransparent}
									<div
										class="inset-0 absolute"
										style:background-color="#f5f5f5"
										style:background-image="linear-gradient(45deg,#e5e5e5 25%,transparent
										25%),linear-gradient(-45deg,#e5e5e5 25%,transparent
										25%),linear-gradient(45deg,transparent 75%,#e5e5e5
										75%),linear-gradient(-45deg,transparent 75%,#e5e5e5 75%)"
										style:background-size="16px 16px"
										style:background-position="0 0,0 8px,8px -8px,-8px 0"
									></div>
								{/if}
								<div class="inset-0 absolute" style:background-color={doc.background}></div>
							</div>

							<div class={['inset-0 absolute overflow-visible', drawMode && 'pointer-events-none']}>
								{#each sorted as layer, paintIndex (layer.id)}
									{#if effectivelyVisible.has(layer.id)}
										{@const realId = resolveSelectableId(layer.id)}
										{@const isSynthetic = !sceneLayerIds.has(layer.id)}
										{@const lockedPass = layerLocked(layer) || isSynthetic}
										{@const displayRect = paintAbsMap.get(layer.id) ?? layer.rect}
										{@const clipPath = clipPathForLayer(layer.id, displayLayers, paintAbsMap)}
										{@const sceneLayer = workingLayers.find((l) => l.id === realId)}
										{@const marqueeBg = !!sceneLayer && isMarqueePassThroughKind(sceneLayer.kind)}
										{@const isSelected = selectedSet.has(realId) && !isSynthetic}
										{@const positionLocked = isLayoutLocked(layer)}
										{@const sizeLocked = isSizeLocked(layer)}
										{@const dragOk =
											!lockedPass &&
											(!marqueeBg || (isSelected && sceneLayer?.kind !== 'canvasPanel'))}
										<!-- svelte-ignore a11y_no_static_element_interactions -->
										<div
											data-layer-item
											data-marquee-id={realId}
											class="contents"
											oncontextmenu={(e) => {
												if (lockedPass && isSynthetic) {
													e.preventDefault();
													e.stopPropagation();
													onselect?.([realId]);
													oncontextlayer?.({ id: realId, x: e.clientX, y: e.clientY });
													return;
												}
												if (lockedPass) return;
												e.preventDefault();
												e.stopPropagation();
												if (!selectedSet.has(realId)) onselect?.([realId]);
												oncontextlayer?.({ id: realId, x: e.clientX, y: e.clientY });
											}}
										>
											<MediaLayerItem
												{layer}
												{displayRect}
												{clipPath}
												stackIndex={paintIndex}
												paintTransform={paintTransformForLayer(
													displayLayers,
													layer.id,
													paintAbsMap,
													layerById
												)}
												selected={isSelected}
												showHandles={isSelected && selectedIds.length === 1}
												passthrough={lockedPass || groupedChildPassthrough(layer)}
												followStageRect={selectedIds.length > 1 ||
													!!selectedAncestorId(workingLayers, realId, selectedSet)}
												readOnly={isSynthetic}
												layoutPositionLocked={positionLocked || (marqueeBg && !dragOk)}
												layoutSizeLocked={sizeLocked}
												onclick={(e) => selectLayer(layer.id, e)}
												ondblclick={(e) => {
													if (lockedPass) return;
													const pt = clientToDoc(e.clientX, e.clientY);
													const hit = pickLayerAtDoc(pt) ?? realId;
													onenterlayer?.(hit);
												}}
												onchange={(rect) => handleRect(layer, rect)}
												onpatch={(partial) => {
													const source = (draftLayers ?? doc.layers).find((l) => l.id === realId);
													if (!source) return;
													const next = {
														...source,
														...partial,
														rect: partial.rect ? { ...source.rect, ...partial.rect } : source.rect
													};
													if (draftLayers) {
														draftLayers = draftLayers.map((l) => (l.id === realId ? next : l));
														return;
													}
													onlayerchange?.(next);
												}}
												editing={editingTextId === realId && !isSynthetic}
												ontextcommit={(text) => ontextcommit?.(realId, text)}
												oninteract={handleLayerInteract}
											/>
										</div>
									{/if}
								{/each}

								{#each ancestorOutlineIds as pid (pid)}
									{@const outline = paintAbsMap.get(pid)}
									{#if outline}
										<div
											class="pointer-events-none absolute z-[999980] outline outline-1 outline-[#3b82f6]/80 outline-dashed"
											style:left="{outline.x}px"
											style:top="{outline.y}px"
											style:width="{outline.w}px"
											style:height="{outline.h}px"
											style:transform={paintTransformForLayer(
												displayLayers,
												pid,
												paintAbsMap,
												layerById
											)}
											style:transform-origin="0 0"
											aria-hidden="true"
										></div>
									{/if}
								{/each}

								{#if selectedIds.length > 1}
									{#each selectedIds as sid (sid)}
										{@const outline = paintAbsMap.get(sid)}
										{#if outline}
											<div
												class="pointer-events-none absolute z-[999985] outline outline-2 outline-[#3b82f6]"
												style:left="{outline.x}px"
												style:top="{outline.y}px"
												style:width="{outline.w}px"
												style:height="{outline.h}px"
												aria-hidden="true"
											></div>
										{/if}
									{/each}
									{#if selectionFrame}
										<div data-marquee-ignore class="contents">
											<WidgetFrame
												freeform
												showChrome={false}
												flush
												handleStyle="canva"
												snapMode="live"
												handlesVisible={true}
												raiseOnSelect={false}
												stackIndex={999999}
												draggable={false}
												resizable={true}
												rect={selectionFrame}
												minW={16}
												minH={16}
												class="pointer-events-none bg-transparent"
												onchange={handleSelectionRect}
												oninteract={handleSelectionInteract}
											/>
										</div>
									{/if}
								{/if}

								<!-- ScrollBox chrome above nested layer content -->
								{#each displayLayers.filter((l) => l.kind === 'scrollBox') as box (box.id + ':scroll')}
									{#if effectivelyVisible.has(box.id)}
										{@const boxRect = paintAbsMap.get(box.id) ?? box.rect}
										{@const scrollOver = scrollBoxOverflow(box.id, displayLayers, absMap)}
										{@const scrollOff = scrollOffsets.get(box.id) ?? { x: 0, y: 0 }}
										{@const chrome = {
											x: scrollOff.x,
											y: scrollOff.y,
											maxX: scrollOver.maxX,
											maxY: scrollOver.maxY
										}}
										{@const vScroll =
											chrome.maxY > 0 ? scrollBarMetrics(boxRect.h, chrome.maxY, chrome.y) : null}
										{@const hScroll =
											chrome.maxX > 0 ? scrollBarMetrics(boxRect.w, chrome.maxX, chrome.x) : null}
										{#if vScroll || hScroll}
											<div
												class="pointer-events-none absolute z-[999990]"
												style:left="{boxRect.x}px"
												style:top="{boxRect.y}px"
												style:width="{boxRect.w}px"
												style:height="{boxRect.h}px"
											>
												{#if vScroll}
													<!-- svelte-ignore a11y_no_static_element_interactions -->
													<div
														class="bottom-0 right-0 top-0 w-2.5 rounded-r-md bg-black/[0.04] dark:bg-white/[0.06] pointer-events-auto absolute"
														style:margin-bottom={hScroll ? '10px' : '0'}
														onpointerdown={(e) =>
															jumpScrollTrack(box.id, 'y', chrome, vScroll, hScroll, e)}
													>
														<div
															data-scroll-thumb="y"
															class="left-0.5 right-0.5 bg-neutral-400/80 absolute cursor-grab rounded-full active:cursor-grabbing"
															style:top="{vScroll.offset}px"
															style:height="{vScroll.thumb}px"
															onpointerdown={(e) =>
																beginScrollThumbDrag(box.id, 'y', chrome, vScroll, hScroll, e)}
														></div>
													</div>
												{/if}
												{#if hScroll}
													<!-- svelte-ignore a11y_no_static_element_interactions -->
													<div
														class="bottom-0 left-0 h-2.5 rounded-b-md bg-black/[0.04] dark:bg-white/[0.06] pointer-events-auto absolute"
														style:right={vScroll ? '10px' : '0'}
														onpointerdown={(e) =>
															jumpScrollTrack(box.id, 'x', chrome, vScroll, hScroll, e)}
													>
														<div
															data-scroll-thumb="x"
															class="top-0.5 bottom-0.5 bg-neutral-400/80 absolute cursor-grab rounded-full active:cursor-grabbing"
															style:left="{hScroll.offset}px"
															style:width="{hScroll.thumb}px"
															onpointerdown={(e) =>
																beginScrollThumbDrag(box.id, 'x', chrome, vScroll, hScroll, e)}
														></div>
													</div>
												{/if}
												{#if vScroll && hScroll}
													<div
														class="bottom-0 right-0 h-2.5 w-2.5 rounded-br-md bg-black/[0.06] dark:bg-white/[0.08] absolute"
														aria-hidden="true"
													></div>
												{/if}
											</div>
										{/if}
									{/if}
								{/each}
							</div>
							{#if showGrid}
								<div
									class="inset-0 pointer-events-none absolute overflow-hidden"
									style:z-index="2000000"
									style={gridOverlayStyle}
									aria-hidden="true"
								></div>
							{/if}
						</div>
					</div>
				</div>
			</div>

			<MarqueeRect rect={marquee} />
		</div>
	</div>

	<!-- Guides stay on the artboard. Rulers stay on the workspace edges. -->
	{#if showGuides}
		{#each guides as guide (guide.id)}
			{@const locked = guidesLocked || !!guide.locked}
			{@const hiding = draggingGuideId === guide.id && guidePreview}
			<!-- svelte-ignore a11y_no_static_element_interactions -->
			<div
				data-guide={guide.id}
				class={[
					'absolute',
					guide.orientation === 'vertical'
						? 'w-2 -translate-x-1/2 cursor-col-resize'
						: 'h-2 -translate-y-1/2 cursor-row-resize',
					locked && 'cursor-default',
					hiding && 'opacity-0'
				]}
				style:z-index="2100000"
				style:left={guide.orientation === 'vertical'
					? `${RULER_LEFT + tickX(guide.position)}px`
					: '0px'}
				style:top={guide.orientation === 'horizontal'
					? `${RULER_TOP + tickY(guide.position)}px`
					: '0px'}
				style:width={guide.orientation === 'horizontal'
					? `${RULER_LEFT + tickX(0) + boardW}px`
					: undefined}
				style:height={guide.orientation === 'vertical'
					? `${RULER_TOP + tickY(0) + boardH}px`
					: undefined}
				title={locked ? ct('Guide locked') : ct('Drag to move · Double-click to remove')}
				onpointerdown={(e) => beginGuideDrag(guide, e)}
				ondblclick={() => removeGuide(guide.id)}
			>
				<span
					class="bg-white pointer-events-none absolute left-1/2 w-px -translate-x-1/2"
					style:top="0px"
					style:height="{Math.max(0, RULER_TOP + tickY(0))}px"
					style:display={guide.orientation === 'vertical' ? undefined : 'none'}
					aria-hidden="true"
				></span>
				<span
					class="bg-white pointer-events-none absolute top-1/2 h-px w-full -translate-y-1/2"
					style:left="0px"
					style:width={guide.orientation === 'horizontal'
						? `${Math.max(0, RULER_LEFT + tickX(0))}px`
						: undefined}
					style:display={guide.orientation === 'horizontal' ? undefined : 'none'}
					aria-hidden="true"
				></span>
				<span
					class={[
						'bg-neutral-950 pointer-events-none absolute',
						guide.orientation === 'vertical'
							? 'left-1/2 w-px -translate-x-1/2'
							: 'h-px -translate-y-1/2'
					]}
					style:top={guide.orientation === 'vertical'
						? `${Math.max(0, RULER_TOP + tickY(0))}px`
						: '50%'}
					style:left={guide.orientation === 'horizontal'
						? `${Math.max(0, RULER_LEFT + tickX(0))}px`
						: undefined}
					style:height={guide.orientation === 'vertical' ? `${boardH}px` : undefined}
					style:width={guide.orientation === 'horizontal' ? `${boardW}px` : undefined}
					aria-hidden="true"
				></span>
				<span
					class="rounded bg-white px-1 font-medium text-neutral-950 pointer-events-none absolute py-px text-[10px] leading-none"
					style:left={guide.orientation === 'vertical'
						? '10px'
						: `${Math.max(0, RULER_LEFT + tickX(0)) + 6}px`}
					style:top={guide.orientation === 'vertical'
						? `${Math.max(0, RULER_TOP + tickY(0)) + 6}px`
						: '10px'}
				>
					{Math.round(guide.position)}
				</span>
			</div>
		{/each}
		{#if instagramCuts}
			{#each instagramCells as cell (cell.n)}
				<span
					class="font-medium text-white pointer-events-none absolute z-[2100001] text-[11px] leading-none"
					style:left="{RULER_LEFT + tickX(cell.x) + 6}px"
					style:top="{RULER_TOP + tickY(cell.y) + 6}px"
					style:text-shadow="0 0 2px #000, 0 1px 2px #000"
				>
					{cell.n}
				</span>
			{/each}
		{/if}
	{/if}

	<!-- Pen draft preview -->
	{#if drawMode && draftPoints.length}
		<svg class="inset-0 pointer-events-none absolute z-45 overflow-visible" aria-hidden="true">
			{#each draftPoints as p, i (i)}
				{@const sx = RULER_LEFT + tickX(p.x)}
				{@const sy = RULER_TOP + tickY(p.y)}
				{#if i > 0}
					{@const prev = draftPoints[i - 1]}
					<line
						x1={RULER_LEFT + tickX(prev.x)}
						y1={RULER_TOP + tickY(prev.y)}
						x2={sx}
						y2={sy}
						stroke="#3b82f6"
						stroke-width="2"
						stroke-linecap="round"
					/>
				{/if}
				<circle cx={sx} cy={sy} r="4" fill="#fff" stroke="#3b82f6" stroke-width="2" />
			{/each}
			{#if draftCursor && draftPoints.length}
				{@const last = draftPoints[draftPoints.length - 1]}
				<line
					x1={RULER_LEFT + tickX(last.x)}
					y1={RULER_TOP + tickY(last.y)}
					x2={RULER_LEFT + tickX(draftCursor.x)}
					y2={RULER_TOP + tickY(draftCursor.y)}
					stroke="#3b82f6"
					stroke-width="2"
					stroke-dasharray="4 4"
					stroke-linecap="round"
				/>
			{/if}
		</svg>
		<div
			class="bottom-3 rounded-md bg-neutral-900/90 px-3 py-1.5 text-white pointer-events-none absolute left-1/2 z-50 -translate-x-1/2 text-[11px]"
		>
			{ct('Click to add · near start to close · double-click / Enter to finish · Esc cancel')}
		</div>
	{/if}

	<!-- Editable path points -->
	{#if selectedPath && !drawMode && !isEffectivelyLocked(workingLayers, selectedPath.id, workingById)}
		{@const docs = pathAbsPoints(selectedPath)}
		{#each docs as p, i (i)}
			{@const sx = RULER_LEFT + tickX(p.x)}
			{@const sy = RULER_TOP + tickY(p.y)}
			{#if i < docs.length - 1 || selectedPath.closed}
				{@const next = docs[(i + 1) % docs.length]}
				{@const mx = RULER_LEFT + tickX((p.x + next.x) / 2)}
				{@const my = RULER_TOP + tickY((p.y + next.y) / 2)}
				<!-- svelte-ignore a11y_no_static_element_interactions -->
				<button
					type="button"
					class="h-3 w-3 border-blue-400/80 bg-white/80 absolute z-45 -translate-x-1/2 -translate-y-1/2 rounded-full border border-dashed"
					style:left={`${mx}px`}
					style:top={`${my}px`}
					title={ct('Double-click to add point')}
					ondblclick={(e) => insertPathPoint(i, e)}
				></button>
			{/if}
			<!-- svelte-ignore a11y_no_static_element_interactions -->
			<div
				data-path-point={i}
				class={[
					'h-3 w-3 border-blue-500 bg-white shadow absolute z-46 -translate-x-1/2 -translate-y-1/2 cursor-grab rounded-full border-2',
					activePathPoint === i && 'ring-blue-400 ring-2'
				]}
				style:left={`${sx}px`}
				style:top={`${sy}px`}
				title={ct('Drag to move · Alt+Delete to remove point')}
				onpointerdown={(e) => beginPathPointDrag(i, e)}
			></div>
		{/each}
	{/if}

	{#if guidePreview}
		{@const previewPos = Math.round(
			(guidePreview.orientation === 'vertical' ? guidePreview.x : guidePreview.y) / scale
		)}
		<div class="inset-0 pointer-events-none absolute z-50 overflow-hidden" aria-hidden="true">
			{#if guidePreview.orientation === 'vertical'}
				<div
					class="top-0 bg-white absolute w-px"
					style:left={`${RULER_LEFT + tickX(0) + guidePreview.x}px`}
					style:height={`${Math.max(0, RULER_TOP + tickY(0))}px`}
				></div>
				<div
					class="bg-neutral-950 absolute w-px"
					style:left={`${RULER_LEFT + tickX(0) + guidePreview.x}px`}
					style:top={`${Math.max(0, RULER_TOP + tickY(0))}px`}
					style:height={`${boardH}px`}
				></div>
				<span
					class="rounded bg-white px-1 font-medium text-neutral-950 absolute py-px text-[10px] leading-none"
					style:left={`${RULER_LEFT + tickX(0) + guidePreview.x + 10}px`}
					style:top={`${Math.max(0, RULER_TOP + tickY(0)) + 6}px`}
				>
					{previewPos}
				</span>
			{:else}
				<div
					class="left-0 bg-white absolute h-px"
					style:top={`${RULER_TOP + tickY(0) + guidePreview.y}px`}
					style:width={`${Math.max(0, RULER_LEFT + tickX(0))}px`}
				></div>
				<div
					class="bg-neutral-950 absolute h-px"
					style:top={`${RULER_TOP + tickY(0) + guidePreview.y}px`}
					style:left={`${Math.max(0, RULER_LEFT + tickX(0))}px`}
					style:width={`${boardW}px`}
				></div>
				<span
					class="rounded bg-white px-1 font-medium text-neutral-950 absolute py-px text-[10px] leading-none"
					style:left={`${Math.max(0, RULER_LEFT + tickX(0)) + 6}px`}
					style:top={`${RULER_TOP + tickY(0) + guidePreview.y + 10}px`}
				>
					{previewPos}
				</span>
			{/if}
		</div>
	{/if}
</div>
