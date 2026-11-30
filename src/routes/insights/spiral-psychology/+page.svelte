<script lang="ts">
  import ShareButtons from '$lib/components/ShareButtons.svelte';
  import ValueEnvironmentExplorer from '$lib/components/ValueEnvironmentExplorer.svelte';
  import languageStore from '$lib/stores/languageStore';
  const { language } = languageStore;
  const text = {
  "en": {
    "title": "🧠 Spiral-Aware Psychology",
    "subtitle": "Mental health, meaning and human transformation",
    "description": "An exploration of values, social conditions, spiritual experience and mental health — research, philosophy and speculation, not clinical advice.",
    "notice": "This article explores research, philosophy and explicitly speculative ideas. Spiral Dynamics is not a validated clinical model or diagnostic tool. Do not use it to interpret symptoms, decide whether care is needed, or change treatment. Spiritual and developmental interpretations should never replace or delay appropriate professional care.",
    "urgent": "In immediate danger, call your local emergency number (112 in Sweden). In Sweden, call 1177 for healthcare advice.",
    "helpLink": "Support and urgent warning signs",
    "intro": [
      "What if understanding psychological suffering requires us to look not only within the individual, but also at the world in which they live?",
      "Our bodies, relationships, values, institutions and worldviews shape how we experience life. When these come into tension, we may encounter distress, alienation, uncertainty and sometimes profound change. What would it mean to care for the whole person, rather than treating either their inner life or their surroundings as the whole explanation?",
      "Spiral Dynamics is one possible language for exploring tensions between values. It is not a map of mental illness. Here we distinguish what research supports, what belongs to philosophical inquiry, and what remains a hypothesis or metaphor."
    ],
    "sections": [
      {
        "title": "When the individual and the world collide",
        "kind": "mixed",
        "paragraphs": [
          "Imagine a care worker who values human connection but whose employer rewards speed above all else. Or someone who values personal initiative in an institution built around strict procedures. The reverse tension matters too: someone who needs stability and clear commitments may struggle in an environment that celebrates constant experimentation.",
          "Research by Leiter and Maslach (1999) describes six areas of worklife relevant to burnout: workload, control, reward, community, fairness and values. This supports asking about the conditions of work, not assigning stages to people or explaining all distress as a values mismatch.",
          "Who is expected to adapt, and who has the power to change the conditions? Perhaps the difficulty lies partly in the relationship between person and environment. Sometimes both need support; sometimes an institution needs to change. A person’s need for care remains real either way."
        ]
      },
      {
        "title": "Spiral shock and spiritual emergency",
        "kind": "mixed",
        "paragraphs": [
          "Leaving a community, losing a familiar worldview, or discovering values that conflict with one’s old commitments can be disorienting. Liberation and grief may coexist. I propose “spiral shock” as a metaphor for this kind of upheaval — not a clinical condition, a mechanism of stage transition, or a name for psychiatric symptoms.",
          "Transpersonal psychology has explored spiritual emergency. In 1994 the DSM-IV introduced Religious or Spiritual Problem as a condition that may be a focus of clinical attention. This recognized that religious and spiritual concerns can deserve attention in care; it did not validate a spiritual explanation for mental illness. See Turner et al. (1995).",
          "Lindahl and colleagues (2017) documented a range of meditation-related experiences, including challenging and impairing ones, in interviews with Western Buddhist practitioners and experts. Their study helps illuminate the importance of context and interpretation. It does not establish prevalence, prove spiritual advancement, or provide a way to distinguish a spiritual crisis from a psychiatric condition."
        ]
      },
      {
        "title": "Breakdown, breakthrough — or both?",
        "kind": "reflection",
        "paragraphs": [
          "The original question on this page was whether some crises might be breakthroughs rather than dysfunctions. A more open question is whether suffering and transformation can sometimes coexist, without either invalidating the other.",
          "A person may receive treatment and find existential meaning in their experience. Another may undergo a profound personal change without a mental disorder. Someone else may experience illness without any accompanying transformation or deeper meaning. No one owes the world a story of growth in exchange for receiving compassion.",
          "Depression, bipolar disorder, schizophrenia and other mental health conditions involve complex and differing factors. Spiral Dynamics cannot establish their causes, predict them or distinguish them from spiritual experiences. A clinical diagnosis need not exhaust the meaning of a life, but neither does a meaningful interpretation rule out illness. We should resist both pathologizing every unfamiliar experience and romanticizing serious suffering."
        ]
      },
      {
        "title": "Values and environments",
        "kind": "reflection",
        "paragraphs": [
          "The explorer below considers tensions between selected priorities in ordinary life. It is inspired by the original Spiral Misalignment Matrix, but it does not classify people or environments into stages. Every priority can have a legitimate place, and any can crowd out other needs. Select two concerns and consider the hypothetical example or reflection questions."
        ]
      },
      {
        "title": "Beyond returning to normal",
        "kind": "mixed",
        "paragraphs": [
          "What if the circumstances to which a person is expected to return were part of what was hurting them? What if recovery includes the freedom to question those circumstances, rather than merely adapting to them?",
          "Leamy and colleagues (2011) synthesized research on personal recovery into five processes: connectedness, hope, identity, meaning and empowerment (CHIME). The WHO’s 2025 mental health policy guidance also emphasizes social and structural conditions, including housing, education and employment. These approaches invite us to consider wellbeing beyond symptom reduction, without implying that symptom relief or treatment is unimportant.",
          "A society can ask how to help a person function and also ask whether its expectations of functioning are humane. Recovery need not mean becoming more productive, reaching a supposedly higher stage, or finding a spiritual lesson in suffering. Its meaning should include the person’s own priorities and circumstances."
        ]
      },
      {
        "title": "Toward more integrative support systems",
        "kind": "reflection",
        "paragraphs": [
          "Could therapists, educators, communities, workplaces and public institutions become better at listening across differences in values? Could support make room for meaning and spirituality while respecting evidence, autonomy, material needs and clinical expertise?",
          "A values lens can prompt questions: what matters to this person? What is being asked of them? What would make their situation more livable? It must remain open to their correction. Calling disagreement “Blue thinking” or treating distress as evidence of someone’s stage closes down inquiry.",
          "The aim is not to create a spiral-informed diagnostic system. It is to explore how people and institutions might support wellbeing without reducing a person to a diagnosis, a worldview, or a developmental label. Freedom of inquiry, responsibility in application."
        ]
      }
    ],
    "labels": {
      "mixed": "Research and interpretation",
      "reflection": "Philosophical inquiry"
    },
    "warningTitle": "When experiences become intense",
    "warningIntro": "Experiences that feel meaningful or spiritual can also occur during mania or psychosis. It can be difficult to recognize this from within the experience. Seek prompt professional assessment if you notice new or worsening experiences such as:",
    "warningItems": [
      "very little sleep or a reduced need for sleep with rising energy or agitation",
      "hearing or seeing things others do not, or intense beliefs that are causing distress or concern",
      "difficulty distinguishing what is real or looking after yourself"
    ],
    "warningClose": "If you have thoughts of harming yourself or someone else, seek urgent help. If you cannot stay safe, someone is in immediate danger, or you have plans to harm yourself or another person, contact emergency services or an emergency department now. You do not need to settle the meaning of an experience before seeking help. Do not stop or change prescribed treatment without consulting your clinician.",
    "helpTitle": "Where to find help",
    "helpIntro": "In Sweden:",
    "helpItems": [
      "Immediate danger: call 112.",
      "Healthcare advice and help finding care: call 1177. Your local health centre (vårdcentral) can help with non-urgent concerns.",
      "Mind Självmordslinjen: 90101 or chat via mind.se; this is a support service, not emergency care."
    ],
    "elsewhere": "Elsewhere: use your local emergency number in an emergency. Find A Helpline lists support services by country.",
    "reading": "Sources and further reading",
    "revised": "Revised 30 November 2026. The earlier version proposed a developmental explanation for serious psychiatric conditions and a spiral-informed diagnostic lens. These claims lacked supporting evidence and have been withdrawn. The original matrix has been replaced with a non-diagnostic reflection exercise. The present version retains the philosophical inquiry into values, meaning and social conditions."
  },
  "sv": {
    "title": "🧠 Spiralmedveten psykologi",
    "subtitle": "Psykisk hälsa, mening och mänsklig transformation",
    "description": "En utforskning av värderingar, samhällsvillkor, andliga erfarenheter och psykisk hälsa – forskning, filosofi och spekulation, inte klinisk rådgivning.",
    "notice": "Den här artikeln utforskar forskning, filosofi och uttryckligen spekulativa idéer. Spiral Dynamics är inte en kliniskt validerad modell eller ett diagnosverktyg. Använd inte modellen för att tolka symtom, avgöra om vård behövs eller ändra behandling. Andliga och utvecklingsfilosofiska tolkningar får aldrig ersätta eller fördröja lämplig professionell vård.",
    "urgent": "Vid akut fara, ring det lokala nödnumret (112 i Sverige). I Sverige kan du ringa 1177 för sjukvårdsrådgivning.",
    "helpLink": "Stöd och varningssignaler",
    "intro": [
      "Tänk om vi, för att förstå psykiskt lidande, behöver se inte bara in i människan utan också på den värld hon lever i?",
      "Våra kroppar, relationer, värderingar, institutioner och världsbilder formar vår upplevelse av livet. När dessa hamnar i konflikt kan vi uppleva smärta, främlingskap, ovisshet och ibland djupgående förändring. Vad skulle det innebära att möta hela människan, utan att göra vare sig hennes inre liv eller omgivningen till hela förklaringen?",
      "Spiral Dynamics är ett möjligt språk för att utforska spänningar mellan värderingar. Det är ingen karta över psykisk sjukdom. Här skiljer vi mellan vad forskning ger stöd för, vad som hör till filosofisk reflektion och vad som är en hypotes eller metafor."
    ],
    "sections": [
      {
        "title": "När människan och världen krockar",
        "kind": "mixed",
        "paragraphs": [
          "Tänk dig en omsorgsarbetare som värdesätter mänskliga möten men vars arbetsgivare belönar snabbhet framför allt annat. Eller någon som värdesätter egna initiativ i en verksamhet som bygger på strikta rutiner. Den omvända spänningen är också viktig: den som behöver stabilitet och tydliga åtaganden kan få svårt i en miljö som hyllar ständigt nytänkande.",
          "Leiter och Maslach (1999) beskriver sex områden i arbetslivet som har betydelse för utbrändhet: arbetsbelastning, kontroll, belöning, gemenskap, rättvisa och värderingar. Det ger stöd för att ställa frågor om arbetsvillkoren, inte för att placera människor i stadier eller förklara allt lidande som värderingskonflikter.",
          "Vem förväntas anpassa sig, och vem har makt att förändra villkoren? Kanske ligger en del av svårigheten i samspelet mellan människan och hennes omgivning. Ibland behöver båda stöd; ibland behöver en institution förändras. Människans behov av vård är lika verkligt oavsett."
        ]
      },
      {
        "title": "Spiralchock och andlig kris",
        "kind": "mixed",
        "paragraphs": [
          "Att lämna en gemenskap, förlora en välbekant världsbild eller upptäcka värderingar som krockar med tidigare övertygelser kan skaka om tillvaron. Befrielse och sorg kan finnas samtidigt. Här föreslår jag ”spiralchock” som en metafor för en sådan omvälvning – inte ett kliniskt tillstånd, en mekanism för stadieövergångar eller ett namn på psykiatriska symtom.",
          "Inom transpersonell psykologi har begreppet andlig kris (spiritual emergency) utforskats. År 1994 infördes Religious or Spiritual Problem i DSM-IV som ett tillstånd som kan föranleda klinisk uppmärksamhet. Det innebar ett erkännande av att religiösa och andliga frågor kan behöva uppmärksammas inom vården, inte en validering av andliga förklaringar till psykisk sjukdom. Se Turner med flera (1995).",
          "Lindahl med flera (2017) dokumenterade en rad meditationsrelaterade erfarenheter, även svåra och funktionsnedsättande, genom intervjuer med västerländska buddhistiska utövare och experter. Studien belyser betydelsen av sammanhang och tolkning. Den visar inte hur vanliga erfarenheterna är, bevisar inte andlig utveckling och erbjuder ingen metod för att skilja andlig kris från psykiatriska tillstånd."
        ]
      },
      {
        "title": "Sammanbrott, genombrott – eller både och?",
        "kind": "reflection",
        "paragraphs": [
          "Den ursprungliga frågan på den här sidan var om vissa kriser kan vara genombrott snarare än dysfunktioner. En öppnare fråga är om lidande och transformation ibland kan samexistera, utan att det ena ogiltigförklarar det andra.",
          "En människa kan få behandling och samtidigt finna existentiell mening i sina erfarenheter. En annan kan genomgå en djup personlig förändring utan psykisk sjukdom. En tredje kan drabbas av sjukdom utan någon åtföljande transformation eller djupare mening. Ingen är skyldig att berätta en historia om utveckling för att förtjäna medkänsla.",
          "Depression, bipolär sjukdom, schizofreni och andra psykiska tillstånd har komplexa och skilda bakomliggande faktorer. Spiral Dynamics kan inte fastställa deras orsaker, förutsäga dem eller skilja dem från andliga erfarenheter. En klinisk diagnos behöver inte uttömma ett livs mening, men en meningsfull tolkning utesluter inte sjukdom. Vi bör motstå både att sjukliggöra varje ovanlig erfarenhet och att romantisera allvarligt lidande."
        ]
      },
      {
        "title": "Värderingar och livsmiljöer",
        "kind": "reflection",
        "paragraphs": [
          "Verktyget nedan utforskar spänningar mellan olika prioriteringar i vardagen. Det är inspirerat av den ursprungliga spiralfelanpassningsmatrisen, men klassificerar inte människor eller miljöer i stadier. Varje prioritering kan ha sin berättigade plats och varje prioritering kan tränga undan andra behov. Välj två perspektiv och reflektera över exemplet eller frågorna."
        ]
      },
      {
        "title": "Bortom återgången till det normala",
        "kind": "mixed",
        "paragraphs": [
          "Tänk om den tillvaro som en människa förväntas återvända till var en del av det som fick henne att må dåligt? Tänk om återhämtning också innebär friheten att ifrågasätta dessa villkor, inte bara att anpassa sig till dem?",
          "Leamy med flera (2011) sammanförde forskning om personlig återhämtning i fem processer: samhörighet, hopp, identitet, mening och egenmakt (CHIME). WHO:s vägledning för psykisk hälsa från 2025 lyfter också sociala och strukturella villkor, däribland bostad, utbildning och arbete. Dessa perspektiv öppnar för välmående bortom symtomlindring, utan att förringa betydelsen av symtomlindring eller behandling.",
          "Ett samhälle kan både fråga hur en människa kan få stöd att fungera och om dess förväntningar på fungerande är mänskliga. Återhämtning behöver inte innebära ökad produktivitet, ett påstått högre stadium eller att finna en andlig lärdom i lidandet. Människans egna prioriteringar och omständigheter behöver få plats."
        ]
      },
      {
        "title": "Mot mer integrerande stödsystem",
        "kind": "reflection",
        "paragraphs": [
          "Skulle terapeuter, pedagoger, gemenskaper, arbetsplatser och offentliga institutioner kunna bli bättre på att lyssna över värderingsgränser? Skulle stödet kunna rymma mening och andlighet samtidigt som det respekterar evidens, självbestämmande, materiella behov och klinisk kompetens?",
          "Ett värderingsperspektiv kan ge upphov till frågor: Vad är viktigt för den här människan? Vad krävs av henne? Vad skulle göra situationen mer levbar? Perspektivet måste vara öppet för hennes rättelser. Att avfärda invändningar som ”Blått tänkande” eller tolka lidande som bevis för ett stadium stänger undersökningen.",
          "Målet är inte en spiralmedveten diagnosmodell. Det är att utforska hur människor och institutioner kan stödja välmående utan att reducera människan till en diagnos, världsbild eller utvecklingsetikett. Frihet i utforskandet, ansvar i tillämpningen."
        ]
      }
    ],
    "labels": {
      "mixed": "Forskning och tolkning",
      "reflection": "Filosofisk reflektion"
    },
    "warningTitle": "När upplevelser blir intensiva",
    "warningIntro": "Upplevelser som känns meningsfulla eller andliga kan också förekomma vid mani eller psykos. Det kan vara svårt att upptäcka detta inifrån upplevelsen. Sök professionell bedömning skyndsamt vid nya eller förvärrade upplevelser som:",
    "warningItems": [
      "mycket lite sömn eller minskat sömnbehov samtidigt som energin eller oron ökar",
      "att höra eller se sådant andra inte gör, eller starka övertygelser som orsakar lidande eller oro",
      "svårigheter att avgöra vad som är verkligt eller att ta hand om dig själv"
    ],
    "warningClose": "Vid tankar på att skada dig själv eller någon annan, sök hjälp skyndsamt. Om du inte kan hålla dig trygg, någon är i akut fara eller du har planer på att skada dig själv eller någon annan, kontakta 112 eller en akutmottagning genast. Du behöver inte avgöra vad en upplevelse betyder innan du söker hjälp. Avsluta eller ändra inte ordinerad behandling utan att rådgöra med vården.",
    "helpTitle": "Här finns hjälp",
    "helpIntro": "I Sverige:",
    "helpItems": [
      "Akut fara: ring 112.",
      "Sjukvårdsrådgivning och hjälp att hitta vård: ring 1177. Din vårdcentral kan hjälpa till vid icke-akuta besvär.",
      "Mind Självmordslinjen: 90101 eller chatt via mind.se. Det är en stödlinje, inte akutsjukvård."
    ],
    "elsewhere": "Utanför Sverige: ring ditt lokala nödnummer vid akut fara. Find A Helpline listar stödtjänster per land.",
    "reading": "Källor och vidare läsning",
    "revised": "Reviderad 30 november 2026. Den tidigare versionen föreslog en utvecklingsförklaring till allvarliga psykiatriska tillstånd och en spiralmedveten diagnosmodell. Dessa påståenden saknade tillräckligt stöd och har dragits tillbaka. Den ursprungliga matrisen har ersatts med en icke-diagnostisk reflektionsövning. Den filosofiska undersökningen av värderingar, mening och samhällsvillkor finns kvar."
  }
};
  const references = [
  [
    "Leiter & Maslach (1999). Six areas of worklife: a model of the organizational context of burnout.",
    "https://pubmed.ncbi.nlm.nih.gov/10621016/"
  ],
  [
    "Turner et al. (1995). Religious or spiritual problem: a culturally sensitive diagnostic category in the DSM-IV.",
    "https://pubmed.ncbi.nlm.nih.gov/7623015/"
  ],
  [
    "Lindahl et al. (2017). The varieties of contemplative experience. PLOS ONE.",
    "https://doi.org/10.1371/journal.pone.0176239"
  ],
  [
    "Leamy et al. (2011). Conceptual framework for personal recovery in mental health: systematic review and narrative synthesis.",
    "https://pubmed.ncbi.nlm.nih.gov/22130746/"
  ],
  [
    "WHO (2025). Guidance on policy and strategic actions to protect and promote mental health and well-being across government sectors.",
    "https://www.who.int/publications/i/item/9789240114388"
  ]
];
  $: t = text[$language];
