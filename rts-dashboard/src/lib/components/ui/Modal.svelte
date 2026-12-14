<script lang="ts">
    import type { Snippet } from 'svelte';
    import Icon from './Icon.svelte';

    let {
        open = $bindable(false),
        title,
        wide = false,
        children,
        footer,
        onclose,
    }: {
        open?: boolean;
        title: string;
        wide?: boolean;
        children: Snippet;
        footer?: Snippet;
        onclose?: () => void;
    } = $props();

    function close() {
        open = false;
        onclose?.();
    }

    // Phones: the on-screen keyboard covers the lower part of the page without resizing it. The dialog is
    // therefore at the top and only as high as the part that stays visible.
    let visible = $state({ top: 0, height: 0 });
    $effect(() => {
        const vv = window.visualViewport;
        if (!open || !vv) return;
        const update = () => (visible = { top: Math.max(0, vv.offsetTop), height: vv.height });
        update();
        vv.addEventListener('resize', update);
        vv.addEventListener('scroll', update);
        return () => {
            vv.removeEventListener('resize', update);
            vv.removeEventListener('scroll', update);
        };
    });
    let maxHeight = $derived(visible.height ? `${Math.max(220, visible.height - 16)}px` : '92dvh');

    function onkeydown(e: KeyboardEvent) {
        if (open && e.key === 'Escape') close();
    }
</script>

<svelte:window {onkeydown} />

{#if open}
    <div class="fixed inset-0 z-50 flex items-start justify-center px-2 pt-[calc(0.5rem+env(safe-area-inset-top))] sm:items-center sm:p-4" role="presentation">
        <button class="absolute inset-0 bg-black/50 backdrop-blur-[1px]" aria-label="Close" onclick={close}></button>
        <div
            class="relative flex w-full flex-col rounded-[8px] border border-line-strong bg-surface shadow-2xl {wide ? 'sm:max-w-3xl' : 'sm:max-w-lg'}"
            style="max-height: {maxHeight}; margin-top: {visible.top}px"
            role="dialog"
            aria-modal="true"
            aria-label={title}
        >
            <header class="flex items-center justify-between gap-3 border-b border-line bg-surface-2 px-4 py-2.5">
                <h2 class="text-[15px] font-semibold">{title}</h2>
                <button class="rounded-md p-1 text-muted hover:bg-surface-2 hover:text-fg" aria-label="Close" onclick={close}>
                    <Icon name="x" />
                </button>
            </header>
            <div class="overflow-y-auto px-4 py-4">
                {@render children()}
            </div>
            {#if footer}
                <footer class="flex flex-wrap justify-end gap-2 border-t border-line px-4 py-2.5">
                    {@render footer()}
                </footer>
            {/if}
        </div>
    </div>
{/if}
