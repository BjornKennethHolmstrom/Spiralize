<script lang="ts">
  import { onMount } from 'svelte';
  import { base } from '$app/paths';
  import languageStore from '$lib/stores/languageStore';
  import data from '$lib/data/paradox-explorations.json';
  const { language } = languageStore;
  type Mode = 'enable' | 'undermine' | 'emerge';
  let caseId = data.en.relations[0].id;
  let modes: Record<string,Mode> = Object.fromEntries(data.en.relations.map(c=>[c.id,'enable' as Mode]));
  let notes: Record<string,string> = {};
  onMount(()=>{ const id=new URLSearchParams(window.location.search).get('case'); if(id && data.en.relations.some(c=>c.id===id)) caseId=id; });
  $: t=data[$language];
  $: current=t.relations.find(c=>c.id===caseId) ?? t.relations[0];
  $: mode=modes[caseId];
  $: modesList=[{id:'enable' as Mode,label:t.enable},{id:'undermine' as Mode,label:t.undermine},{id:'emerge' as Mode,label:t.emerge}];
  $: exportText=[current.title,t.enable,current.ab,current.ba,t.undermine,current.lossA,current.lossB,t.emerge,current.emergence,t.limit,current.limitText,t.question,current.prompt,t.reflection,notes[caseId] ?? ''].join('\n\n');
  const contemplationLinks: Record<string,string>={belonging:'self',acceptance:'being',unity:'self',knowing:'finite',effort:'attachment',order:'silence'};
  function updateNote(value:string){notes={...notes,[caseId]:value};}
