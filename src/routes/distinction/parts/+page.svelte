<script lang="ts">
 import { onMount } from 'svelte';
 import { base } from '$app/paths';
 import languageStore from '$lib/stores/languageStore';
 import data from '$lib/data/parts-wholes.json';
 const { language } = languageStore;
 let caseId='tree', frameId='leaf', compareId='none', custom:string[]=[], notes:Record<string,string>={};
 $: t=data[$language];
 $: current=t.cases.find(c=>c.id===caseId)??t.cases[0];
 $: frame=current.frames.find(f=>f.id===frameId)??current.frames[0];
 $: members=frameId==='custom'?custom:frame.members;
 $: comparison=current.frames.find(f=>f.id===compareId);
 $: other=comparison?.members??[];
 $: connections=current.edges.map(e=>({...e,from:current.nodes.find(n=>n.id===e.a)!,to:current.nodes.find(n=>n.id===e.b)!,kind:members.includes(e.a)&&members.includes(e.b)?'inside':members.includes(e.a)||members.includes(e.b)?'cross':'outside'}));
 const kinds=['inside','cross','outside'] as const;
 const regions=['both','onlyA','onlyB','neither'] as const;
 $: groups=current.nodes.map(n=>({...n,region:members.includes(n.id)?(other.includes(n.id)?'both':'onlyA'):(other.includes(n.id)?'onlyB':'neither')}));
 $: reflection=[current.title,`${t.selected}: ${frameId==='custom'?t.custom:frame.title}`,current.nodes.filter(n=>members.includes(n.id)).map(n=>n.label).join(', '),`${t.compared}: ${comparison?.title??t.none}`,...kinds.map(k=>`${t[k]}: ${connections.filter(e=>e.kind===k).map(e=>`${e.from.label} — ${e.to.label} (${e.label})`).join('; ')}`),current.prompt,notes[caseId]??''].join('\n\n');
 function start(id:string){const c=data.en.cases.find(c=>c.id===id);if(!c)return;caseId=id;frameId=c.frames[0].id;compareId='none';custom=[];}
 function chooseFrame(id:string){if(id==='custom'&&frameId!=='custom')custom=[...members];frameId=id;}
 function toggle(id:string){custom=custom.includes(id)?custom.filter(n=>n!==id):[...custom,id];}
 onMount(()=>{const id=new URLSearchParams(window.location.search).get('case');if(id)start(id);});
