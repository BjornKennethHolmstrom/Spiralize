<script lang="ts">
  import { onMount } from 'svelte';
  import { base } from '$app/paths';
  import languageStore from '$lib/stores/languageStore';
  import data from '$lib/data/paradox-playground.json';

  const { language } = languageStore;
  type Draft = { context: number; first: number; second: number; response: string; residual: string; evidence: string };
  const initial = (): Draft => ({ context: 0, first: 0, second: 1, response: '', residual: '', evidence: '' });
  let drafts: Record<string, Draft> = Object.fromEntries(data.en.cases.map(c => [c.id, initial()]));
  let caseId = data.en.cases[0].id;
  onMount(() => { const requested = new URLSearchParams(window.location.search).get('case'); if (requested && Object.prototype.hasOwnProperty.call(drafts, requested)) caseId = requested; });
  $: t = data[$language];
  $: current = t.cases.find(c => c.id === caseId) ?? t.cases[0];
  $: draft = drafts[caseId];
  $: context = current.contexts[draft.context];
  $: compared = [current.approaches[draft.first], current.approaches[draft.second]];
  $: reflection = [t.title, current.title, current.situation, `${t.context}: ${context.title}\n${context.description}`,
    ...compared.map((a, i) => `${i === 0 ? t.approachA : t.approachB}: ${a.name}\n${t.gain}: ${a.outcomes[draft.context].gain}\n${t.cost}: ${a.outcomes[draft.context].cost}\n${t.test}: ${a.outcomes[draft.context].test}`),
    `${t.response}\n${draft.response}`, `${t.residual}\n${draft.residual}`, `${t.evidence}\n${draft.evidence}`].join('\n\n');
  function update(patch: Partial<Draft>) {
    drafts = { ...drafts, [caseId]: { ...drafts[caseId], ...patch } };
  }
</script>

