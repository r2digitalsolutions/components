<script lang="ts">
	import Tour from './Tour.svelte';
	import Button from '../../atoms/Button/Button.svelte';
	import { Compass, FolderPlus, Settings, UserPlus } from '@lucide/svelte';

	let open = $state(true);
	const steps = [
		{
			id: 'hello',
			title: 'Welcome aboard',
			content: 'A quick look at where everything is. You can skip it and open it again later.',
			icon: Compass
		},
		{
			id: '1',
			selector: '#tour-target-a',
			title: 'Create projects',
			content: 'Start here to create a new workspace project.',
			placement: 'bottom' as const,
			icon: FolderPlus
		},
		{
			id: '2',
			selector: '#tour-target-b',
			title: 'Invite teammates',
			content: 'Share access with your team from this button.',
			placement: 'bottom' as const,
			icon: UserPlus
		},
		{
			id: '3',
			selector: '#missing, #tour-target-c',
			title: 'Settings',
			content: 'Configure workspace preferences any time.',
			placement: 'left' as const,
			icon: Settings
		}
	];
</script>

<div
	class="rounded-2xl border-border bg-surface p-8 flex min-h-[22rem] w-[36rem] max-w-full flex-col justify-between border"
>
	<div class="gap-3 flex items-center justify-between">
		<div class="gap-3 flex">
			<span id="tour-target-a"><Button size="sm">New project</Button></span>
			<span id="tour-target-b"><Button size="sm" variant="secondary">Invite</Button></span>
		</div>
		<span id="tour-target-c"><Button size="sm" variant="outline">Settings</Button></span>
	</div>

	<div class="flex justify-center">
		<Button size="sm" variant="outline" onclick={() => (open = true)}>Start tour</Button>
	</div>
</div>

<Tour
	bind:open
	{steps}
	closeOnBackdrop={false}
	labels={{ progress: (n, total) => `${n} of ${total}` }}
/>
