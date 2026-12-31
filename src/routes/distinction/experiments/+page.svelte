<script lang="ts">
  import { onMount } from 'svelte';
  import { base } from '$app/paths';
  import languageStore from '$lib/stores/languageStore';
  import data from '$lib/data/paradox-question.json';
  const { language } = languageStore;
  let caseId = 'boundary';
  let boundary = 50, categories = true, autonomy = 50, responsibility = 50, two = false;
  let grains = 1, classifications: Record<number, number> = {};
  let planks = 0, rebuilt = false, identity = -1;
  let truth: boolean | null = null, history: boolean[] = [];
  let notes: Record<string, string> = {};
  const points = Array.from({length:21}, (_,i)=>i*5);
  const pieces = Array.from({length:12}, (_,i)=>i);
  onMount(()=> { const id = new URLSearchParams(window.location.search).get('case'); if(id && data.en.cases.some(c=>c.id===id)) caseId=id; });
  $: t = data[$language];
  $: current = t.cases.find(c=>c.id===caseId) ?? t.cases[0];
  $: effectiveResponsibility = two ? responsibility : 100-autonomy;
  $: recorded = Object.entries(classifications).sort((a,b)=>Number(a[0])-Number(b[0]));
  $: labels = [t.notHeap,t.heap,t.unsure];
  $: details = caseId==='boundary' ? `${t.threshold}: ${boundary}; ${categories?t.category:t.continuum}` : caseId==='dichotomy' ? `${two?t.two:t.one}; ${t.x}: ${autonomy}; ${t.y}: ${effectiveResponsibility}` : caseId==='heap' ? recorded.map(([n,v])=>`${n}: ${labels[v]}`).join('\n') : caseId==='ship' ? `${t.planks}: ${planks}/12; ${rebuilt?t.shipB:''}\n${identity>=0?t.identityOptions[identity]:''}` : history.map(v=>v?t.true:t.false).join(' → ');
  $: reflection = [current.title,current.intro,details,current.insight,current.prompt,notes[caseId]??''].join('\n\n');
  function changePlanks(n:number){planks=n; if(n<12){rebuilt=false;identity=-1;}}
  function start(v:boolean){truth=v; history=[v];}
  function follow(){if(truth!==null){truth=!truth;history=[...history,truth].slice(-12);}}
  function reset(){if(caseId==='boundary'){boundary=50;categories=true;}else if(caseId==='dichotomy'){autonomy=50;responsibility=50;two=false;}else if(caseId==='heap'){grains=1;classifications={};}else if(caseId==='ship'){planks=0;rebuilt=false;identity=-1;}else{truth=null;history=[];}notes={...notes,[caseId]:''};}