</script>

<svelte:head>
  <title>{t.title} | Spiralize</title>
  <meta name="description" content={t.description} />
</svelte:head>

<section class="prose dark:prose-invert max-w-4xl mx-auto px-4 py-12">
  <h1>{t.title}</h1>
  <p class="text-xl text-gray-500 dark:text-gray-300">{t.subtitle}</p>
  <aside class="not-prose rounded-xl border border-amber-400 bg-amber-50 dark:bg-amber-900/20 p-5 my-6 text-gray-900 dark:text-gray-100" aria-label={$language === 'sv' ? 'Viktig information' : 'Important information'}>
    <p class="font-semibold mb-2">{$language === 'sv' ? 'En viktig distinktion' : 'An important distinction'}</p>
    <p>{t.notice}</p><p class="mt-3 font-semibold">{t.urgent}</p>
    <a class="inline-block underline mt-3" href="#help">{t.helpLink}</a>
  </aside>
  {#each t.intro as p}<p>{p}</p>{/each}
  {#each t.sections as s, i}
    <section class="mt-12">
      <p class="not-prose text-xs uppercase tracking-wider text-indigo-700 dark:text-indigo-300">{s.kind === 'mixed' ? t.labels.mixed : t.labels.reflection}</p>
      <h2 class="!mt-2">{s.title}</h2>
      {#each s.paragraphs as p}<p>{p}</p>{/each}
      {#if i === 2}
        <aside class="rounded-xl border border-amber-400 p-5 my-6">
          <h3 class="!mt-0">{t.warningTitle}</h3><p>{t.warningIntro}</p>
          <ul>{#each t.warningItems as item}<li>{item}</li>{/each}</ul><p>{t.warningClose}</p>
          <a href="#help">{t.helpLink}</a>
        </aside>
      {/if}
      {#if i === 3}<ValueEnvironmentExplorer />{/if}
    </section>
  {/each}
  <section id="help" class="rounded-xl border border-sky-400 dark:border-sky-600 bg-sky-50 dark:bg-sky-900/20 p-5 mt-12 scroll-mt-24">
    <h2 class="!mt-0">{t.helpTitle}</h2><p>{t.helpIntro}</p>
    <ul>{#each t.helpItems as item}<li>{item}</li>{/each}</ul>
    <p><a href="https://www.1177.se/">1177.se</a> · <a href="https://mind.se/">Mind.se</a> · <a href="https://findahelpline.com/">Find A Helpline</a></p><p>{t.elsewhere}</p>
    <p><a href="https://www.1177.se/Stockholm/liv--halsa/psykisk-halsa/att-soka-stod-och-hjalp/soka-psykiatrisk-vard/">{$language === 'sv' ? '1177: Söka vård för psykiska besvär' : '1177: Seeking mental healthcare (Swedish)'}</a></p>
  </section>
  <h2>{t.reading}</h2>
  <ul>{#each references as ref}<li><a href={ref[1]}>{ref[0]}</a></li>{/each}</ul>
  <p class="text-sm italic text-gray-500 dark:text-gray-400">{t.revised}</p>
  <ShareButtons title={t.title} description={t.description} />
</section>
