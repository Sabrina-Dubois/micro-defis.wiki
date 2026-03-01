# Tables principales

- `categories` → catégories de défis (Sport, Nature, Mental...)
- `levels` → niveaux de difficulté (Débutant, Intermédiaire, Expert...)
- `challenges` → les défis eux-mêmes
- `user_profiles` → profil de chaque utilisateur + statut premium
- `user_preferences` → préférences personnalisées (thème, notifs, catégories favorites)
- `daily_assignments` → défis assignés chaque jour à un utilisateur
- `daily_completions` → défis complétés par un utilisateur
- `push_subscriptions` → abonnements aux notifications push
- `subscriptions` → abonnements Stripe (plan, statut, dates)

---

# 🔗 Relations

```
auth.users
    └── user_profiles (premium, stripe_customer_id)
            └── user_preferences (pref_category, pref_level)
            └── subscriptions (stripe_subscription_id, status)

categories ──┐
levels       ├── challenges
             └── daily_assignments / daily_completions
```

---

# 📋 Détail des colonnes importantes

## `user_profiles`
- `user_id` → référence `auth.users`
- `username` → nom d'affichage
- `avatar_emoji` → avatar choisi
- `lang` → langue préférée (`fr` ou `en`)
- `premium` → `true` si abonné Stripe
- `stripe_customer_id` → ID client Stripe (ex: `cus_xxx`), rempli par le webhook

## `user_preferences`
- `pref_category` → catégories favorites choisies par le user premium (tableau)
- `pref_level` → niveaux favoris choisis par le user premium (tableau)
- `notifications_enabled` → notifications activées ou non
- `reminder_time` → heure de rappel (format `HH:MM`)
- `language` → langue active
- `theme` → thème actif

## `categories`
- `premium` → toutes à `false` — les catégories sont gratuites
- Le premium est géré uniquement par les niveaux

## `levels`
- `Débutant 🌱` → `premium = false` (gratuit)
- `Intermédiaire ⚡️` → `premium = true`
- `Difficile 💪` → `premium = true`
- `Expert 💀` → `premium = true`

## `daily_assignments`
- Contrainte unique sur `(user_id, day)` → un seul défi par jour par utilisateur
- `challenge_id` → référence le défi assigné

## `push_subscriptions`
- `subscription` → objet PushSubscription sérialisé en JSON
- `reminder_time` → heure en UTC
- `reminder_time_local` → heure dans le fuseau de l'utilisateur
- `timezone` → fuseau horaire (ex: `Europe/Paris`)

---

# 🔒 Sécurité — RLS (Row Level Security)

RLS est activé sur toutes les tables. Chaque utilisateur ne peut voir et modifier que ses propres données.

**Règle générale :**
```sql
using (auth.uid() = user_id)
```

**Exception pour les défis :**
Les défis premium ne sont visibles que par les utilisateurs premium, via la fonction `user_is_premium()` :

```sql
create or replace function public.user_is_premium()
returns boolean
language sql
stable
as $$
  select exists (
    select 1
    from public.user_profiles
    where user_id = auth.uid()
      and premium = true
  );
$$;
```

---

# 🔄 Script de migration

Le script SQL est **idempotent** — tu peux le rejouer autant de fois que tu veux sans perdre de données.

**Ce qu'il ne fait PAS :**
- ❌ Pas de `DROP TABLE`
- ❌ Pas de `TRUNCATE`
- ❌ Pas de `DELETE` sur les données utilisateurs

**Ce qu'il fait :**
- ✅ Crée les tables si elles n'existent pas (`CREATE TABLE IF NOT EXISTS`)
- ✅ Ajoute les colonnes manquantes (`ALTER TABLE ADD COLUMN IF NOT EXISTS`)
- ✅ Recrée les triggers et policies proprement
- ✅ Insère les catégories et niveaux de base sans écraser (`ON CONFLICT DO UPDATE`)
- ✅ Supprime uniquement les doublons accidentels dans `daily_assignments`

**Pour rejouer le script :**
1. Va dans Supabase → SQL Editor
2. Colle le script complet
3. Clique sur Run
4. Aucune donnée ne sera perdue ✅

---

# 🧪 Requêtes utiles

**Vérifier le statut premium d'un user :**
```sql
select user_id, username, premium, stripe_customer_id
from public.user_profiles
where user_id = 'ton-user-id';
```

**Vérifier les préférences :**
```sql
select pref_category, pref_level
from public.user_preferences
where user_id = 'ton-user-id';
```

**Vérifier les défis et leur niveau :**
```sql
select c.title_fr, l.name as niveau, l.premium as niveau_premium
from public.challenges c
left join public.levels l on l.id = c.level_id
limit 10;
```

**Remettre un user en mode gratuit (pour tester) :**
```sql
update public.user_profiles
set premium = false, stripe_customer_id = null
where user_id = 'ton-user-id';
```

---

*Wiki MicroDéfis — v1.0 — Mars 2026*