</script>
<svelte:head><title>{t.title} | Distinction Lab | Spiralize</title></svelte:head>
<div class="min-h-screen bg-amber-50 text-slate-900 px-4 py-10 sm:py-14" style="color-scheme: light">
 <div class="max-w-4xl mx-auto space-y-6">
  <header class="rounded-3xl bg-gradient-to-br from-amber-100 to-white border border-amber-200 p-6 sm:p-9">
   <nav aria-label={$language==='sv'?'Relaterade sidor':'Related pages'} class="flex flex-wrap gap-x-4 gap-y-2 text-sm font-medium text-amber-900"><a class="underline" href={`${base}/distinction`}>{$language==='sv'?'Distinktionslabbet':'Distinction Lab'}</a><a class="underline" href={`${base}/distinction/canvas`}>{$language==='sv'?'Duken':'Canvas'}</a><a class="underline" href={`${base}/distinction/parts`}>{$language==='sv'?'Delar och helheter':'Parts & Wholes'}</a><a class="underline" href={`${base}/paradox`}>{$language==='sv'?'Paradoxverkstaden':'Paradox Playground'}</a><a class="underline" href={`${base}/lab`}>{$language==='sv'?'Perspektivlabbet':'Perspective Lab'}</a></nav>
   <h1 class="text-4xl font-bold tracking-tight mt-6 text-amber-950">{t.title}</h1><p class="text-xl mt-3 text-slate-800">{t.desc}</p>
  </header>
  <section class="panel"><h2 class="text-xl font-semibold">{t.choose}</h2><div class="grid sm:grid-cols-2 gap-2 mt-4">{#each t.cases as item (item.id)}<button type="button" class="choice" class:active={caseId===item.id} aria-pressed={caseId===item.id} on:click={()=>caseId=item.id}><span class="block font-semibold">{item.title}</span><span class="block text-xs mt-1">{item.kind}</span></button>{/each}</div></section>
  <section class="panel space-y-5" aria-label={current.title}>
   <p class="text-sm font-semibold text-amber-900">{current.kind}</p><h2 class="text-3xl font-bold text-slate-950">{current.title}</h2><p class="leading-relaxed">{current.intro}</p>
   {#if caseId==='boundary'}
    <div class="flex flex-wrap gap-2"><button type="button" class="choice" class:active={categories} aria-pressed={categories} on:click={()=>categories=true}>{t.category}</button><button type="button" class="choice" class:active={!categories} aria-pressed={!categories} on:click={()=>categories=false}>{t.continuum}</button></div>
    <svg viewBox="0 0 360 110" class="w-full" role="img" aria-label={categories?t.same:t.continuous}>
     {#each points as n}<circle cx={20+n*3.2} cy="47" r="6" fill={categories?(n<boundary?'#4338ca':'#0f766e'):`rgb(${67-Math.round(n*.52)},${56+Math.round(n*.62)},${202-Math.round(n*.92)})`}/>{/each}
     {#if categories}<line x1={20+boundary*3.2} x2={20+boundary*3.2} y1="12" y2="80" stroke="#92400e" stroke-dasharray="4 3" stroke-width="2"/><text x={20+boundary*3.2} y="10" text-anchor="middle" font-size="10" fill="#78350f">{boundary}</text>{/if}
     <path d="M20 74 H340" stroke="#94a3b8"/><text x="20" y="96" font-size="11" fill="#334155">0</text><text x="340" y="96" text-anchor="end" font-size="11" fill="#334155">100</text>
    </svg>
    {#if categories}<label class="block font-medium">{t.threshold}: {boundary}<input class="range" type="range" min="0" max="100" step="5" bind:value={boundary}/></label><p aria-live="polite">{t.low}: {points.filter(n=>n<boundary).length} · {t.high}: {points.filter(n=>n>=boundary).length}</p>{/if}<p>{categories?t.same:t.continuous}</p>
   {:else if caseId==='dichotomy'}
    <div class="flex gap-2 flex-wrap"><button type="button" class="choice" class:active={!two} aria-pressed={!two} on:click={()=>two=false}>{t.one}</button><button type="button" class="choice" class:active={two} aria-pressed={two} on:click={()=>two=true}>{t.two}</button></div>
    <svg viewBox="0 0 320 220" class="w-full max-w-lg mx-auto" role="img" aria-label={`${t.x}: ${autonomy}; ${t.y}: ${effectiveResponsibility}`}>
      <rect x="45" y="15" width="250" height="165" fill="#f8fafc" stroke="#94a3b8"/>{#each [25,50,75] as n}<path d={`M${45+n*2.5} 15 V180 M45 ${180-n*1.65} H295`} stroke="#e2e8f0"/>{/each}
      {#if !two}<path d="M45 15 L295 180" stroke="#92400e" stroke-width="2" stroke-dasharray="5 4"/>{/if}
      <circle cx={45+autonomy*2.5} cy={180-effectiveResponsibility*1.65} r="7" fill="#4338ca" stroke="white" stroke-width="2"/>
      <text x="170" y="207" text-anchor="middle" font-size="11" fill="#334155">{t.x} →</text><text transform="translate(17 98) rotate(-90)" text-anchor="middle" font-size="11" fill="#334155">{t.y} →</text>
    </svg>
    <label class="block font-medium">{t.x}: {autonomy}<input class="range" type="range" min="0" max="100" bind:value={autonomy}/></label>
    <label class="block font-medium">{t.y}: {effectiveResponsibility}<input class="range" type="range" min="0" max="100" value={effectiveResponsibility} disabled={!two} on:input={e=>responsibility=Number(e.currentTarget.value)}/></label><p>{two?t.twoInfo:t.oneInfo}</p>
   {:else if caseId==='heap'}
    <label class="block font-medium">{t.grains}: <input class="field w-32 inline-block" type="number" min="1" max="1000000" step="1" value={grains} on:change={e=>{grains=Math.min(1000000,Math.max(1,Math.round(Number(e.currentTarget.value)||1))); e.currentTarget.value=String(grains);}}/></label>
    <div class="flex flex-wrap gap-2">{#each [1,10,100,1000,1000000] as n}<button type="button" class="choice" on:click={()=>grains=n}>{n.toLocaleString($language)}</button>{/each}<button type="button" class="choice" disabled={grains<=1} on:click={()=>grains--}>−1</button><button type="button" class="choice" disabled={grains>=1000000} on:click={()=>grains++}>+1</button></div>
    <svg viewBox="0 0 320 100" class="w-full max-w-lg mx-auto" aria-hidden="true"><path d="M15 90 H305" stroke="#94a3b8"/>{#each Array.from({length:Math.min(grains,120)},(_,i)=>i) as i}<circle cx={160+((i%20)-9.5)*12*(1-Math.floor(i/20)*.12)} cy={85-Math.floor(i/20)*12} r="4" fill="#b45309" opacity=".8"/>{/each}</svg>
    <p class="text-sm text-slate-600">{$language==='sv'?'Illustration, inte skalenlig.':'Illustration, not to scale.'}</p><p class="font-medium">{t.verdict}</p><div class="flex flex-wrap gap-2">{#each labels as label,i}<button type="button" class="choice" class:active={classifications[grains]===i} aria-pressed={classifications[grains]===i} on:click={()=>classifications={...classifications,[grains]:i}}>{label}</button>{/each}</div>
    <div class="rounded-xl border border-slate-200 bg-slate-50 p-4"><h3 class="font-semibold">{t.previous}</h3>{#if recorded.length}<ul class="mt-2 space-y-1">{#each recorded as [n,v]}<li>{n}: {labels[v]}</li>{/each}</ul><button type="button" class="choice mt-3" on:click={()=>classifications={}}>{t.clear}</button>{:else}<p class="mt-2">{t.none}</p>{/if}</div>
   {:else if caseId==='ship'}
    <label class="block font-medium">{t.planks}: {planks} / 12<input class="range" type="range" min="0" max="12" step="1" value={planks} on:input={e=>changePlanks(Number(e.currentTarget.value))}/></label>
    <div class="grid gap-4 sm:grid-cols-2">{#each [false,true] as second}<div class="rounded-xl bg-slate-50 p-3 border border-slate-200"><p class="font-semibold text-sm">{second?t.shipB:t.shipA}</p><svg viewBox="0 0 180 95" class="w-full" aria-hidden="true"><path d="M12 20 H168 L150 80 H30Z" fill="#e2e8f0" stroke="#64748b"/>{#each pieces as i}{#if !second||rebuilt}<rect x={31+(i%6)*20} y={26+Math.floor(i/6)*22} width="18" height="20" rx="2" fill={second||i>=planks?'#b45309':'#0f766e'}/>{/if}{/each}</svg></div>{/each}</div>
    <p class="text-sm"><span class="legend" style="background:#b45309"></span> {t.original} &nbsp; <span class="legend" style="background:#0f766e"></span> {t.replacement}</p>
    <label class="flex gap-2 items-center"><input type="checkbox" checked={rebuilt} disabled={planks!==12} on:change={e=>{rebuilt=e.currentTarget.checked;identity=-1;}}/>{t.reassemble}</label><p class="text-sm text-slate-600">{t.shipHint}</p>
    {#if rebuilt}<p class="font-medium">{t.identity}</p><div class="flex flex-wrap gap-2">{#each t.identityOptions as item,i}<button class="choice" type="button" class:active={identity===i} aria-pressed={identity===i} on:click={()=>identity=i}>{item}</button>{/each}</div>{/if}
   {:else}
    <blockquote class="text-2xl font-medium text-center bg-amber-50 rounded-xl border border-amber-200 p-6">{t.liar}</blockquote><p class="font-medium">{t.assume}</p><div class="flex flex-wrap gap-2"><button type="button" class="choice" on:click={()=>start(true)}>{t.true}</button><button type="button" class="choice" on:click={()=>start(false)}>{t.false}</button></div>
    <div aria-live="polite" class="rounded-xl bg-slate-100 p-4 space-y-3">{#if truth!==null}<p class="font-semibold">{history.map(v=>v?t.true:t.false).join(' → ')}</p><p>{truth?t.liarTrue:t.liarFalse}</p>{#if history.length>2}<p>{t.liarLoop}</p>{/if}{:else}<p>{t.liarStart}</p>{/if}</div><button type="button" class="choice" disabled={truth===null} on:click={follow}>{t.follow} →</button>
   {/if}
   <div class="rounded-xl bg-indigo-50 border border-indigo-200 p-4"><h3 class="font-semibold text-indigo-950">{t.insight}</h3><p class="mt-2 leading-relaxed">{current.insight}</p></div>
   <h3 class="font-semibold text-amber-950">{t.prompt}</h3><p class="italic text-lg">{current.prompt}</p>
   {#if current.source}<p class="text-sm">{t.read}: <a class="underline text-indigo-800" href={current.source}>{t.sourceLabel}</a></p>{/if}
   {#if caseId==='boundary'||caseId==='dichotomy'}<a class="underline text-indigo-800" href={`${base}/paradox/interrelate?case=unity`}>{t.related} →</a>{/if}
  </section>
  <section class="panel space-y-4"><label class="block font-medium">{t.reflection}<textarea class="field mt-2" rows="4" value={notes[caseId]??''} on:input={e=>notes={...notes,[caseId]:e.currentTarget.value}}></textarea></label><details><summary class="font-medium text-amber-950 cursor-pointer">{t.copy}</summary><textarea class="field mt-2" rows="12" readonly aria-label={t.copy} value={reflection}></textarea></details><p class="text-sm text-slate-600">{t.privacy}</p><button type="button" class="choice" on:click={reset}>{t.reset}</button></section>
 </div>
</div>
<style>
 .panel{background:#fff;border:1px solid #cbd5e1;border-radius:1.25rem;padding:clamp(1rem,3vw,1.75rem)}
 .choice{background:#fff;color:#334155;border:1px solid #94a3b8;border-radius:.65rem;padding:.65rem .85rem;text-align:left;font-weight:500}.choice:hover:not(:disabled){background:#fffbeb;border-color:#b45309}.choice.active{background:#92400e;color:#fff;border-color:#92400e}.choice:disabled{opacity:.5;cursor:default}
 .field{background:#fff;color:#0f172a;border:1px solid #94a3b8;border-radius:.65rem;padding:.7rem;max-width:100%}textarea.field{display:block;width:100%;resize:vertical}
 .range{display:block;width:100%;margin-top:.6rem;accent-color:#92400e}.legend{display:inline-block;width:.8rem;height:.8rem;border-radius:2px}
 button:focus-visible,a:focus-visible,input:focus-visible,textarea:focus-visible,summary:focus-visible{outline:3px solid #92400e;outline-offset:3px}
</style>
