<script lang="ts">
  import languageStore from '$lib/stores/languageStore';
  const { language } = languageStore;
  const values = [
  {
    "id": "safety",
    "color": "#9D866B",
    "name": {
      "en": "Safety",
      "sv": "Trygghet"
    },
    "need": {
      "en": "Material security, rest and predictable conditions.",
      "sv": "Materiell trygghet, vila och förutsägbara villkor."
    },
    "risk": {
      "en": "Immediate security can take precedence over longer-term goals.",
      "sv": "Omedelbar trygghet kan få företräde framför långsiktiga mål."
    }
  },
  {
    "id": "belonging",
    "color": "#9673B6",
    "name": {
      "en": "Belonging",
      "sv": "Tillhörighet"
    },
    "need": {
      "en": "Trusted relationships, continuity and shared traditions.",
      "sv": "Tillit, kontinuitet och gemensamma traditioner."
    },
    "risk": {
      "en": "Shared expectations can leave little space for difference.",
      "sv": "Gemensamma förväntningar kan lämna litet utrymme för olikhet."
    }
  },
  {
    "id": "agency",
    "color": "#D65C56",
    "name": {
      "en": "Agency",
      "sv": "Handlingsfrihet"
    },
    "need": {
      "en": "Autonomy, initiative and the ability to set boundaries.",
      "sv": "Självbestämmande, initiativ och möjlighet att sätta gränser."
    },
    "risk": {
      "en": "Individual initiative can conflict with collective commitments.",
      "sv": "Egna initiativ kan krocka med gemensamma åtaganden."
    }
  },
  {
    "id": "order",
    "color": "#527FBE",
    "name": {
      "en": "Order",
      "sv": "Ordning"
    },
    "need": {
      "en": "Reliable commitments, principles and consistent procedures.",
      "sv": "Pålitliga åtaganden, principer och konsekventa rutiner."
    },
    "risk": {
      "en": "Uniform rules may leave too little space for exceptions.",
      "sv": "Enhetliga regler kan ge för litet utrymme för undantag."
    }
  },
  {
    "id": "achievement",
    "color": "#E99441",
    "name": {
      "en": "Achievement",
      "sv": "Prestation"
    },
    "need": {
      "en": "Learning, experimentation, effectiveness and accomplishment.",
      "sv": "Lärande, nytänkande, effektivitet och prestation."
    },
    "risk": {
      "en": "Measurable outcomes can overshadow less measurable needs.",
      "sv": "Mätbara resultat kan överskugga behov som är svårare att mäta."
    }
  },
  {
    "id": "care",
    "color": "#66A65E",
    "name": {
      "en": "Care",
      "sv": "Omsorg"
    },
    "need": {
      "en": "Compassion, participation and mutual understanding.",
      "sv": "Medkänsla, delaktighet och ömsesidig förståelse."
    },
    "risk": {
      "en": "Inclusive processes may require time and can conflict with timely decisions.",
      "sv": "Inkluderande processer kan ta tid och krocka med behovet av snabba beslut."
    }
  },
  {
    "id": "systems",
    "color": "#C4A52E",
    "name": {
      "en": "Systems thinking",
      "sv": "Systemtänkande"
    },
    "need": {
      "en": "Context, feedback and relationships between parts of a system.",
      "sv": "Sammanhang, återkoppling och relationer mellan delar av ett system."
    },
    "risk": {
      "en": "Complex analysis can obscure simple needs or immediate action.",
      "sv": "Komplex analys kan skymma enkla behov eller omedelbar handling."
    }
  },
  {
    "id": "interdependence",
    "color": "#3FAFA9",
    "name": {
      "en": "Interdependence",
      "sv": "Ömsesidigt beroende"
    },
    "need": {
      "en": "Ecological relationships, shared consequences and future generations.",
      "sv": "Ekologiska samband, gemensamma konsekvenser och kommande generationer."
    },
    "risk": {
      "en": "Attention to the whole can obscure particular needs and responsibilities.",
      "sv": "Uppmärksamhet på helheten kan skymma enskilda behov och ansvar."
    }
  }
];
  const examples: Record<string, { en: string; sv: string }> = {
  "care-achievement": {
    "en": "A care worker wants time for meaningful encounters, while their workplace measures tasks completed per hour.",
    "sv": "En omsorgsarbetare vill ha tid för mänskliga möten, medan arbetsplatsen mäter antal utförda uppgifter per timme."
  },
  "achievement-care": {
    "en": "A project member wants to test a new idea quickly, while the group wants everyone affected to participate in the decision.",
    "sv": "En projektmedlem vill snabbt pröva en ny idé, medan gruppen vill att alla berörda ska delta i beslutet."
  },
  "agency-order": {
    "en": "An employee wants discretion to solve a problem, while their workplace requires consistent procedures.",
    "sv": "En anställd vill ha handlingsutrymme att lösa ett problem, medan arbetsplatsen kräver konsekventa rutiner."
  },
  "order-agency": {
    "en": "A team member needs reliable agreements, while the team prizes improvisation and individual discretion.",
    "sv": "En gruppmedlem behöver pålitliga överenskommelser, medan gruppen värdesätter improvisation och individuell frihet."
  },
  "safety-interdependence": {
    "en": "A household needs affordable heating this winter, while a community wants to reduce its long-term environmental impact.",
    "sv": "Ett hushåll behöver ha råd med uppvärmning i vinter, medan samhället vill minska sin långsiktiga miljöpåverkan."
  },
  "interdependence-safety": {
    "en": "A community member wants to protect a habitat, while neighbors are concerned about immediate housing and livelihood needs.",
    "sv": "En person vill skydda en livsmiljö, medan grannarna oroar sig för omedelbara behov av bostad och försörjning."
  },
  "belonging-achievement": {
    "en": "A resident values neighborhood continuity, while a development project emphasizes growth and innovation.",
    "sv": "En boende värdesätter kontinuitet i närområdet, medan ett utvecklingsprojekt betonar tillväxt och nytänkande."
  },
  "achievement-belonging": {
    "en": "A member of an association wants to experiment with a new approach, while others value traditions that have sustained the group.",
    "sv": "En föreningsmedlem vill pröva ett nytt arbetssätt, medan andra värdesätter traditioner som har hållit samman gruppen."
  }
};
  const text = {
  "en": {
    "title": "Value–Environment Tension Explorer",
    "intro": "Choose two priorities in a hypothetical everyday situation. These are not stage labels or a psychological profile.",
    "person": "A priority for the individual",
    "environment": "A priority in the environment",
    "needs": "What matters",
    "example": "Hypothetical illustration",
    "same": "Both may share a priority. They can still disagree about how to express it, and other concerns may be missing.",
    "different": "These priorities could complement each other or conflict in practice. The outcome depends on the circumstances, not on a stage pairing.",
    "risk": "What could be overlooked if these priorities dominate?",
    "questions": "Questions for exploration",
    "prompts": [
      "How could the two concerns be accommodated?",
      "Who has the power and resources to change the situation?",
      "What other needs, rights or constraints matter?",
      "Where is a trade-off unavoidable, and who bears its cost?"
    ],
    "note": "A reflective exercise, not a validated instrument. It does not predict distress, maturity, diagnosis or treatment needs."
  },
  "sv": {
    "title": "Utforska spänningar mellan värderingar och livsmiljö",
    "intro": "Välj två prioriteringar i en tänkt vardagssituation. De är inte stadieetiketter eller en psykologisk profil.",
    "person": "En prioritering för individen",
    "environment": "En prioritering i omgivningen",
    "needs": "Vad som är viktigt",
    "example": "Tänkbart exempel",
    "same": "Båda kan dela en prioritering men ändå vara oense om hur den ska omsättas i praktiken. Andra behov kan också saknas.",
    "different": "Prioriteringarna kan komplettera varandra eller krocka i praktiken. Utfallet beror på omständigheterna, inte på en kombination av stadier.",
    "risk": "Vad kan förbises om dessa prioriteringar dominerar?",
    "questions": "Frågor att utforska",
    "prompts": [
      "Hur skulle båda intressena kunna tillgodoses?",
      "Vem har makt och resurser att förändra situationen?",
      "Vilka andra behov, rättigheter eller begränsningar spelar roll?",
      "Var är en avvägning oundviklig, och vem bär kostnaden?"
    ],
    "note": "En reflektionsövning, inte ett validerat instrument. Den förutsäger inte lidande, mognad, diagnos eller vårdbehov."
  }
};
  let individual = 'care';
  let environment = 'achievement';
  $: lang = $language;
  $: t = text[lang];
  $: person = values.find(v => v.id === individual) ?? values[0];
  $: context = values.find(v => v.id === environment) ?? values[0];
  $: example = examples[`${individual}-${environment}`]?.[lang];