</script>
<svelte:head><title>{t.interrelate} | {t.title} | Spiralize</title></svelte:head>
<div class="bg-slate-50 text-slate-900 min-h-screen px-4 py-10 sm:py-14" style="color-scheme: light">
 <div class="max-w-4xl mx-auto space-y-6">
  <header class="bg-gradient-to-br from-teal-50 to-indigo-50 border border-teal-200 rounded-3xl p-6 sm:p-9">
   <nav class="flex flex-wrap gap-4 text-sm font-medium text-teal-900" aria-label={t.bridge}><a class="underline" href={`${base}/paradox`}>{t.title}</a><a class="underline" href={`${base}/paradox/navigate?case=${caseId}`}>{t.navigate}</a><a class="underline" href={`${base}/paradox/contemplate`}>{t.contemplate}</a><a class="underline" href={`${base}/lab`}>{t.lab}</a><a class="underline" href={`${base}/distinction/experiments`}>{$language === 'sv' ? 'Distinktionsexperiment' : 'Distinction experiments'}</a>
      </nav>
   <h1 class="text-4xl font-bold tracking-tight text-teal-950 mt-6">{t.interrelate}</h1><p class="mt-3 text-lg text-teal-900">{t.relDesc}</p><p class="text-sm mt-4 text-slate-700">{t.notice}</p>
  </header>
  <section class="panel">
   <h2 class="text-xl font-semibold">{t.choose}</h2>
   <div class="grid sm:grid-cols-2 gap-2 mt-4">{#each t.relations as item (item.id)}<button type="button" class="choice" class:active={item.id===caseId} aria-pressed={item.id===caseId} on:click={()=>caseId=item.id}>{item.title}</button>{/each}</div>
  </section>
  <section class="panel" aria-label={current.title}>
   <h2 class="text-2xl font-semibold text-teal-950">{current.title}</h2>
   <div class="flex flex-wrap gap-2 mt-4" role="group" aria-label={t.mode}>{#each modesList as item}<button type="button" class="choice" class:active={mode===item.id} aria-pressed={mode===item.id} on:click={()=>modes={...modes,[caseId]:item.id}}>{item.label}</button>{/each}</div>
   <svg class="mx-auto w-full max-w-lg mt-4" viewBox="0 0 360 190" aria-hidden="true">
     <circle cx="91" cy="89" r="61" fill="#e0e7ff" stroke="#6366f1" stroke-width="1.7"/><circle cx="269" cy="89" r="61" fill="#ccfbf1" stroke="#0f766e" stroke-width="1.7"/>
     {#if mode==='enable'}<path d="M127 39 Q180 -1 233 39 M221 36 L233 39 L229 27" stroke="#4338ca" stroke-width="2.5" fill="none"/><path d="M233 139 Q180 179 127 139 M139 142 L127 139 L131 151" stroke="#0f766e" stroke-width="2.5" fill="none"/>
     {:else if mode==='undermine'}<path d="M154 75 L166 86 L176 72 L186 106 L195 91 L206 102" stroke="#b45309" stroke-width="2.5" fill="none"/><path d="M154 116 H206" stroke="#b45309" stroke-dasharray="3 4" stroke-width="1.5"/>
     {:else}<path d="M91 150 Q91 176 164 174 M269 150 Q269 176 196 174" fill="none" stroke="#7c3aed" stroke-width="1.5"/><circle cx="180" cy="174" r="13" fill="#ede9fe" stroke="#7c3aed" stroke-width="2"/><circle cx="180" cy="174" r="4" fill="#7c3aed"/>{/if}
     <text x="91" y="94" text-anchor="middle" font-size="11" font-weight="600" fill="#312e81">{current.poles[0]}</text><text x="269" y="94" text-anchor="middle" font-size="11" font-weight="600" fill="#134e4a">{current.poles[1]}</text>
   </svg>
   <div class="space-y-3 mt-4" aria-live="polite">
    {#if mode==='enable' || mode==='undermine'}
     <div class="rounded-xl bg-indigo-50 border border-indigo-200 p-4"><h3 class="font-semibold text-indigo-950">{current.poles[0]} → {current.poles[1]}</h3><p class="text-slate-800 mt-1">{mode==='enable'?current.ab:current.lossA}</p></div>
     <div class="rounded-xl bg-teal-50 border border-teal-200 p-4"><h3 class="font-semibold text-teal-950">{current.poles[1]} → {current.poles[0]}</h3><p class="text-slate-800 mt-1">{mode==='enable'?current.ba:current.lossB}</p></div>
    {:else}<div class="rounded-xl bg-purple-50 border border-purple-200 p-4"><h3 class="font-semibold text-purple-950">{t.emerge}</h3><p class="text-slate-800 mt-1">{current.emergence}</p></div>{/if}
   </div>
   <div class="rounded-xl bg-amber-50 border border-amber-200 p-4 mt-4"><h3 class="font-semibold text-amber-950">{t.limit}</h3><p class="text-amber-950 mt-1">{current.limitText}</p></div>
   <p class="mt-5 text-sm font-medium text-teal-900">{t.question}</p><p class="text-xl text-slate-800 mt-1 italic">{current.prompt}</p>
   <div class="flex flex-wrap gap-4 mt-5 text-sm text-indigo-800"><a class="underline" href={`${base}/paradox/navigate?case=${caseId}`}>{t.practical} →</a>{#if contemplationLinks[caseId]}<a class="underline" href={`${base}/paradox/contemplate?case=${contemplationLinks[caseId]}`}>{t.contemplate} →</a>{/if}</div>
  </section>
  <section class="panel space-y-4"><label class="block font-medium">{t.reflection}<textarea class="field mt-2" rows="4" value={notes[caseId]??''} on:input={e=>updateNote(e.currentTarget.value)}></textarea></label><details><summary class="font-medium text-teal-900 cursor-pointer">{t.export}</summary><textarea class="field mt-2" readonly aria-label={t.export} rows="12" value={exportText}></textarea></details><p class="text-sm text-slate-600">{t.privacy}</p><button class="choice" type="button" on:click={()=>updateNote('')}>{t.reset}</button></section>
 </div>
</div>
<style>
 .panel{background:#fff;border:1px solid #cbd5e1;border-radius:1rem;padding:clamp(1rem,3vw,1.75rem)}
 .choice{background:#fff;color:#1e293b;border:1px solid #94a3b8;padding:.65rem .85rem;border-radius:.65rem;text-align:left;font-weight:550}
 .choice:hover{background:#f0fdfa;border-color:#0f766e}.choice.active{background:#115e59;border-color:#115e59;color:#fff}
 .field{display:block;width:100%;background:#fff;color:#0f172a;border:1px solid #94a3b8;border-radius:.65rem;padding:.7rem;resize:vertical}
 a:focus-visible,button:focus-visible,textarea:focus-visible,summary:focus-visible{outline:3px solid #0f766e;outline-offset:3px}
</style>