<svelte:head><title>{t.title} | Spiralize</title></svelte:head>
<div class="playground min-h-screen bg-slate-50 text-slate-900 px-4 py-10 sm:py-14">
  <div class="max-w-5xl mx-auto space-y-8">
    <header class="hero rounded-3xl border border-indigo-200 p-6 sm:p-10 overflow-hidden">
      <nav aria-label="Spiralize" class="flex flex-wrap gap-x-4 gap-y-2 text-sm font-medium text-indigo-800">
        <a href={`${base}/paradox`} class="underline hover:text-indigo-950">{t.title}</a>
        <!-- This optional sibling link assumes Perspective Lab v0.1 is installed. -->
        <a href={`${base}/lab`} class="underline hover:text-indigo-950">{t.lab}</a>
      <a class="underline" href={`${base}/paradox/interrelate?case=${caseId}`}>{$language === 'sv' ? 'Samspel' : 'Interrelate'}</a><a class="underline" href={`${base}/paradox/contemplate`}>{$language === 'sv' ? 'Kontemplera' : 'Contemplate'}</a><a class="underline" href={`${base}/distinction/experiments`}>{$language === 'sv' ? 'Distinktionsexperiment' : 'Distinction experiments'}</a>
      </nav>
      <div class="flex flex-col-reverse sm:flex-row sm:items-center gap-6 mt-6">
        <div class="flex-1">
          <h1 class="text-4xl sm:text-5xl font-bold tracking-tight text-indigo-950">{$language === 'sv' ? 'Navigera' : 'Navigate'}</h1>
          <p class="text-xl text-indigo-800 mt-3">{t.subtitle}</p>
          <p class="max-w-2xl leading-relaxed mt-5 text-slate-700">{t.intro}</p>
        </div>
        <svg class="w-32 sm:w-44 shrink-0 self-center" viewBox="0 0 180 160" aria-hidden="true">
          <defs><linearGradient id="weave-gradient" x1="0" x2="1"><stop offset="0%" stop-color="#4338ca"/><stop offset="100%" stop-color="#0f766e"/></linearGradient></defs>
          <circle cx="63" cy="80" r="48" fill="#c7d2fe" fill-opacity=".65" stroke="#4338ca" stroke-width="1.5"/>
          <circle cx="117" cy="80" r="48" fill="#99f6e4" fill-opacity=".58" stroke="#0f766e" stroke-width="1.5"/>
          <path d="M15 80 C15 18 62 24 90 80 S165 142 165 80 C165 18 118 24 90 80 S15 142 15 80" fill="none" stroke="url(#weave-gradient)" stroke-width="3" stroke-linecap="round"/>
          <circle cx="90" cy="80" r="5" fill="#334155"/>
        </svg>
      </div>
      <p class="mt-6 text-sm text-slate-700 border-t border-indigo-200 pt-4">{t.notice}</p>
    </header>
    <section class="panel" aria-labelledby="choose-title">
      <h2 id="choose-title">{t.choose}</h2>
      <div class="grid gap-2 sm:grid-cols-2 mt-4">
        {#each t.cases as item (item.id)}
          <button type="button" class:active={caseId === item.id} class="choice text-left" aria-pressed={caseId === item.id} on:click={() => caseId = item.id}>{item.title}</button>
        {/each}
      </div>
      <div class="mt-6 rounded-xl bg-slate-100 p-4 sm:p-5">
        <p class="eyebrow">{t.situation}</p>
        <h3 class="text-xl font-semibold text-slate-900 mt-1">{current.title}</h3>
        <p class="mt-2 text-slate-700 leading-relaxed">{current.situation}</p>
        <a class="inline-block mt-3 underline font-medium text-indigo-800" href={`${base}/paradox/interrelate?case=${current.id}`}>{$language === 'sv' ? 'Utforska samspelet mellan polerna' : 'Explore the relationship between the poles'} →</a>
      </div>
    </section>
    <section aria-labelledby="poles-title">
      <h2 id="poles-title" class="text-2xl font-semibold text-slate-900">{t.two}</h2>
      <div class="grid gap-4 md:grid-cols-2 mt-4">
        {#each current.poles as pole, i}
          <article class="pole rounded-2xl border p-5 sm:p-6" class:second={i === 1}>
            <h3 class="text-2xl font-bold">{pole[0]}</h3>
            <p class="eyebrow mt-4">{t.protect}</p><p class="mt-1 text-slate-800">{pole[1]}</p>
            <p class="eyebrow mt-4">{t.shadow}</p><p class="mt-1 text-slate-800">{pole[2]}</p>
          </article>
        {/each}
      </div>
    </section>
    <section class="panel" aria-labelledby="context-title">
      <h2 id="context-title">{t.turn}</h2>
      <p class="mt-2 text-slate-700">{t.turnHint}</p>
      <div class="grid gap-2 sm:grid-cols-2 mt-4">
        {#each current.contexts as item, i (item.id)}
          <button type="button" class="choice text-left" class:active={draft.context === i} aria-pressed={draft.context === i} on:click={() => update({ context: i })}>{item.title}</button>
        {/each}
      </div>
      <div class="mt-4 bg-amber-50 border border-amber-200 text-amber-950 rounded-xl p-4" aria-live="polite">
        <p class="font-semibold">{context.title}</p><p class="mt-1">{context.description}</p>
      </div>
    </section>
    <section class="panel" aria-labelledby="compare-title">
      <h2 id="compare-title">{t.compare}</h2>
      <p class="mt-2 text-slate-700">{t.compareHint}</p>
      <div class="grid gap-4 md:grid-cols-2 mt-5">
        {#each compared as approach, i}
          <article class="rounded-2xl border border-slate-300 bg-white p-4 sm:p-5 space-y-4">
            <label class="block font-semibold text-slate-800">
              {i === 0 ? t.approachA : t.approachB}
              <select class="field mt-2" value={i === 0 ? draft.first : draft.second} on:change={(e) => update(i === 0 ? { first: Number(e.currentTarget.value) } : { second: Number(e.currentTarget.value) })}>
                {#each current.approaches as item, j (item.id)}<option value={j}>{item.name}</option>{/each}
              </select>
            </label>
            <h3 class="font-semibold text-lg text-slate-900">{approach.name}</h3>
            <p class="inline-block rounded-full bg-indigo-50 border border-indigo-200 text-indigo-900 px-3 py-1 text-xs font-medium">{approach.move}</p>
            <div aria-live="polite" class="space-y-3">
              <div class="bg-teal-50 rounded-xl p-3 border border-teal-200"><p class="font-semibold text-teal-900 text-sm">{t.gain}</p><p class="mt-1 text-slate-800">{approach.outcomes[draft.context].gain}</p></div>
              <div class="bg-orange-50 rounded-xl p-3 border border-orange-200"><p class="font-semibold text-orange-900 text-sm">{t.cost}</p><p class="mt-1 text-slate-800">{approach.outcomes[draft.context].cost}</p></div>
              <div class="bg-slate-100 rounded-xl p-3"><p class="font-semibold text-slate-800 text-sm">{t.test}</p><p class="mt-1 text-slate-800">{approach.outcomes[draft.context].test}</p></div>
            </div>
          </article>
        {/each}
      </div>
      {#if draft.first === draft.second}<p class="mt-3 text-sm text-slate-700" role="status">{t.same}</p>{/if}
    </section>
    <section class="panel" aria-labelledby="moves-title">
      <h2 id="moves-title">{t.moves}</h2><p class="mt-2 text-slate-700">{t.movesHint}</p>
      <div class="grid gap-3 sm:grid-cols-2 mt-4">
        {#each t.movesList as move}
          <article class="bg-slate-50 border border-slate-200 rounded-xl p-4"><h3 class="font-semibold text-indigo-900">{move[0]}</h3><p class="text-slate-700 mt-1">{move[1]}</p></article>
        {/each}
      </div>
    </section>
    <section class="panel space-y-4" aria-labelledby="notes-title">
      <h2 id="notes-title">{t.reflection}</h2><p class="text-slate-700">{t.notesHint}</p>
      <label class="block font-medium">{t.response}<textarea class="field mt-2" rows="4" value={draft.response} on:input={(e) => update({ response: e.currentTarget.value })}></textarea></label>
      <label class="block font-medium">{t.residual}<textarea class="field mt-2" rows="3" value={draft.residual} on:input={(e) => update({ residual: e.currentTarget.value })}></textarea></label>
      <label class="block font-medium">{t.evidence}<textarea class="field mt-2" rows="3" value={draft.evidence} on:input={(e) => update({ evidence: e.currentTarget.value })}></textarea></label>
      <details><summary class="cursor-pointer text-indigo-800 font-semibold">{t.export}</summary><textarea readonly aria-label={t.export} class="field mt-3 text-sm" rows="12" value={reflection}></textarea></details>
      <p class="text-sm text-slate-700">{$language === 'sv' ? 'Anteckningar bevaras när du byter paradox eller språk på den här sidan. Om du lämnar eller laddar om sidan försvinner de. Kopiera det du vill spara.' : 'Notes remain while switching paradoxes or languages on this page. Leaving or reloading clears them. Copy anything you wish to keep.'}</p>
      <button type="button" class="choice" on:click={() => update({ response: '', residual: '', evidence: '' })}>{t.reset}</button>
    </section>
    <p class="text-center text-indigo-900 italic px-4 pb-4">{t.footer}</p>
  </div>
</div>

<style>
  /* A deliberately light, self-contained palette; no OS-triggered dark variants. */
  .playground { color-scheme: light; }
  .hero { background: linear-gradient(120deg, #eef2ff 15%, #f0fdfa 100%); }
  .panel { background: #fff; border: 1px solid #cbd5e1; border-radius: 1rem; padding: clamp(1.15rem, 3vw, 1.75rem); }
  .panel h2 { font-size: 1.5rem; line-height: 1.35; font-weight: 650; color: #0f172a; }
  .choice { border: 1px solid #94a3b8; border-radius: .65rem; padding: .65rem 1rem; background: white; color: #1e293b; font-weight: 550; }
  .choice:hover { background: #eef2ff; border-color: #6366f1; }
  .choice.active { background: #4338ca; color: #fff; border-color: #4338ca; }
  .pole { background: #eef2ff; border-color: #a5b4fc; color: #312e81; }
  .pole.second { background: #f0fdfa; border-color: #5eead4; color: #134e4a; }
  .eyebrow { font-size: .75rem; font-weight: 700; text-transform: uppercase; letter-spacing: .045em; color: #475569; }
  .field { display: block; width: 100%; border: 1px solid #94a3b8; border-radius: .6rem; padding: .65rem .75rem; color: #0f172a; background-color: #fff; font-weight: 400; }
  select.field { padding-right: 2rem; }
  textarea.field { resize: vertical; }
  .choice:focus-visible, .field:focus-visible, summary:focus-visible, a:focus-visible { outline: 3px solid #4f46e5; outline-offset: 3px; }
</style>
