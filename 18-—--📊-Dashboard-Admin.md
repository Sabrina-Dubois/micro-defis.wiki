# 1. Architecture générale

Le dashboard admin repose sur 4 éléments qui travaillent ensemble :

> 🗄️ Supabase (`user_profiles`, `daily_completions`, `push_subscriptions`, `activity_logs`) — stocke toutes les données
>
> ⚙️ Edge Function (`admin-stats`) — récupère les stats côté serveur en bypassant la RLS
>
> 🔔 Triggers PostgreSQL — logguent automatiquement les événements dans `activity_logs`
>
> 🖥️ `AdminDashboard.vue` — affiche tout sous forme de dashboard

Flux complet :

> Admin navigue vers `/admin`
> - Router vérifie `is_admin = true` dans `user_profiles`
> - `AdminDashboard.vue` s'affiche
> - appelle l'Edge Function `admin-stats`
> - Edge Function récupère toutes les données (bypass RLS)
> - renvoie les stats en JSON
> - dashboard affiche les vraies données 📊

---

# 2. Colonne `is_admin`

La colonne `is_admin` est ajoutée à `user_profiles`. Elle est `false` par défaut.

```sql
-- Ajouter la colonne
ALTER TABLE public.user_profiles
ADD COLUMN IF NOT EXISTS is_admin BOOLEAN NOT NULL DEFAULT false;

-- Se donner les droits admin
UPDATE public.user_profiles
SET is_admin = true
WHERE user_id = (
  SELECT id FROM auth.users WHERE email = 'TON_EMAIL@gmail.com'
);
```

> ⚠️ **Important :** Ne jamais créer de policy RLS qui interroge `user_profiles` pour vérifier `is_admin` depuis `user_profiles` — cela cause une récursion infinie et casse toute l'app.

---

# 3. Protection de la route `/admin`

La vérification admin se fait directement dans le router, pas dans un store.

```js
// Dans router/index.js
router.beforeEach(async (to) => {
  const { data } = await supabase.auth.getSession();
  const isAuthed = !!data.session;

  if (to.meta.requiresAdmin && isAuthed) {
    const { data: profile } = await supabase
      .from("user_profiles")
      .select("is_admin")
      .eq("user_id", data.session.user.id)
      .single();

    if (!profile?.is_admin) return "/daily";
  }
});

// La route
{ path: "/admin", component: AdminDashboard, meta: { requiresAuth: true, requiresAdmin: true } }
```

> ⚠️ **Pourquoi dans le router ?** Le guard s'exécute avant que les stores soient chargés. C'est plus fiable et plus sécurisé.

---

# 4. Icône admin dans la BottomNav

L'icône n'apparaît que si `is_admin = true` dans le store.

```vue
<!-- Dans BottomNav.vue -->
<RouterLink v-if="isAdmin" class="item" to="/admin" active-class="active">
  <v-icon size="40">mdi-shield-crown-outline</v-icon>
</RouterLink>

<script setup>
import { computed } from "vue";
import { useSettingsStore } from "@/stores/settingsStore";
const settingsStore = useSettingsStore();
const isAdmin = computed(() => settingsStore.isAdmin);
</script>
```

Le `isAdmin` est chargé dans `settingsStore.js` → `loadPreferences()` :

```js
const { data: profileData } = await supabase
  .from("user_profiles")
  .select("is_admin")
  .eq("user_id", userStore.userId)
  .single();

isAdmin.value = profileData?.is_admin ?? false;
```

---

# 5. Edge Function `admin-stats`

Fonction serverless déployée sur Supabase. Elle utilise la `service_role_key` qui bypasse la RLS — elle voit donc **toutes** les données de tous les utilisateurs.

**Ce qu'elle calcule :**

- Nouveaux inscrits sur 30 jours + tendance vs 30 jours précédents
- Total premium
- Utilisateurs actifs cette semaine (ont complété un défi)
- Utilisateurs inactifs ce mois
- Répartition free actifs / premium actifs / inactifs
- Inscriptions par semaine sur 4 semaines
- Stats push notifications (taux d'abonnement, total abonnés)
- 10 derniers événements depuis `activity_logs`

**Déploiement :**

Supabase → Edge Functions → `admin-stats` → coller le code → Deploy

> ⚠️ **CORS obligatoire** — sans les headers CORS et la gestion de `OPTIONS`, le navigateur bloque toutes les requêtes.

```typescript
const corsHeaders = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Headers": "authorization, x-client-info, apikey, content-type",
};

Deno.serve(async (req) => {
  if (req.method === "OPTIONS") {
    return new Response("ok", { headers: corsHeaders });
  }
  // ...
  return new Response(JSON.stringify(data), {
    headers: { ...corsHeaders, "Content-Type": "application/json" },
  });
});
```

> ⚠️ **JWT désactivé** — dans Supabase → Edge Functions → `admin-stats` → désactiver "Require JWT" sinon erreur 401.

---

# 6. Table `activity_logs`

Stocke les événements importants de l'app pour la section "Activité récente".

**Structure**

```
id          UUID (clé primaire)
type        TEXT → 'NEW', 'PREM', 'PUSH', 'UNSUB'
text        TEXT → description de l'événement
created_at  TIMESTAMPTZ
```

**RLS activée** — aucune policy → accessible uniquement via l'Edge Function.

**Triggers automatiques**

| Événement | Trigger | Texte inséré |
|---|---|---|
| Nouvel inscrit | `on_new_user_log` | `"Nouvel utilisateur inscrit : username"` |
| Passage premium | `on_new_premium_log` | `"username est passé premium"` |
| Désabonnement push | `on_unsub_push_log` | `"Désabonnement notifications push"` |

---

# 7. Sections du dashboard

| Section | Données | Source |
|---|---|---|
| KPI (4 chiffres) | Inscrits, premium, actifs, inactifs | Edge Function |
| Répartition utilisateurs | Free / Premium / Inactifs | Edge Function |
| Inscriptions hebdo | 4 dernières semaines | Edge Function |
| Push Notifications | Taux abonnement, total abonnés | Edge Function |
| Activité récente | 10 derniers logs | Edge Function + triggers |

---

# 8. Checklist déploiement

**✅ Fait**

- Colonne `is_admin` ajoutée à `user_profiles`
- Compte admin créé via SQL
- Route `/admin` protégée avec `meta: { requiresAdmin: true }`
- Guard `beforeEach` mis à jour
- Icône admin dans `BottomNav.vue` conditionnelle
- `isAdmin` chargé dans `settingsStore.js`
- Edge Function `admin-stats` déployée avec CORS
- JWT désactivé sur l'Edge Function
- Table `activity_logs` créée avec RLS
- Triggers automatiques pour les 3 types d'événements
- Dashboard branché sur les vraies données Supabase
- Ajouter un trigger `PUSH` quand une campagne de notifs est envoyée

**🔜 À faire**

- Brancher le bouton de période (7j / 30j / 3m / 1a) sur les vraies requêtes

- Nettoyer les vieux logs (garder seulement les 30 derniers jours)

