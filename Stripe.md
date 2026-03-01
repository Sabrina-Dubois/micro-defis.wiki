
> Document de référence complet pour comprendre et maintenir l'architecture de MicroDéfis.
> Rédigé après la mise en place complète de la BDD, du système premium et de l'intégration Stripe.

---

## Table des matières

1. [[Architecture de la base de données](https://claude.ai/chat/fdf2e27c-2fee-4316-a373-0c1457fb2553#1-architecture-de-la-base-de-donn%C3%A9es)](#1-architecture-de-la-base-de-données)
2. [[Logique Premium](https://claude.ai/chat/fdf2e27c-2fee-4316-a373-0c1457fb2553#2-logique-premium)](#2-logique-premium)
3. [[Script SQL — Migration complète](https://claude.ai/chat/fdf2e27c-2fee-4316-a373-0c1457fb2553#3-script-sql--migration-compl%C3%A8te)](#3-script-sql--migration-complète)
4. [[Intégration Stripe](https://claude.ai/chat/fdf2e27c-2fee-4316-a373-0c1457fb2553#4-int%C3%A9gration-stripe)](#4-intégration-stripe)
5. [[Edge Functions Supabase](https://claude.ai/chat/fdf2e27c-2fee-4316-a373-0c1457fb2553#5-edge-functions-supabase)](#5-edge-functions-supabase)
6. [[Variables d'environnement](https://claude.ai/chat/fdf2e27c-2fee-4316-a373-0c1457fb2553#6-variables-denvironnement)](#6-variables-denvironnement)
7. [[Tester le système](https://claude.ai/chat/fdf2e27c-2fee-4316-a373-0c1457fb2553#7-tester-le-syst%C3%A8me)](#7-tester-le-système)
8. [[Guide CLI Supabase](https://claude.ai/chat/fdf2e27c-2fee-4316-a373-0c1457fb2553#8-guide-cli-supabase)](#8-guide-cli-supabase)
9. [[Checklist de déploiement](https://claude.ai/chat/fdf2e27c-2fee-4316-a373-0c1457fb2553#9-checklist-de-d%C3%A9ploiement)](#9-checklist-de-déploiement)

---

## 1. Architecture de la base de données

### Tables principales

| Table | Rôle |
|---|---|
| `categories` | Catégories de défis (Sport, Nature, etc.) |
| `levels` | Niveaux de difficulté (Débutant, Expert, etc.) |
| `challenges` | Les défis eux-mêmes |
| `user_profiles` | Profil de chaque utilisateur + statut premium |
| `user_preferences` | Préférences personnalisées (thème, notifs, catégories favorites) |
| `daily_assignments` | Défis assignés chaque jour à un utilisateur |
| `daily_completions` | Défis complétés par un utilisateur |
| `push_subscriptions` | Abonnements aux notifications push |
| `subscriptions` | Abonnements Stripe (plan, statut, dates) |

### Schéma simplifié

```
auth.users
    └── user_profiles (premium, stripe_customer_id)
            └── user_preferences (pref_category, pref_level)
            └── subscriptions (stripe_subscription_id, status)

categories ──┐
levels       ├── challenges
             └── daily_assignments / daily_completions
```

### Détail des colonnes importantes

**`user_profiles`**
- `premium` (boolean) → `true` si l'utilisateur est abonné Stripe
- `stripe_customer_id` → ID du client dans Stripe (ex: `cus_xxx`), rempli automatiquement par le webhook

**`user_preferences`**
- `pref_category` (text[]) → catégories favorites choisies par le user premium
- `pref_level` (text[]) → niveaux favoris choisis par le user premium

**`categories`**
- `premium` (boolean) → toutes à `false` — les catégories sont gratuites, le premium est géré uniquement par les niveaux

**`levels`**
- `Débutant 🌱` → `premium = false` (gratuit)
- `Intermédiaire ⚡️`, `Difficile 💪`, `Expert 💀` → `premium = true`

---

## 2. Logique Premium

### Qui voit quoi ?

| Utilisateur | Défis visibles | Peut choisir ses catégories | Peut choisir ses niveaux |
|---|---|---|---|
| Gratuit | Débutant uniquement | ❌ | ❌ |
| Premium | Tous les niveaux | ✅ | ✅ |

### Comment le premium est activé ?

1. L'utilisateur clique sur "Commencer l'essai gratuit" dans l'app
2. Il est redirigé vers Stripe Checkout
3. Il paie (ou démarre l'essai gratuit de 7 jours)
4. Stripe envoie un webhook à l'Edge Function `stripe-webhook`
5. La fonction met `premium = true` dans `user_profiles`
6. Le `stripe_customer_id` est aussi enregistré pour les futurs webhooks

### Comment le premium est désactivé ?

Quand l'abonnement Stripe est annulé ou expiré, Stripe envoie un événement `customer.subscription.deleted` au webhook, qui remet `premium = false`.

### Fonction SQL `user_is_premium()`

Cette fonction est utilisée dans les règles RLS pour filtrer les défis :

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

## 3. Script SQL — Migration complète

Le script de migration est **idempotent** — tu peux le rejouer autant de fois que tu veux sans perdre de données.

### Ce qu'il ne fait PAS
- ❌ Pas de `DROP TABLE`
- ❌ Pas de `TRUNCATE`
- ❌ Pas de `DELETE` sur les données utilisateurs

### Ce qu'il fait
- ✅ Crée les tables si elles n'existent pas (`CREATE TABLE IF NOT EXISTS`)
- ✅ Ajoute les colonnes manquantes (`ALTER TABLE ADD COLUMN IF NOT EXISTS`)
- ✅ Recrée les triggers et policies proprement (`DROP ... IF EXISTS` puis `CREATE`)
- ✅ Insère les catégories et niveaux de base sans écraser (`ON CONFLICT DO UPDATE`)
- ✅ Supprime uniquement les doublons accidentels dans `daily_assignments`

### Rejouer le script

1. Va dans **Supabase → SQL Editor**
2. Colle le script complet
3. Clique sur **Run**
4. Aucune donnée ne sera perdue ✅

---

## 4. Intégration Stripe

### Produits créés dans Stripe

| Plan | Prix | Récurrence | Price ID |
|---|---|---|---|
| Hebdomadaire | 0,99€ | Semaine | `price_1T5wQm0RO76mTnK8wrrGXcqC` |
| Mensuel | 2,99€ | Mois | `price_1T5wSZ0RO76mTnK8GTUcXtFi` |
| Annuel | 19,99€ | An | `price_1T5wSZ0RO76mTnK8vuu68C8Q` |

> ⚠️ Ces IDs sont ceux du **mode test**. En production tu auras des IDs différents.

### Essai gratuit

Tous les plans ont **7 jours d'essai gratuit** configurés dans l'Edge Function `create-checkout-session`.

### Flux de paiement

```
User clique "Commencer l'essai gratuit"
        ↓
App appelle l'Edge Function create-checkout-session
        ↓
Edge Function crée une session Stripe Checkout
        ↓
User est redirigé vers checkout.stripe.com
        ↓
User paie (ou démarre l'essai)
        ↓
Stripe redirige vers /premium/success
        ↓
Stripe envoie un webhook à stripe-webhook
        ↓
BDD mise à jour : premium = true, stripe_customer_id = cus_xxx
```

### Webhook Stripe configuré

**URL :** `https://[ton-projet].supabase.co/functions/v1/stripe-webhook`

**Événements écoutés :**
- `customer.subscription.created` → active le premium
- `customer.subscription.updated` → met à jour le statut
- `customer.subscription.deleted` → désactive le premium

---

## 5. Edge Functions Supabase

### `create-checkout-session`

**Rôle :** Crée une session de paiement Stripe et retourne l'URL de checkout.

**Appelée depuis :** `PremiumPage.vue` via `supabase.functions.invoke()`

**Paramètres reçus :**
```json
{
  "priceId": "price_xxx",
  "userId": "uuid-du-user",
  "email": "email@exemple.com"
}
```

**Retourne :**
```json
{
  "url": "https://checkout.stripe.com/..."
}
```

**Code complet :**
```typescript
Deno.serve(async (req) => {
  if (req.method === "OPTIONS") {
    return new Response(null, {
      headers: {
        "Access-Control-Allow-Origin": "*",
        "Access-Control-Allow-Methods": "POST, OPTIONS",
        "Access-Control-Allow-Headers": "authorization, x-client-info, apikey, content-type",
      },
    });
  }

  try {
    const { priceId, userId, email } = await req.json();
    const stripeKey = Deno.env.get("STRIPE_SECRET_KEY") ?? "";
    const origin = req.headers.get("origin") ?? "http://localhost:5173";

    const response = await fetch("https://api.stripe.com/v1/checkout/sessions", {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${stripeKey}`,
        "Content-Type": "application/x-www-form-urlencoded",
      },
      body: new URLSearchParams({
        "mode": "subscription",
        "payment_method_types[0]": "card",
        "line_items[0][price]": priceId,
        "line_items[0][quantity]": "1",
        "subscription_data[trial_period_days]": "7",
        "subscription_data[metadata][user_id]": userId,
        "customer_email": email,
        "success_url": `${origin}/premium/success`,
        "cancel_url": `${origin}/premium`,
      }),
    });

    const session = await response.json();
    if (!session.url) throw new Error(session.error?.message ?? "Erreur Stripe");

    return new Response(JSON.stringify({ url: session.url }), {
      headers: { "Content-Type": "application/json", "Access-Control-Allow-Origin": "*" },
      status: 200,
    });
  } catch (err) {
    return new Response(JSON.stringify({ error: err.message }), {
      headers: { "Content-Type": "application/json", "Access-Control-Allow-Origin": "*" },
      status: 400,
    });
  }
});
```

> ⚠️ **Important :** Le JWT doit être **désactivé** pour cette fonction (Verify JWT → OFF dans les settings de la fonction).

---

### `stripe-webhook`

**Rôle :** Reçoit les événements Stripe et met à jour la BDD.

**Appelée depuis :** Stripe automatiquement après chaque événement d'abonnement.

**Code complet :**
```typescript
Deno.serve(async (req) => {
  if (req.method === "OPTIONS") {
    return new Response(null, {
      headers: {
        "Access-Control-Allow-Origin": "*",
        "Access-Control-Allow-Methods": "POST, OPTIONS",
        "Access-Control-Allow-Headers": "authorization, x-client-info, apikey, content-type, stripe-signature",
      },
    });
  }

  const signature = req.headers.get("stripe-signature") ?? "";
  const body = await req.text();
  const webhookSecret = Deno.env.get("STRIPE_WEBHOOK_SECRET") ?? "";

  const parts = signature.split(",").reduce((acc, part) => {
    const [key, value] = part.split("=");
    acc[key] = value;
    return acc;
  }, {} as Record<string, string>);

  const timestamp = parts["t"];
  const expectedSig = parts["v1"];
  const payload = `${timestamp}.${body}`;

  const key = await crypto.subtle.importKey(
    "raw",
    new TextEncoder().encode(webhookSecret),
    { name: "HMAC", hash: "SHA-256" },
    false,
    ["sign"]
  );
  const signatureBytes = await crypto.subtle.sign("HMAC", key, new TextEncoder().encode(payload));
  const computedSig = Array.from(new Uint8Array(signatureBytes))
    .map(b => b.toString(16).padStart(2, "0"))
    .join("");

  if (computedSig !== expectedSig) {
    return new Response("Invalid signature", { status: 400 });
  }

  const event = JSON.parse(body);
  const subscription = event.data.object;
  const userId = subscription.metadata?.user_id;
  const customerId = subscription.customer;

  if (!userId) {
    return new Response("No user_id in metadata", { status: 400 });
  }

  const { createClient } = await import("https://esm.sh/@supabase/supabase-js@2");
  const supabase = createClient(
    Deno.env.get("SUPABASE_URL") ?? "",
    Deno.env.get("SUPABASE_SERVICE_ROLE_KEY") ?? ""
  );

  if (event.type === "customer.subscription.created" || event.type === "customer.subscription.updated") {
    const isActive = subscription.status === "active" || subscription.status === "trialing";
    await supabase
      .from("user_profiles")
      .update({ premium: isActive, stripe_customer_id: customerId })
      .eq("user_id", userId);
  }

  if (event.type === "customer.subscription.deleted") {
    await supabase
      .from("user_profiles")
      .update({ premium: false })
      .eq("user_id", userId);
  }

  return new Response(JSON.stringify({ received: true }), {
    headers: { "Content-Type": "application/json" },
    status: 200,
  });
});
```

> ⚠️ **Important :** Le JWT doit être **désactivé** pour cette fonction aussi (Verify JWT → OFF).

---

## 6. Variables d'environnement

### Dans ton fichier `.env` (app Vue)

```dotenv
# Supabase
VITE_SUPABASE_URL=https://xxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJxxx

# Stripe (clés publiques uniquement côté app)
VITE_STRIPE_PUBLIC_KEY=pk_test_xxx
VITE_STRIPE_PRICE_WEEKLY=price_1T5wQm0RO76mTnK8wrrGXcqC
VITE_STRIPE_PRICE_MONTHLY=price_1T5wSZ0RO76mTnK8GTUcXtFi
VITE_STRIPE_PRICE_YEARLY=price_1T5wSZ0RO76mTnK8vuu68C8Q
```

> ⚠️ Ne jamais mettre la clé secrète Stripe (`sk_test_xxx`) dans le `.env` avec `VITE_` — elle serait visible dans le navigateur !

### Dans Supabase Secrets (Edge Functions)

Va dans **Supabase → Settings → Edge Functions → Secrets** et ajoute :

| Nom | Valeur |
|---|---|
| `STRIPE_SECRET_KEY` | `sk_test_xxx` |
| `STRIPE_PUBLIC_KEY` | `pk_test_xxx` |
| `STRIPE_WEBHOOK_SECRET` | `whsec_xxx` (depuis Stripe → Développeurs → Webhooks) |

Les variables `SUPABASE_URL` et `SUPABASE_SERVICE_ROLE_KEY` sont automatiquement disponibles dans les Edge Functions, pas besoin de les ajouter.

---

## 7. Tester le système

### Tester un paiement Stripe (mode test)

Utilise cette carte de test dans la page de checkout Stripe :

| Champ | Valeur |
|---|---|
| Numéro de carte | `4242 4242 4242 4242` |
| Date d'expiration | N'importe quelle date future (ex: `12/28`) |
| CVC | N'importe quoi (ex: `123`) |
| Nom | N'importe quoi |

### Vérifier que le premium est activé

Après un paiement test, colle ça dans le SQL Editor :

```sql
select user_id, premium, stripe_customer_id
from public.user_profiles
where user_id = 'ton-user-id';
```

Tu dois voir `premium = true` et `stripe_customer_id = cus_xxx`.

### Remettre un user en mode gratuit (pour retester)

```sql
update public.user_profiles
set premium = false, stripe_customer_id = null
where user_id = 'ton-user-id';
```

### Vérifier les préférences sauvegardées

```sql
select pref_category, pref_level
from public.user_preferences
where user_id = 'ton-user-id';
```

### Vérifier les défis et leur niveau

```sql
select c.title_fr, l.name as niveau, l.premium as niveau_premium
from public.challenges c
left join public.levels l on l.id = c.level_id
limit 10;
```

---

## 8. Guide CLI Supabase

Si tu veux utiliser le CLI Supabase au lieu du site web, voici comment faire.

### Installation

```bash
brew install supabase/tap/supabase
```

### Connexion

```bash
supabase login
```

### Lier ton projet

```bash
supabase link --project-ref ton-project-ref
```

Le project ref se trouve dans **Supabase → Settings → General**.

### Créer une Edge Function

```bash
supabase functions new create-checkout-session
```

Ça crée un fichier sur ton ordi :
```
supabase/functions/create-checkout-session/index.ts
```

Tu ouvres ce fichier dans VS Code, tu colles le code, et tu déploies.

### Déployer une Edge Function

```bash
supabase functions deploy create-checkout-session
```

### Déployer toutes les functions

```bash
supabase functions deploy
```

### Ajouter des secrets via CLI

```bash
supabase secrets set STRIPE_SECRET_KEY=sk_test_xxx
supabase secrets set STRIPE_WEBHOOK_SECRET=whsec_xxx
```

### Voir les logs d'une function

```bash
supabase functions logs create-checkout-session
```

### Tester une function en local

```bash
supabase functions serve create-checkout-session
```

Puis dans un autre terminal :

```bash
curl -X POST http://localhost:54321/functions/v1/create-checkout-session \
  -H "Content-Type: application/json" \
  -d '{"priceId": "price_xxx", "userId": "uuid", "email": "test@test.com"}'
```

### Différence Site vs CLI

| | Site Supabase | CLI |
|---|---|---|
| Écrire le code | Dans le navigateur | Dans VS Code |
| Tester en local | ❌ | ✅ |
| Voir les logs | Dans le dashboard | Dans le terminal |
| Rapidité | Plus rapide pour commencer | Plus rapide sur le long terme |
| Recommandé pour | Débuter | Projets avancés |

---

## 9. Checklist de déploiement

Avant de passer en production, vérifie tout ça :

### Stripe

- [ ] Créer les mêmes produits en mode **production** (pas test)
- [ ] Récupérer les nouveaux `price_id` de production
- [ ] Créer un nouveau webhook en mode production avec l'URL de prod
- [ ] Récupérer le nouveau `whsec_xxx` de production

### Variables d'environnement

- [ ] Mettre les clés Stripe de **production** dans `.env`
- [ ] Mettre les clés Stripe de **production** dans les Secrets Supabase

### Supabase

- [ ] Rejouer le script SQL sur la base de prod
- [ ] Vérifier que les Edge Functions sont déployées
- [ ] Vérifier que le JWT est désactivé sur les deux fonctions
- [ ] Tester un vrai paiement en production

### App

- [ ] Mettre à jour les `price_id` dans `.env` avec les IDs de production
- [ ] Vérifier que la route `/premium/success` existe dans le router
- [ ] Tester le flux complet une fois en production

---

*Document créé le 01/03/2026 — MicroDéfis v1.0*