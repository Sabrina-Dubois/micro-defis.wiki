# 🗺️ Flux de génération

Groq est le service d'IA utilisé pour générer les défis automatiquement. Il est **100% gratuit** sans carte bancaire, avec un quota largement suffisant pour une génération hebdomadaire.

```
pg_cron tous les lundis à 3h UTC
        ↓
Appel Edge Function generate-challenges
        ↓
Récupère les category_id et level_id depuis la DB
        ↓
Appel Groq API → génère 20 défis en JSON (FR + EN)
        ↓
Filtre sécurité niveau 1 → prompt avec règles strictes
        ↓
Filtre sécurité niveau 2 → liste de mots bannis côté code
        ↓
Validation structure + mapping category_id / level_id
        ↓
Upsert dans table challenges (sans doublons)
        ↓
Défis disponibles dans l'app 📱
```

---

# Étape 1 — Créer un compte Groq

1. Va sur [[console.groq.com](https://console.groq.com/)](https://console.groq.com)
2. Crée un compte avec ton email (pas de CB)
3. Menu gauche → **API Keys** → **Create API Key**
4. Donne un nom (ex: `micro-defis`)
5. Copie la clé — elle commence par `gsk_...`

> ⚠️ La clé n'est affichée qu'une seule fois. Copie-la immédiatement.

---

# Étape 2 — Configurer les variables d'environnement

**Dans Supabase → Settings → Edge Functions → Secrets :**

```
GROQ_API_KEY=gsk_ta_clé
```

Les variables suivantes sont automatiques, rien à faire :

```
SUPABASE_URL              → automatique
SUPABASE_SERVICE_ROLE_KEY → automatique
```

---

# Étape 3 — Edge Function `generate-challenges`

Créée dans Supabase → **Edge Functions → New function → Via editor**.

**Rôle :** appelle Groq API, filtre les défis, et les insère dans la table `challenges`.

**JWT → activé** (Verify JWT → ON, on appelle avec le service role key).

```typescript
import { createClient } from "https://esm.sh/@supabase/supabase-js@2";

const BANNED_WORDS = [
  "dangereux", "blessure", "escalader", "interdit",
  "alcool", "drogue", "cigarette", "fumer",
  "insulte", "moque", "humilie", "raciste", "sexiste",
  "acheter", "dépenser", "payer",
  "jeûne", "jeûner", "régime strict"
];

const CATEGORIES = [
  "💪 Sport", "🌿 Nature", "🤪 Insolite", "🧘 Bien-être",
  "👥 Social", "🧠 Mental", "⚡️ Boost", "🎨 Créativité", "💻 Digitale"
];

const LEVELS = ["Débutant 🌱", "Intermédiaire ⚡️", "Difficile 💪", "Expert 💀"];

const PROMPT = `Tu es un générateur de micro-défis positifs et bienveillants pour une app de bien-être appelée "Micro Défis".

Génère exactement 20 défis variés en JSON.

RÈGLES STRICTES :
✅ Réalisable en 5 à 60 minutes maximum
✅ Positif, encourageant, accessible à tous les âges
✅ Varié : répartis les 20 défis sur TOUTES les catégories et TOUS les niveaux
✅ Bilingue : chaque défi en français ET en anglais
✅ Titre court et accrocheur
✅ Description : 1 seule phrase, maximum 8 mots, style direct et percutant
   Exemples : "Pose-le et fais autre chose.", "Silence total, vraie pause.", "Commence petit, tiens bon."

🚫 ABSOLUMENT INTERDIT :
- Risques physiques ou activités dangereuses
- Alcool, drogues, tabac
- Dépenses d'argent
- Contenu offensant, moqueur ou humiliant
- Insultes ou langage vulgaire
- Régimes alimentaires ou jeûne
- Activités illégales
- Contenu sexuel ou violent
- Défis de plus d'1 heure

Catégories (exactement comme écrit) :
💪 Sport, 🌿 Nature, 🤪 Insolite, 🧘 Bien-être, 👥 Social, 🧠 Mental, ⚡️ Boost, 🎨 Créativité, 💻 Digitale

Niveaux (exactement comme écrit) :
Débutant 🌱, Intermédiaire ⚡️, Difficile 💪, Expert 💀

Réponds UNIQUEMENT avec un tableau JSON valide, rien d'autre :
[
  {
    "title_fr": "Respire profond",
    "title_en": "Breathe deeply",
    "description_fr": "Fais une pause.",
    "description_en": "Take a break.",
    "category": "🧘 Bien-être",
    "level": "Débutant 🌱"
  }
]`;

async function generateAndInsert() {
  const GROQ_KEY = Deno.env.get("GROQ_API_KEY");
  const SUPABASE_URL = Deno.env.get("SUPABASE_URL");
  const SUPABASE_KEY = Deno.env.get("SUPABASE_SERVICE_ROLE_KEY");

  const supabase = createClient(SUPABASE_URL!, SUPABASE_KEY!);

  const { data: categories } = await supabase.from("categories").select("id, name");
  const { data: levels } = await supabase.from("levels").select("id, name");

  const categoryMap = Object.fromEntries(categories!.map(c => [c.name, c.id]));
  const levelMap = Object.fromEntries(levels!.map(l => [l.name, l.id]));

  const res = await fetch("https://api.groq.com/openai/v1/chat/completions", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Authorization": `Bearer ${GROQ_KEY}`
    },
    body: JSON.stringify({
      model: "llama-3.3-70b-versatile",
      messages: [{ role: "user", content: PROMPT }],
      temperature: 0.85,
      max_tokens: 3000
    })
  });

  const data = await res.json();
  const text = data.choices[0].message.content;
  const clean = text.replace(/```json|```/g, "").trim();
  const raw = JSON.parse(clean);
  const list = Array.isArray(raw) ? raw : raw.challenges ?? [];

  const safe = list.filter((c: any) => {
    const content = `${c.title_fr} ${c.title_en} ${c.description_fr ?? ""} ${c.description_en ?? ""}`.toLowerCase();
    return !BANNED_WORDS.some(word => content.includes(word));
  });

  const valid = safe
    .filter((c: any) =>
      c.title_fr && c.title_en &&
      CATEGORIES.includes(c.category) &&
      LEVELS.includes(c.level) &&
      categoryMap[c.category] &&
      levelMap[c.level]
    )
    .map((c: any) => ({
      title_fr: c.title_fr,
      title_en: c.title_en,
      description_fr: c.description_fr ?? null,
      description_en: c.description_en ?? null,
      category_id: categoryMap[c.category],
      level_id: levelMap[c.level],
      active: true
    }));

  if (valid.length > 0) {
    const { error } = await supabase
      .from("challenges")
      .upsert(valid, { onConflict: "title_fr,title_en", ignoreDuplicates: true });

    if (error) throw new Error("Erreur insertion: " + error.message);
  }
}

Deno.serve(async () => {
  EdgeRuntime.waitUntil(generateAndInsert());

  return new Response(JSON.stringify({
    success: true,
    message: "Génération lancée en arrière-plan"
  }), {
    headers: { "Content-Type": "application/json" }
  });
});
```

---

# Étape 4 — Configurer pg_cron

Dans **Supabase → SQL Editor**, exécute :

```sql
select cron.schedule(
  'generate-weekly-challenges',
  '0 3 * * 1',
  $$ select net.http_post(
    url := 'https://TON_PROJET.supabase.co/functions/v1/generate-challenges',
    headers := '{"Authorization": "Bearer TON_SERVICE_ROLE_KEY"}'::jsonb
  ) $$
);
```

Cela déclenche la génération **tous les lundis à 3h UTC** automatiquement.

> ⚠️ Attention UTC : 3h UTC = 4h en hiver (UTC+1) ou 5h en été (UTC+2) en France.

---

# Étape 5 — Tester manuellement

Dans **Supabase → SQL Editor** :

```sql
-- Lance la génération
select net.http_post(
  url := 'https://TON_PROJET.supabase.co/functions/v1/generate-challenges',
  headers := '{"Authorization": "Bearer TON_SERVICE_ROLE_KEY"}'::jsonb
) as request_id;
```

Attends 30 secondes puis vérifie :

```sql
-- Vérifie les défis générés
select title_fr, description_fr, created_at
from challenges
order by created_at desc
limit 10;
```

---

# Étape 6 — Vérifier les jobs pg_cron

```sql
-- Liste tous les jobs planifiés
select jobid, jobname, schedule, active
from cron.job;

-- Historique des exécutions
select jobid, status, start_time, end_time
from cron.job_run_details
where jobname = 'generate-weekly-challenges'
order by start_time desc
limit 10;
```

---

# 🛡️ Sécurité — Filtrage à 2 niveaux

### Niveau 1 — Prompt engineering

Les règles sont intégrées directement dans le prompt. L'IA est instruite de ne jamais générer de contenu dangereux, offensant ou inapproprié.

### Niveau 2 — Filtre côté code

Chaque défi généré est vérifié contre une liste de mots bannis avant insertion en base :

```
dangereux, blessure, escalader, interdit
alcool, drogue, cigarette, fumer
insulte, moque, humilie, raciste, sexiste
acheter, dépenser, payer
jeûne, jeûner, régime strict
```

Tout défi contenant un mot banni est automatiquement éliminé.

---

# ⚙️ Paramètres de génération

- **Modèle** → `llama-3.3-70b-versatile` (Groq)
- **Temperature** → `0.85` (créativité et variété)
- **Max tokens** → `3000` (suffisant pour 20 défis)
- **Fréquence** → 1x par semaine (lundi 3h UTC)
- **Volume** → 20 défis par génération (~80 défis/mois)

---

# ⚠️ Points d'attention

- Les descriptions doivent rester courtes : 1 phrase, 8 mots maximum
- Le `upsert` avec `ignoreDuplicates: true` protège contre les doublons sur `unique(title_fr, title_en)`
- La fonction répond immédiatement et travaille en arrière-plan via `EdgeRuntime.waitUntil`
- Pour modérer avant publication, passer `active: false` dans le code et valider manuellement dans Supabase

---

# 🗂️ Fichiers concernés

```
supabase/functions/
└── generate-challenges/     ← génère et insère les défis via Groq API
```

---

*Wiki MicroDéfis — v1.0 — Mars 2026*