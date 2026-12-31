<script lang="ts">
 import { base } from '$app/paths';
 import languageStore from '$lib/stores/languageStore';
 import questions from '$lib/data/paradox-question.json';
 import parts from '$lib/data/parts-wholes.json';
 const { language } = languageStore;
 $: sv = $language==='sv';
 $: cards = sv ? [
 {id:'experiments',icon:'?',title:'Experiment',desc:'Undersök gränser, logik och identitet med fem vägledda experiment.'},
 {id:'canvas',icon:'◉',title:'Duken',desc:'Formulera egna begrepp, pröva exempel och jämför olika tolkningar.'},
 {id:'parts',icon:'◎',title:'Delar och helheter',desc:'Flytta systemgränsen och undersök vad som hamnar inom, utanför eller mellan olika helheter.'}
 ] : [
 {id:'experiments',icon:'?',title:'Experiments',desc:'Investigate boundaries, logic and identity through five guided experiments.'},
 {id:'canvas',icon:'◉',title:'Canvas',desc:'Define your own concepts, test examples and compare alternative framings.'},
 {id:'parts',icon:'◎',title:'Parts & Wholes',desc:'Move the system boundary and investigate what lies within, outside or between different wholes.'}
 ];
</script>
<svelte:head><title>{sv?'Distinktionslabbet':'Distinction Lab'} | Spiralize</title></svelte:head>
<div class="min-h-screen bg-slate-50 text-slate-900 px-4 py-10" style="color-scheme: light">
 <div class="max-w-4xl mx-auto space-y-6">
  <header class="rounded-3xl border border-amber-200 bg-gradient-to-br from-amber-50 to-teal-50 p-6 sm:p-10">
   <nav class="flex flex-wrap gap-4 text-sm font-medium text-indigo-800" aria-label={sv?'Relaterade sidor':'Related pages'}><a class="underline" href={`${base}/`}>Spiralize</a><a class="underline" href={`${base}/lab`}>{sv?'Perspektivlabbet':'Perspective Lab'}</a><a class="underline" href={`${base}/paradox`}>{sv?'Paradoxverkstaden':'Paradox Playground'}</a></nav>
   <svg class="w-40 h-28 mx-auto mt-6" viewBox="0 0 160 110" aria-hidden="true"><circle cx="80" cy="55" r="49" fill="none" stroke="#b45309" stroke-width="1.5"/><circle cx="59" cy="55" r="29" fill="#4338ca" fill-opacity=".12" stroke="#4338ca"/><circle cx="101" cy="55" r="29" fill="#0f766e" fill-opacity=".12" stroke="#0f766e"/><path d="M80 6 V104" stroke="#92400e" stroke-dasharray="3 4"/></svg>
   <h1 class="text-center text-4xl font-bold text-amber-950">{sv?'Distinktionslabbet':'Distinction Lab'}</h1><p class="text-center text-xl mt-3 text-slate-800">{sv?'Hur blir ett till många? Hur blir många till ett?':'How does one become many? How do many become one?'}</p><p class="max-w-2xl mx-auto text-center mt-4">{sv?'Utforska hur vi drar gränser, skapar begrepp och förstår världen. Tre sätt att undersöka, utan en given slutsats.':'Explore how we draw boundaries, form concepts and understand the world. Three ways to inquire, without a predetermined conclusion.'}</p>
  </header>
  {#each cards as card}
   <section class="rounded-2xl border border-slate-300 bg-white p-5 sm:p-7">
    <div class="flex gap-4 items-start"><span class="rounded-xl bg-amber-100 text-amber-900 text-3xl w-12 h-12 grid place-items-center shrink-0" aria-hidden="true">{card.icon}</span><div><h2 class="text-2xl font-semibold text-amber-950"><a class="underline" href={`${base}/distinction/${card.id}`}>{card.title} →</a></h2><p class="mt-2">{card.desc}</p></div></div>
    {#if card.id==='experiments' || card.id==='parts'}<div class="grid sm:grid-cols-2 gap-2 mt-4">{#each (card.id==='experiments'?questions[$language].cases:parts[$language].cases) as item}<a class="rounded-lg bg-slate-50 border border-slate-200 p-3 text-indigo-900 underline" href={`${base}/distinction/${card.id}?case=${item.id}`}>{item.title}</a>{/each}</div>{/if}
   </section>
  {/each}
  <p class="text-center text-sm text-slate-700">{sv?'En användbar gräns är inte nödvändigtvis den enda möjliga.':'A useful boundary is not necessarily the only possible one.'}</p>
 </div>
</div>
