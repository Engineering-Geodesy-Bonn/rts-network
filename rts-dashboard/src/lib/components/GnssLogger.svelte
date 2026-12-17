<!--
    GNSS logger of the speed profile time sync (separate service gnss-sync on port 8060 of this machine):
    is it recording, and start/stop of the logging. Shows nothing where that service does not run.
-->
<script lang="ts">
    import { onDestroy } from 'svelte';
    import Button from './ui/Button.svelte';
    import { confirm } from '../confirm.svelte';
    import { toast } from '../toast.svelte';

    let { compact = false }: { compact?: boolean } = $props();

    interface Logger {
        name: string;
        state: 'ok' | 'uncertain' | 'bad';
        text: string;
        rate_hz: number | null;
        nsat: number | null;
        control: {
            connected: boolean;
            polled_s_ago: number | null;
            logging_active: boolean | null;
            mode: string | null;
            command: { id: number; action: 'start' | 'stop'; state: 'pending' | 'sent' | 'done' | 'failed'; message: string } | null;
        };
    }

    const base = `http://${location.hostname}:8060`;
    let loggers = $state<Logger[]>([]);
    let available = $state(false);
    let sending = $state(false);
    let seen = new Set<number>();
    let timer: ReturnType<typeof setTimeout> | undefined;

    async function load() {
        try {
            const c = new AbortController();
            const t = setTimeout(() => c.abort(), 5000);
            const r = await fetch(`${base}/api/logger`, { cache: 'no-store', signal: c.signal });
            clearTimeout(t);
            if (!r.ok) throw new Error(String(r.status));
            loggers = (await r.json()).loggers;
            available = true;
            for (const l of loggers) {
                const cmd = l.control.command;
                if (cmd && (cmd.state === 'done' || cmd.state === 'failed') && seen.has(cmd.id)) {
                    seen.delete(cmd.id);
                    if (cmd.state === 'failed') toast.error(`GNSS logger: ${cmd.action} failed: ${cmd.message}`);
                    else toast.info(cmd.action === 'start' ? 'GNSS logging started' : 'GNSS logging stopped');
                }
            }
        } catch {
            available = false; // service not installed or not reachable: show nothing
        }
        timer = setTimeout(load, busy() ? 1000 : 3000);
    }

    const busy = () => loggers.some((l) => l.control.command && ['pending', 'sent'].includes(l.control.command.state));

    async function send(l: Logger, action: 'start' | 'stop') {
        if (action === 'stop') {
            const ok = await confirm({
                title: 'Stop GNSS logging?',
                message: 'Without GNSS data the measurements from now on cannot be synchronized.',
                confirm: 'Stop logging',
                danger: true,
            });
            if (!ok) return;
        }
        sending = true;
        try {
            // no custom headers: a simple cross-origin request without preflight
            const r = await fetch(`${base}/api/logger/${encodeURIComponent(l.name)}/${action}`, { method: 'POST' });
            const body = await r.json().catch(() => ({}));
            if (!r.ok) throw new Error(body.detail ?? `HTTP ${r.status}`);
            seen.add(body.id);
            clearTimeout(timer);
            await load();
        } catch (e) {
            toast.error(`GNSS logger: ${(e as Error).message}`);
        } finally {
            sending = false;
        }
    }

    load();
    onDestroy(() => clearTimeout(timer));

    const TONE = { ok: 'bg-good', uncertain: 'bg-warn', bad: 'bg-bad' };
    const TEXT = { ok: 'text-good', uncertain: 'text-warn', bad: 'text-bad' };
</script>

{#if available}
    {#each loggers as l (l.name)}
        {@const cmd = l.control.command}
        {@const pending = cmd && (cmd.state === 'pending' || cmd.state === 'sent')}
        <div class="panel flex flex-wrap items-center gap-x-3 gap-y-2 px-3 {compact ? 'py-2' : 'py-3'}">
            <span class="h-2.5 w-2.5 shrink-0 rounded-full {TONE[l.state]}"></span>
            <span class="min-w-0 flex-1">
                <span class="block text-[13px] font-semibold">GNSS logger <span class="font-normal text-muted">(time sync)</span></span>
                <span class="block text-xs {pending ? 'text-warn' : TEXT[l.state]}">
                    {#if pending}{cmd!.action === 'start' ? 'Starting logging …' : 'Stopping logging …'}{:else}{l.text}{/if}
                </span>
            </span>
            {#if l.control.connected}
                {#if l.control.logging_active}
                    <Button variant="stop" icon="stop" busy={sending || !!pending} disabled={sending || !!pending} onclick={() => send(l, 'stop')}>Stop logging</Button>
                {:else}
                    <Button variant="start" icon="play" busy={sending || !!pending} disabled={sending || !!pending} onclick={() => send(l, 'start')}>Start logging</Button>
                {/if}
            {:else if l.control.polled_s_ago !== null}
                <span class="text-xs text-muted">Start/stop once the logger is connected</span>
            {/if}
        </div>
    {/each}
{/if}
