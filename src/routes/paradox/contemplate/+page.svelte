<script lang="ts">
 import { onMount } from 'svelte';
 import { base } from '$app/paths';
 import languageStore from '$lib/stores/languageStore';
 import data from '$lib/data/paradox-explorations.json';
 const { language }=languageStore;
 let caseId=data.en.contemplations[0].id;
 let steps:Record<string,number>=Object.fromEntries(data.en.contemplations.map(c=>[c.id,0]));
 let notes:Record<string,string>={};
 onMount(()=>{const id=new URLSearchParams(window.location.search).get('case');if(id && data.en.contemplations.some(c=>c.id===id))caseId=id;});
 $: t=data[$language];
 $: current=t.contemplations.find(c=>c.id===caseId)??t.contemplations[0];
 $: step=steps[caseId];
 $: exportText=[current.title,...current.steps.map((text,i)=>`${t.steps[i]}\n${text}`),t.reflection,notes[caseId]??''].join('\n\n');
 const related:Record<string,string>={being:'acceptance',self:'unity',attachment:'effort',love:'belonging',finite:'knowing',silence:'order'};
 function go(n:number){steps={...steps,[caseId]:Math.max(0,Math.min(5,n))};}
 function updateNote(value:string){notes={...notes,[caseId]:value};}
</script>
<svelte:head><title>{t.contemplate} | {t.title} | Spiralize</title></svelte:head>
<div class="min-h-screen bg-violet-50 text-slate-900 px-4 py-10 sm:py-14" style="color-scheme: light">
 <div class="max-w-4xl mx-auto space-y-6">
  <header class="rounded-3xl bg-gradient-to-br from-purple-100 to-white border border-purple-200 p-6 sm:p-9">
   <nav class="flex flex-wrap gap-4 text-sm font-medium text-purple-900" aria-label={t.bridge}><a class="underline" href={`${base}/paradox`}>{t.title}</a><a class="underline" href={`${base}/paradox/navigate`}>{t.navigate}</a><a class="underline" href={`${base}/paradox/interrelate`}>{t.interrelate}</a><a class="underline" href={`${base}/lab`}>{t.lab}</a><a class="underline" href={`${base}/distinction/experiments`}>{$language === 'sv' ? 'Distinktionsexperiment' : 'Distinction experiments'}</a>
      </nav>
   <h1 class="text-4xl font-bold text-purple-950 tracking-tight mt-6">{t.contemplate}</h1><p class="text-lg mt-3 text-purple-900">{t.conDesc}</p><p class="text-sm text-slate-700 mt-4">{t.gentle}</p>
  </header>
  <section class="panel"><h2 class="text-xl font-semibold">{t.choose}</h2><div class="grid sm:grid-cols-2 gap-2 mt-4">{#each t.contemplations as item (item.id)}<button type="button" class="choice" class:active={caseId===item.id} aria-pressed={caseId===item.id} on:click={()=>caseId=item.id}>{item.title}</button>{/each}</div></section>
  <section class="panel text-center">
   <svg class="w-48 h-28 mx-auto" viewBox="0 0 200 110" aria-hidden="true">{#each [0,1,2,3,4,5] as i}<ellipse cx="100" cy="55" rx="20" ry="48" transform={`rotate(${i*30} 100 55)`} fill="none" stroke={i%2?'#0f766e':'#7c3aed'} stroke-width="1.3" opacity=".65"/>{/each}<circle cx="100" cy="55" r="5" fill="#7c3aed"/></svg>
   <h2 class="text-3xl font-semibold text-purple-950 mt-2">{current.title}</h2>
   <div class="flex flex-wrap justify-center gap-2 mt-6" role="group" aria-label={t.contemplate}>{#each t.steps as label,i}<button type="button" class="step" class:active={step===i} aria-pressed={step===i} on:click={()=>go(i)}>{label}</button>{/each}</div>
   <div class="py-8 sm:px-8 min-h-[220px] flex flex-col justify-center" aria-live="polite"><p class="text-xs uppercase tracking-wider font-semibold text-purple-800">{step+1} / {t.steps.length} · {t.steps[step]}</p><p class="mt-5 text-xl leading-relaxed text-slate-800">{current.steps[step]}</p></div>
   <div class="flex items-center justify-between gap-3 border-t border-purple-100 pt-4"><button type="button" class="choice" disabled={step===0} on:click={()=>go(step-1)}>← {t.back}</button>{#if step<5}<button type="button" class="choice" on:click={()=>go(step+1)}>{t.next} →</button>{:else}<p class="text-sm italic text-purple-900">{t.complete}</p>{/if}</div>
  </section>
  <section class="panel space-y-4"><label class="block font-medium">{t.reflection}<textarea class="field mt-2" rows="4" value={notes[caseId]??''} on:input={e=>updateNote(e.currentTarget.value)}></textarea></label><details><summary class="font-medium text-purple-900 cursor-pointer">{t.export}</summary><textarea class="field mt-2" readonly aria-label={t.export} rows="12" value={exportText}></textarea></details><p class="text-sm text-slate-600">{t.privacy}</p><button type="button" class="choice" on:click={()=>updateNote('')}>{t.reset}</button></section>
  <div class="text-center text-sm"><a class="underline text-purple-900" href={`${base}/paradox/interrelate?case=${related[caseId]}`}>{t.bridge}: {t.interrelate} →</a><p class="mt-4 text-slate-700">{t.notice}</p></div>
 </div>
</div>
<style>
 .panel{background:#fff;border:1px solid #ddd6fe;border-radius:1.25rem;padding:clamp(1rem,3vw,1.75rem)}
 .choice,.step{background:#fff;color:#3b0764;border:1px solid #c4b5fd;border-radius:.65rem;padding:.65rem .85rem;text-align:left;font-weight:550}.step{font-size:.8rem;padding:.45rem .65rem}.choice:hover:not(:disabled),.step:hover{background:#f3e8ff}.choice.active,.step.active{background:#6b21a8;color:white;border-color:#6b21a8}.choice:disabled{opacity:.5;cursor:default}
 .field{display:block;width:100%;background:#fff;color:#0f172a;border:1px solid #a78bfa;border-radius:.65rem;padding:.7rem;resize:vertical}
 button:focus-visible,a:focus-visible,textarea:focus-visible,summary:focus-visible{outline:3px solid #7c3aed;outline-offset:3px}
</style>
