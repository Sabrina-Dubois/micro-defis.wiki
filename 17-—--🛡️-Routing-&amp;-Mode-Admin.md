# 1. Architecture générale

Le système de protection des pages repose sur 3 éléments qui travaillent ensemble :

> 🗄️ Supabase (`user_profiles`) — stocke le rôle `is_admin` de chaque utilisateur
>
> 🔐 Router Guard (`beforeEach`) — vérifie les droits avant chaque navigation
>
> 🧭 Vue Router (`meta`) — déclare si une route est protégée ou non

Flux complet :

> Utilisateur navigue vers `/admin`
> → `beforeEach` vérifie la session Supabase
> → récupère `is_admin` dans `user_profiles`
> → si `false` ou absent → redirige vers `/daily`
> → si `true` → accès autorisé ✅

---

# 2. Colonne `is_admin` dans Supabase

La colonne `is_admin` est ajoutée à la table `user_profiles`. Elle est `false` par défaut pour tous les utilisateurs.

**SQL à exécuter dans Supabase → SQL Editor**

```sql
-- Ajouter la colonne is_admin
ALTER TABLE public.user_profiles
ADD COLUMN IF NOT EXISTS is_admin BOOLEAN NOT NULL DEFAULT false;

-- Se donner les droits admin (remplacer l'email)
UPDATE public.user_profiles
SET is_admin = true
WHERE user_id = (
  SELECT id FROM auth.users WHERE email = 'TON_EMAIL@gmail.com'
);
```

> ⚠️ **Important :** Ton `user_id` se trouve dans Supabase → **Authentication → Users**.
> Un seul compte admin est suffisant pour une app de cette taille.

---

# 3. Déclaration des routes

Chaque route peut avoir des `meta` qui définissent les droits d'accès nécessaires.

| Meta | Valeur | Effet |
|---|---|---|
| `requiresAuth` | `true` | L'utilisateur doit être connecté |
| `requiresAdmin` | `true` | L'utilisateur doit avoir `is_admin = true` |
| *(aucun meta)* | — | Page publique, accessible à tous |

**Exemples**

```js
// Page publique
{ path: "/landing", component: Landing }

// Page connecté requis
{ path: "/daily", component: DailyChallenge, meta: { requiresAuth: true } }

// Page admin requis
{ path: "/admin", component: AdminDashboard, meta: { requiresAuth: true, requiresAdmin: true } }
```

---

# 4. Guard de navigation (`beforeEach`)

Le guard s'exécute **avant chaque changement de page**. Il suit 6 étapes dans l'ordre :

```
1. Récupère la session Supabase → connecté ou pas ?
2. Connecté + tente /login  → redirige vers /daily
3. Connecté + tente /       → redirige vers /daily
4. requiresAuth + non connecté → redirige vers /login
5. requiresAdmin + connecté → vérifie is_admin dans Supabase
   └── is_admin = false → redirige vers /daily
   └── is_admin = true  → laisse passer ✅
6. Tout OK → laisse passer ✅
```

**Code complet du guard**

```js
router.beforeEach(async (to) => {
  const { data } = await supabase.auth.getSession();
  const isAuthed = !!data.session;
  const fromLogout = to.query?.logged_out === "1";

  if (to.path === "/login" && isAuthed && !fromLogout) return "/daily";
  if (to.path === "/" && isAuthed) return "/daily";
  if (to.meta.requiresAuth && !isAuthed) {
    return { path: "/login", query: { redirect: to.fullPath } };
  }

  if (to.meta.requiresAdmin && isAuthed) {
    const { data: profile } = await supabase
      .from("user_profiles")
      .select("is_admin")
      .eq("user_id", data.session.user.id)
      .single();

    if (!profile?.is_admin) return "/daily";
  }

  return true;
});
```

> ⚠️ **Pourquoi dans le router et pas dans le store ?**
> Le guard s'exécute immédiatement à chaque navigation, avant que les stores
> soient chargés. C'est plus fiable et plus sécurisé.

---

## 5. Tableau récapitulatif des routes

| Route | Auth requise | Admin requis | Redirection si refus |
|-------|--------------|--------------|----------------------|
| `/`   | ❌           |  ❌          | —                    |
| `/landing` | ❌ | ❌ | — |
| `/login` | ❌ | ❌ | `/daily` si déjà connecté |
| `/premium` | ❌ | ❌ | — |
| `/daily` | ✅ | ❌ | `/login` |
| `/calendar` | ✅ | ❌ | `/login` |
| `/leaderboard` | ✅ | ❌ | `/login` |
| `/profile` | ✅ | ❌ | `/login` |
| `/settings` | ✅ | ❌ | `/login` |
| `/admin` | ✅ | ✅ | `/daily` |

---

# 6. Checklist déploiement

**✅ Fait**

- Colonne `is_admin` ajoutée à `user_profiles`
- Compte admin créé via SQL
- Route `/admin` déclarée avec `meta: { requiresAdmin: true }`
- Guard `beforeEach` mis à jour avec la vérification admin

**🔜 À faire**

- Brancher les vraies données Supabase dans le dashboard admin (remplacer les données hardcodées)
- Ajouter la RLS policy admin quand les requêtes globales seront nécessaires
- Ajouter un lien vers `/admin` dans le menu (visible uniquement si `is_admin = true`)

