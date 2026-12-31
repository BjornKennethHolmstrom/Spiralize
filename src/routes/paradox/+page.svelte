<script lang="ts">
  import { base } from '$app/paths';
  import languageStore from '$lib/stores/languageStore';
  import data from '$lib/data/paradox-explorations.json';
  const { language } = languageStore;
  $: t = data[$language];
</script>
<svelte:head><title>{t.title} | Spiralize</title></svelte:head>
<div class="min-h-screen bg-slate-50 text-slate-900 px-4 py-10 sm:py-14" style="color-scheme: light">
  <div class="max-w-5xl mx-auto space-y-6">
    <header class="rounded-3xl border border-indigo-200 bg-gradient-to-br from-indigo-50 to-teal-50 p-6 sm:p-10">
      <nav class="flex flex-wrap gap-4 text-sm text-indigo-800 font-medium" aria-label={$language === 'sv' ? 'Relaterade sidor' : 'Related pages'}>
        <a href={`${base}/`} class="underline">Spiralize</a><a href={`${base}/lab`} class="underline">{t.lab}</a>
        <a href={`${base}/distinction`} class="underline">{$language==='sv'?'Distinktionslabbet':'Distinction Lab'}</a>
      </nav>
      <div class="text-center mt-8">
        <svg class="w-56 max-w-full mx-auto h-28" viewBox="0 0 280 110" aria-hidden="true">
          <path d="M140 55 C75 -30 5 45 63 86 C100 111 140 55 140 55 C205 -30 275 45 217 86 C180 111 140 55 140 55Z" stroke="#4338ca" stroke-width="2.5" fill="none"/>
          <path d="M140 55 C75 140 5 65 63 24 C100 -1 140 55 140 55 C205 140 275 65 217 24 C180 -1 140 55 140 55Z" stroke="#0f766e" stroke-width="2.5" fill="none"/><circle cx="140" cy="55" r="6" fill="#7c3aed"/>
        </svg>
        <h1 class="text-4xl sm:text-5xl font-bold tracking-tight text-indigo-950 mt-3">{t.title}</h1>
        <p class="text-xl text-indigo-800 mt-3">{t.subtitle}</p><p class="max-w-2xl mx-auto mt-4 text-slate-700 leading-relaxed">{t.intro}</p>
      </div>
    </header>
    {#each [{id:'navigate',title:t.navigate,description:t.navDesc,symbol:'↔',items:t.relations},{id:'interrelate',title:t.interrelate,description:t.relDesc,symbol:'⟳',items:t.relations},{id:'contemplate',title:t.contemplate,description:t.conDesc,symbol:'∞',items:t.contemplations}] as wing}
      <section class="wing bg-white border border-slate-300 rounded-2xl p-5 sm:p-7">
        <div class="flex items-start gap-4">
          <span aria-hidden="true" class="symbol">{wing.symbol}</span>
          <div class="flex-1 min-w-0"><h2 class="text-2xl font-semibold text-indigo-950"><a class="underline decoration-indigo-300 underline-offset-4 hover:decoration-indigo-800" href={`${base}/paradox/${wing.id}`}>{wing.title} →</a></h2><p class="text-slate-700 mt-1">{wing.description}</p></div>
        </div>
        <div class="grid sm:grid-cols-2 gap-2 mt-5">
          {#each wing.items as item (item.id)}<a class="entry" href={`${base}/paradox/${wing.id}?case=${item.id}`}>{item.title}</a>{/each}
        </div>
      </section>
    {/each}
    <section class="rounded-2xl bg-amber-50 border border-amber-200 p-5"><h2 class="font-semibold text-amber-950">{$language==='sv'?'Undersök själva distinktionen':'Investigate the distinction itself'}</h2><p class="mt-2 text-slate-800">{$language==='sv'?'Experimenten från Ifrågasätt har flyttat till Distinktionslabbet.':'The experiments from Question have moved to the Distinction Lab.'}</p><a class="inline-block mt-3 underline text-amber-900" href={`${base}/distinction/experiments`}>{$language==='sv'?'Till experimenten':'Explore the experiments'} →</a></section>
    <p class="text-slate-700 text-sm text-center max-w-3xl mx-auto leading-relaxed">{t.notice}</p>
  </div>
</div>
<style>
  .symbol { display:grid;place-items:center;flex-shrink:0;width:3rem;height:3rem;border-radius:1rem;background:#eef2ff;color:#3730a3;font-size:1.8rem; }
  .wing:nth-of-type(2) .symbol {background:#ccfbf1;color:#115e59}
  .wing:nth-of-type(3) .symbol {background:#f3e8ff;color:#6b21a8}
  .entry {display:block;background:#f8fafc;color:#334155;border:1px solid #e2e8f0;border-radius:.65rem;padding:.65rem .85rem;text-decoration:none;}
  .entry:hover {background:#eef2ff;color:#312e81;border-color:#a5b4fc;}
  a:focus-visible {outline:3px solid #4f46e5;outline-offset:3px;}
</style>
