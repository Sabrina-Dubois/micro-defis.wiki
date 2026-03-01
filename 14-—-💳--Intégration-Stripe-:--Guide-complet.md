# Vue d'ensemble

Stripe est le service de paiement utilisé pour gérer les abonnements Premium. Il est gratuit jusqu'au premier encaissement, puis prend 1,5% + 0,25€ par transaction (cartes européennes).

---

# 🗺️ Flux de paiement

```
User clique "Commencer l'essai gratuit"
        ↓
Frontend appelle l'Edge Function create-checkout-session
        ↓
Edge Function crée une session Stripe Checkout
        ↓
User est redirigé vers checkout.stripe.com
        ↓
User paie (ou démarre l'essai gratuit)
        ↓
Stripe redirige vers /premium/success
        ↓
Stripe envoie un webhook à stripe-webhook
        ↓
BDD mise à jour : premium = true, stripe_customer_id = cus_xxx
```

---

# Étape 1 — Créer un compte Stripe

1. Va sur [[stripe.com](https://stripe.com/)](https://stripe.com)
2. Crée un compte avec l'email de l'app
3. Reste en **mode test** pour commencer
4. Récupère les clés API dans **Développeurs → Clés API** :
   - `pk_test_...` → clé publique (frontend)
   - `sk_test_...` → clé secrète (backend uniquement, ne jamais exposer)

---

# Étape 2 — Créer les produits dans Stripe

Dans **Catalogue de produits → Créer un produit** :

- **Nom** → `Pass Premium MicroDéfis`
- **Description** → `Accès illimité à tous les défis, niveaux et catégories`

Ajouter 3 prix sur ce produit :

- Hebdomadaire → `0,99€` / semaine
- Mensuel → `2,99€` / mois
- Annuel → `19,99€` / an

Noter les **Price IDs** (`price_xxx`) — ils sont nécessaires dans le code.

**Price IDs actuels (mode test) :**
- Hebdomadaire → `price_1T5wQm0RO76mTnK8wrrGXcqC`
- Mensuel → `price_1T5wSZ0RO76mTnK8GTUcXtFi`
- Annuel → `price_1T5wSZ0RO76mTnK8vuu68C8Q`

> ⚠️ Ces IDs sont ceux du mode test. En production tu auras des IDs différents.

---

# Étape 3 — Configurer les variables d'environnement

**Dans `.env` (app Vue) :**
```
VITE_STRIPE_PUBLIC_KEY=pk_test_xxx
VITE_STRIPE_PRICE_WEEKLY=price_1T5wQm0RO76mTnK8wrrGXcqC
VITE_STRIPE_PRICE_MONTHLY=price_1T5wSZ0RO76mTnK8GTUcXtFi
VITE_STRIPE_PRICE_YEARLY=price_1T5wSZ0RO76mTnK8vuu68C8Q
```

**Dans Supabase → Settings → Secrets :**
```
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_PUBLIC_KEY=pk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx  (obtenu à l'étape 5)
```

> ⚠️ Ne jamais mettre `sk_test_xxx` dans `.env` avec `VITE_` — elle serait visible dans le navigateur.

---

# Étape 4 — Edge Function `create-checkout-session`

Créée dans Supabase → **Edge Functions → Deploy new function → Via editor**.

**Rôle :** reçoit le `priceId`, `userId` et `email`, crée une session Stripe Checkout et retourne l'URL de paiement.

**JWT → désactivé** (Verify JWT → OFF dans les settings de la fonction).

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

---

# Étape 5 — Configurer le Webhook dans Stripe

1. Va dans **Développeurs → Webhooks → Ajouter un endpoint**
2. **URL** → `https://ton-projet.supabase.co/functions/v1/stripe-webhook`
3. **Événements à écouter** :
   - `customer.subscription.created`
   - `customer.subscription.updated`
   - `customer.subscription.deleted`
4. Copie le **Webhook Secret** (`whsec_...`) et ajoute-le dans les Secrets Supabase

---

# Étape 6 — Edge Function `stripe-webhook`

Créée dans Supabase → **Edge Functions → Deploy new function → Via editor**.

**Rôle :** reçoit les événements Stripe, vérifie la signature, et met à jour `user_profiles` en BDD.

**JWT → désactivé** (Verify JWT → OFF).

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

---

# Étape 7 — Tester en mode sandbox

**Carte de test Stripe :**
- Numéro → `4242 4242 4242 4242`
- Date → n'importe quelle date future (ex: `12/28`)
- CVC → n'importe quoi (ex: `123`)

**Vérifier que le webhook a bien fonctionné :**
```sql
select user_id, premium, stripe_customer_id
from public.user_profiles
where user_id = 'ton-user-id';
```

Tu dois voir `premium = true` et `stripe_customer_id = cus_xxx`.

---

# 🖥️ Option CLI — Stripe CLI

Si tu préfères travailler depuis le terminal, voici l'équivalent de chaque étape via le CLI Stripe.

### Installation

```bash
brew install stripe/stripe-cli/stripe
```

### Connexion

```bash
stripe login
```

## Créer un produit et ses prix

```bash
# Créer le produit
stripe products create \
  --name="Pass Premium MicroDéfis" \
  --description="Accès illimité à tous les défis, niveaux et catégories"

# Créer le prix hebdomadaire (récupère product_id depuis la commande précédente)
stripe prices create \
  --product=prod_xxx \
  --unit-amount=99 \
  --currency=eur \
  --recurring[interval]=week

# Créer le prix mensuel
stripe prices create \
  --product=prod_xxx \
  --unit-amount=299 \
  --currency=eur \
  --recurring[interval]=month

# Créer le prix annuel
stripe prices create \
  --product=prod_xxx \
  --unit-amount=1999 \
  --currency=eur \
  --recurring[interval]=year
```

## Écouter les webhooks en local

Le CLI Stripe permet de recevoir les webhooks Stripe directement sur ton ordi en local, sans avoir besoin d'une URL publique.

```bash
stripe listen --forward-to http://localhost:54321/functions/v1/stripe-webhook
```

Le CLI affiche alors un `whsec_...` temporaire à utiliser dans ton `.env` local pour tester.

## Déclencher un événement de test manuellement

```bash
# Simuler un abonnement créé
stripe trigger customer.subscription.created

# Simuler un abonnement supprimé
stripe trigger customer.subscription.deleted
```

## Lister les produits et prix

```bash
stripe products list
stripe prices list
```

## Différence Dashboard vs CLI

- **Dashboard** → plus visuel, idéal pour commencer et configurer
- **CLI** → plus rapide pour tester les webhooks en local, pas besoin d'URL publique

---

# Étape 8 — Passer en production

1. Activer le compte Stripe réel (renseigner IBAN pour recevoir les virements)
2. Remplacer les clés `pk_test_` / `sk_test_` par `pk_live_` / `sk_live_`
3. Recréer les produits en mode live (les Price ID changent)
4. Reconfigurer le webhook avec l'URL de prod et le nouveau `whsec_`
5. Mettre à jour les variables d'environnement Vercel et les Secrets Supabase
6. Tester avec une vraie carte avant de lancer 🚀

---

# ⚠️ Points d'attention

- Ne jamais exposer `sk_live_` ou `sk_test_` côté frontend
- Toujours vérifier la signature du webhook (déjà fait dans le code)
- Le `premium = true` ne doit être posé que par le webhook, jamais directement depuis le frontend
- Tester tous les cas : paiement réussi, refusé, annulation, fin d'abonnement

---

# 🗂️ Fichiers concernés

```
src/
├── views/
│   ├── Premium.vue              ← startTrial() appelle create-checkout-session
│   └── PremiumSuccess.vue       ← page de confirmation après paiement
└── router/
    └── index.js                 ← route /premium/success

supabase/functions/
├── create-checkout-session/     ← crée la session Stripe
└── stripe-webhook/              ← reçoit les événements Stripe
```

---

*Wiki MicroDéfis — v1.0 — Mars 2026*