</script>
<svelte:head><title>{t.title} | Distinction Lab | Spiralize</title></svelte:head>
<div class="min-h-screen bg-slate-50 text-slate-900 px-4 py-10" style="color-scheme:light">
 <div class="max-w-4xl mx-auto space-y-6">
  <header class="panel hero"><nav class="flex flex-wrap gap-4 text-sm font-medium text-amber-900" aria-label={$language==='sv'?'Relaterade sidor':'Related pages'}><a href={`${base}/distinction`}>{$language==='sv'?'Distinktionslabbet':'Distinction Lab'}</a><a href={`${base}/distinction/experiments`}>{$language==='sv'?'Experiment':'Experiments'}</a><a href={`${base}/distinction/canvas`}>{$language==='sv'?'Duken':'Canvas'}</a><a href={`${base}/paradox`}>{$language==='sv'?'Paradoxverkstaden':'Paradox Playground'}</a><a href={`${base}/lab`}>{$language==='sv'?'Perspektivlabbet':'Perspective Lab'}</a></nav><h1 class="text-4xl font-bold mt-6 text-amber-950">{t.title}</h1><p class="text-xl mt-3">{t.subtitle}</p><p class="mt-4">{t.intro}</p></header>
  <section class="panel space-y-4"><h2 class="text-xl font-semibold">{t.choose}</h2><div class="flex flex-wrap gap-2">{#each t.cases as c}<button class="choice" class:active={caseId===c.id} aria-pressed={caseId===c.id} on:click={()=>{if(caseId!==c.id)start(c.id)}}>{c.title}</button>{/each}</div><h2 class="text-2xl font-bold">{current.title}</h2><p>{current.intro}</p></section>
  <section class="panel space-y-4"><div class="grid sm:grid-cols-2 gap-4"><label class="font-medium">{t.frame}<select class="field mt-2" value={frameId} on:change={e=>chooseFrame(e.currentTarget.value)}>{#each current.frames as f}<option value={f.id}>{f.title}</option>{/each}<option value="custom">{t.custom}</option></select></label><label class="font-medium">{t.compare}<select class="field mt-2" bind:value={compareId}><option value="none">{t.none}</option>{#each current.frames as f}<option value={f.id}>{f.title}</option>{/each}</select></label></div>
   {#if frameId==='custom'}<p>{t.customHint}</p><fieldset class="flex flex-wrap gap-3"><legend class="font-semibold mb-2">{t.members}</legend>{#each current.nodes as n}<label class="flex items-center gap-2"><input type="checkbox" checked={custom.includes(n.id)} on:change={()=>toggle(n.id)}/>{n.label}</label>{/each}</fieldset>{:else}<p>{frame.desc}</p>{/if}
   {#if comparison}<p class="text-sm text-amber-900">{comparison.desc}</p>{/if}
   <svg viewBox="0 0 350 230" class="w-full max-w-2xl mx-auto" role="img" aria-label={t.legend}>
    {#each connections as e}<line x1={e.from.x} y1={e.from.y} x2={e.to.x} y2={e.to.y} stroke={e.kind==='inside'?'#0f766e':e.kind==='cross'?'#b45309':'#94a3b8'} stroke-width={e.kind==='outside'?1.5:2.5} stroke-dasharray={e.kind==='cross'?'5 4':'none'}/>{/each}
    {#each current.nodes as n}{#if comparison&&other.includes(n.id)}<rect x={n.x-40} y={n.y-22} width="80" height="44" rx="10" stroke="#b45309" stroke-dasharray="4 3" stroke-width="1.7" fill="none"/>{/if}<rect x={n.x-35} y={n.y-17} width="70" height="34" rx="8" fill={members.includes(n.id)?'#ccfbf1':'#f8fafc'} stroke={members.includes(n.id)?'#0f766e':'#94a3b8'} stroke-width={members.includes(n.id)?2.2:1}/><text x={n.x} y={n.y+3.5} text-anchor="middle" font-size="9.5" fill="#0f172a">{n.label}</text>{/each}
   </svg><p class="text-sm text-slate-700">{t.legend}</p><p class="text-sm text-slate-700">{t.fixed}</p>
   {#if comparison}<h3 class="font-semibold">{t.compareHint}</h3><div class="grid sm:grid-cols-2 gap-2">{#each regions as r}<div class="rounded-lg bg-slate-100 p-3"><strong>{t[r]}</strong><p>{groups.filter(n=>n.region===r).map(n=>n.label).join(', ')||'—'}</p></div>{/each}</div>{/if}
  </section>
  <section class="panel space-y-3" aria-live="polite"><h2 class="text-2xl font-semibold">{t.connections}</h2>{#each kinds as k}<div class="rounded-lg border border-slate-300 p-4"><h3 class="font-semibold">{t[k]} · {connections.filter(e=>e.kind===k).length}</h3>{#each connections.filter(e=>e.kind===k) as e}<p class="mt-1 text-sm">{e.from.label} — {e.to.label} · {e.label}</p>{:else}<p class="mt-1 text-sm">{t.empty}</p>{/each}</div>{/each}</section>
  <section class="panel space-y-4"><h2 class="text-2xl font-semibold">{t.question}</h2><p>{current.prompt}</p><label class="block font-medium">{t.notes}<textarea class="field mt-2" rows="4" value={notes[caseId]??''} on:input={e=>notes={...notes,[caseId]:e.currentTarget.value}}></textarea></label><p class="text-sm text-slate-700">{t.privacy}</p><details><summary class="cursor-pointer font-semibold text-amber-900">{t.export}</summary><textarea readonly class="field mt-2" rows="10" aria-label={t.export} value={reflection}></textarea></details><button class="choice" on:click={()=>{start(caseId);notes={...notes,[caseId]:''}}}>{t.reset}</button></section>
 </div>
</div>
<style>
 .panel{background:#fff;border:1px solid #cbd5e1;border-radius:1.25rem;padding:clamp(1rem,4vw,2rem);overflow-wrap:anywhere}.hero{background:linear-gradient(120deg,#fffbeb,#f0fdfa)}a{text-decoration:underline}.choice,.field{background:white;color:#0f172a;border:1px solid #94a3b8;border-radius:.65rem;padding:.65rem .8rem;max-width:100%}.field{display:block;width:100%}.choice.active{background:#92400e;color:white;border-color:#92400e}button:focus-visible,a:focus-visible,select:focus-visible,input:focus-visible,textarea:focus-visible,summary:focus-visible{outline:3px solid #4338ca;outline-offset:3px}
</style>
