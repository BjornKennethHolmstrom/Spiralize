<script lang="ts">
  import { base } from '$app/paths';
  import languageStore from '$lib/stores/languageStore';
  import content from '$lib/data/perspective-lab.json';

  const { language } = languageStore;
  type Draft = { selected: string[]; plan: string; tradeoff: string; evidence: string };
  const empty = (): Draft => ({ selected: [], plan: '', tradeoff: '', evidence: '' });
  let drafts: Record<string, Draft> = { heat: empty(), wood: empty() };
  let scenarioId = 'heat';
  let showStages = false;
  $: t = content[$language];
  $: scenario = t.scenarios.find((s) => s.id === scenarioId) ?? t.scenarios[0];
  $: draft = drafts[scenarioId];
  $: selectedNames = t.lenses.filter((l) => draft.selected.includes(l.id)).map((l) => l.name);
  $: reflection = [t.title, scenario.name, `${t.selected}: ${selectedNames.join(', ') || t.none}`,
    `${t.plan}\n${draft.plan}`, `${t.tradeoff}\n${draft.tradeoff}`, `${t.evidence}\n${draft.evidence}`].join('\n\n');

  function update(patch: Partial<Draft>) {
    drafts = { ...drafts, [scenarioId]: { ...drafts[scenarioId], ...patch } };
  }
  function toggle(id: string) {
    const selected = drafts[scenarioId].selected;
    update({ selected: selected.includes(id) ? selected.filter((s) => s !== id) : [...selected, id] });
  }
</script>

<svelte:head><title>{t.title} | Spiralize</title></svelte:head>
<div class="min-h-screen bg-gray-50 py-10 px-4 text-gray-900">
  <div class="max-w-5xl mx-auto space-y-8">
    <header class="rounded-2xl bg-white p-6 sm:p-10 shadow-sm border border-gray-200">
      <nav aria-label={$language === 'sv' ? 'Relaterade sidor' : 'Related pages'} class="flex flex-wrap gap-x-4 gap-y-2 text-sm font-medium text-purple-700">
        <a href={`${base}/`} class="underline hover:text-purple-900">Spiralize</a>
        <a href={`${base}/paradox`} class="underline hover:text-purple-900">{$language === 'sv' ? 'Paradoxverkstaden' : 'Paradox Playground'}</a>
        <a href={`${base}/distinction`} class="underline hover:text-purple-900">
          {$language === 'sv' ? 'Distinktionslabbet' : 'Distinction Lab'}
        </a>
      </nav>
      <h1 class="text-4xl font-bold mt-4">{t.title}</h1>
      <p class="text-xl text-gray-700 mt-3">{t.subtitle}</p>
      <p class="text-sm text-gray-600 mt-5 max-w-3xl">{t.notice}</p>
    </header>
    <section class="rounded-xl bg-white border border-gray-200 p-6 space-y-4" aria-labelledby="choose-heading">
      <h2 id="choose-heading" class="text-2xl font-semibold">{t.choose}</h2>
      <div class="flex flex-wrap gap-2">
        {#each t.scenarios as item}
          <button type="button" aria-pressed={scenarioId === item.id} on:click={() => scenarioId = item.id}
            class={`rounded-lg border px-4 py-2 font-medium focus-visible:ring-2 focus-visible:ring-purple-600 ${scenarioId === item.id ? 'bg-purple-700 text-white border-purple-700' : 'bg-white border-gray-300 text-gray-800'}`}>
            {item.name}
          </button>
        {/each}
      </div>
      <p class="text-gray-700 leading-relaxed">{scenario.description}</p>
    </section>
    <section aria-labelledby="voices-heading" class="space-y-4">
      <div class="flex flex-wrap justify-between items-center gap-3">
        <div><h2 id="voices-heading" class="text-2xl font-semibold">{t.voices}</h2><p class="text-gray-600 mt-1">{t.prompt}</p></div>
        <label class="flex items-center gap-2 text-sm"><input type="checkbox" bind:checked={showStages} class="rounded text-purple-700" />{t.traditional}</label>
      </div>
      <div class="grid gap-4 md:grid-cols-2">
        {#each t.lenses as lens, i (lens.id)}
          <article class="rounded-xl bg-white border border-gray-200 p-5 flex flex-col gap-3" style:border-top={`5px solid ${lens.color}`}>
            <h3 class="font-semibold text-lg">{lens.name}{#if showStages}<span class="text-sm text-gray-600 font-normal"> · {lens.stage}</span>{/if}</h3>
            <div><p class="text-xs font-semibold uppercase tracking-wide text-gray-500">{t.protect}</p><p class="mt-1">{scenario.voices[i][0]}</p></div>
            <div class="grow"><p class="text-xs font-semibold uppercase tracking-wide text-gray-500">{t.blind}</p><p class="mt-1 text-gray-700">{scenario.voices[i][1]}</p></div>
            <label class="flex gap-2 items-start text-sm pt-3 border-t border-gray-100"><input type="checkbox" class="mt-0.5 rounded text-purple-700" checked={draft.selected.includes(lens.id)} on:change={() => toggle(lens.id)} />{t.select}</label>
          </article>
        {/each}
      </div>
    </section>
    <section class="rounded-xl bg-white border border-gray-200 p-6 space-y-5" aria-labelledby="compose-heading">
      <h2 id="compose-heading" class="text-2xl font-semibold">{t.compose}</h2>
      <div aria-live="polite"><p class="font-medium">{t.selected}</p><p class="text-gray-700 mt-1">{selectedNames.join(' · ') || t.none}</p></div>
      <p class="text-sm text-gray-600">{t.composeHint}</p>
      <label class="block font-medium">{t.plan}<textarea class="block mt-2 w-full rounded-lg border-gray-300 font-normal" rows="4" value={draft.plan} on:input={(e) => update({ plan: e.currentTarget.value })}></textarea></label>
      <label class="block font-medium">{t.tradeoff}<textarea class="block mt-2 w-full rounded-lg border-gray-300 font-normal" rows="4" value={draft.tradeoff} on:input={(e) => update({ tradeoff: e.currentTarget.value })}></textarea></label>
      <label class="block font-medium">{t.evidence}<textarea class="block mt-2 w-full rounded-lg border-gray-300 font-normal" rows="3" value={draft.evidence} on:input={(e) => update({ evidence: e.currentTarget.value })}></textarea></label>
      <details><summary class="cursor-pointer font-medium text-purple-700">{t.copy}</summary><textarea aria-label={t.copy} readonly rows="10" class="block mt-3 w-full rounded-lg border-gray-300 text-sm" value={reflection}></textarea></details>
      <p class="text-sm text-gray-600">{t.privacy}</p>
      <button type="button" class="rounded-lg border border-gray-300 px-4 py-2 text-gray-700" on:click={() => drafts = { ...drafts, [scenarioId]: empty() }}>{t.reset}</button>
    </section>
  </div>
</div>
