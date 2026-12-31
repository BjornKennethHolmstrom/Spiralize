<script lang="ts">
 import { base } from '$app/paths';
 import { onMount } from 'svelte';
 import languageStore from '$lib/stores/languageStore';
 const { language } = languageStore;
 let caseId: string | null = null;
 onMount(()=>{caseId = new URLSearchParams(window.location.search).get('case');});
 $: destination = `${base}/distinction/experiments${caseId ? '?case='+encodeURIComponent(caseId) : ''}`;
</script>
<svelte:head><title>Question | Spiralize</title></svelte:head>
<main class="max-w-2xl mx-auto p-8 text-slate-900 bg-white" style="color-scheme: light">
 <h1 class="text-3xl font-bold text-amber-950">{$language==='sv'?'Ifrågasätt har flyttat':'Question has moved'}</h1>
 <p class="mt-4">{$language==='sv'?'Alla fem experiment finns nu i Distinktionslabbet.':'All five experiments are now in the Distinction Lab.'}</p>
 <a class="inline-block mt-4 underline font-medium text-amber-900" href={destination}>{$language==='sv'?'Fortsätt till experimenten':'Continue to Experiments'} →</a>
 <p class="mt-4"><a class="underline text-indigo-800" href={`${base}/paradox`}>{$language==='sv'?'Till Paradoxverkstaden':'Back to Paradox Playground'}</a></p>
</main>