</script>

<div class="not-prose rounded-2xl border border-indigo-300 dark:border-indigo-700 bg-white dark:bg-gray-900 p-4 sm:p-6 my-8 text-gray-900 dark:text-gray-100">
  <h3 class="text-xl font-bold mb-2">{t.title}</h3>
  <p class="text-sm mb-5">{t.intro}</p>
  <div class="grid sm:grid-cols-2 gap-4">
    <label class="block font-medium text-sm">{t.person}
      <select bind:value={individual} class="block w-full mt-2 rounded-lg border-gray-400 dark:bg-gray-800 text-gray-900 dark:text-gray-100">
        {#each values as value}<option value={value.id}>{value.name[lang]}</option>{/each}
      </select>
    </label>
    <label class="block font-medium text-sm">{t.environment}
      <select bind:value={environment} class="block w-full mt-2 rounded-lg border-gray-400 dark:bg-gray-800 text-gray-900 dark:text-gray-100">
        {#each values as value}<option value={value.id}>{value.name[lang]}</option>{/each}
      </select>
    </label>
  </div>
  <div class="mt-6" aria-live="polite">
    <div class="grid grid-cols-2 gap-3">
      {#each [person, context] as value}
        <div class="rounded-xl border p-4" style:border-color={value.color}>
          <span class="inline-block w-3 h-3 rounded-full mr-1" style:background-color={value.color} aria-hidden="true"></span>
          <strong>{value.name[lang]}</strong>
          <p class="mt-2 text-sm">{value.need[lang]}</p>
        </div>
      {/each}
    </div>
    <p class="mt-5">{individual === environment ? t.same : t.different}</p>
    {#if example}
      <div class="rounded-lg bg-indigo-50 dark:bg-indigo-900/30 p-4 mt-4">
        <p class="font-semibold text-sm mb-1">{t.example}</p><p>{example}</p>
      </div>
    {/if}
    <h4 class="font-semibold mt-5 mb-2">{t.risk}</h4>
    <ul class="list-disc pl-5 space-y-1 text-sm">
      <li>{person.risk[lang]}</li>
      {#if individual !== environment}<li>{context.risk[lang]}</li>{/if}
    </ul>
  </div>
  <h4 class="font-semibold mt-5 mb-2">{t.questions}</h4>
  <ul class="list-disc pl-5 space-y-1 text-sm">{#each t.prompts as prompt}<li>{prompt}</li>{/each}</ul>
  <p class="text-xs text-gray-600 dark:text-gray-300 border-t mt-5 pt-4">{t.note}</p>
</div>
