<script lang="ts">
	import { ct } from '$lib/utils/canvasI18n.js';
	import FileUploader from '$lib/components/organisms/FileUploader/FileUploader.svelte';
	import MediaAssetCard from '$lib/components/molecules/MediaAssetCard/MediaAssetCard.svelte';
	import Button from '$lib/components/atoms/Button/Button.svelte';
	import {
		createMediaAsset,
		kindFromFile,
		probeMediaSrc,
		type MediaAsset,
		type MediaAssetKind
	} from '$lib/utils/mediaTracks.js';

	interface MediaAssetBrowserProps {
		assets?: MediaAsset[];
		selectedId?: string | null;
		accept?: string;
		helperText?: string;
		allowText?: boolean;
		/**
		 * Upload dropzone layout. Prefer `vertical` in narrow sidebars.
		 * @see FileUploader `layout`
		 */
		uploadLayout?: 'horizontal' | 'vertical' | 'compact';
		class?: string;
		onassetschange?: (assets: MediaAsset[]) => void;
		onselect?: (id: string) => void;
		onadd?: (asset: MediaAsset) => void;
	}

	let {
		assets = $bindable<MediaAsset[]>([]),
		selectedId = null,
		accept = 'image/*,video/*,audio/*',
		helperText = 'Images, video or audio',
		allowText = false,
		uploadLayout = 'vertical',
		class: className = '',
		onassetschange,
		onselect,
		onadd
	}: MediaAssetBrowserProps = $props();

	function emit(next: MediaAsset[]) {
		assets = next;
		onassetschange?.(next);
	}

	function probeMedia(src: string, kind: MediaAssetKind): Promise<Partial<MediaAsset>> {
		return probeMediaSrc(src, kind);
	}

	async function handleFiles(files: File[]) {
		const created: MediaAsset[] = [];
		for (const file of files) {
			const kind = kindFromFile(file);
			if (kind === 'text') continue;
			const src = URL.createObjectURL(file);
			const meta = await probeMedia(src, kind);
			const asset = createMediaAsset({
				kind,
				name: file.name,
				src,
				...meta
			});
			created.push(asset);
		}
		if (created.length) emit([...assets, ...created]);
	}

	function addText() {
		const asset = createMediaAsset({ kind: 'text' as MediaAssetKind, name: ct('Text layer') });
		onadd?.(asset);
		emit([...assets, asset]);
	}
</script>

<div class={['min-h-0 gap-3 p-2 flex h-full flex-col', className]}>
	<FileUploader
		label={ct('Upload')}
		{accept}
		{helperText}
		layout={uploadLayout}
		variant="multiple"
		view="grid"
		showViewToggle={false}
		showFileList={false}
		maxSizeMb={200}
		onchange={handleFiles}
	/>
	{#if allowText}
		<Button variant="secondary" size="sm" onclick={addText}>{ct('Add text')}</Button>
	{/if}
	<div class="min-h-0 flex-1 overflow-auto">
		{#if assets.length === 0}
			<p class="px-1 py-6 text-xs text-muted text-center">{ct('No assets yet')}</p>
		{:else}
			<div class="gap-2 grid grid-cols-2">
				{#each assets as asset (asset.id)}
					<MediaAssetCard
						{asset}
						selected={selectedId === asset.id}
						onclick={() => onselect?.(asset.id)}
						ondblclick={() => onselect?.(asset.id)}
					/>
				{/each}
			</div>
		{/if}
	</div>
</div>
