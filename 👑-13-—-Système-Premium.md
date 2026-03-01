# Principe

Le premium est géré via Stripe. L'activation et la désactivation sont entièrement automatiques grâce aux webhooks — le frontend ne touche jamais directement à `premium = true`.

---

# 🆓 Gratuit vs Premium

**Gratuit**
- Accès aux défis niveau Débutant 🌱 uniquement
- Catégories imposées par l'app
- Pas de choix de niveau

**Premium**
- Accès à tous les niveaux (Intermédiaire ⚡️, Difficile 💪, Expert 💀)
- Choix des catégories préférées
- Choix des niveaux préférés
- 7 jours d'essai gratuit

---

# 🗄️ En base de données

Le statut premium est stocké dans `user_profiles` :

- `premium` (boolean) → `true` si abonné actif
- `stripe_customer_id` → ID client Stripe (ex: `cus_xxx`), rempli automatiquement par le webhook

Les préférences choisies par le user premium sont dans `user_preferences` :

- `pref_category` (text[]) → catégories favorites
- `pref_level` (text[]) → niveaux favoris

Les catégories ont toutes `premium = false` — elles sont gratuites. Le premium est géré uniquement par les niveaux :

- `Débutant 🌱` → `premium = false`
- `Intermédiaire ⚡️` → `premium = true`
- `Difficile 💪` → `premium = true`
- `Expert 💀` → `premium = true`

---

# 🔄 Comment le premium est activé

1. L'utilisateur clique sur "Commencer l'essai gratuit" dans `Premium.vue`
2. L'app appelle l'Edge Function `create-checkout-session`
3. L'Edge Function crée une session Stripe Checkout et retourne une URL
4. L'utilisateur est redirigé vers `checkout.stripe.com`
5. Il paie ou démarre l'essai gratuit de 7 jours
6. Stripe redirige vers `/premium/success`
7. Stripe envoie un webhook à l'Edge Function `stripe-webhook`
8. La fonction met `premium = true` et `stripe_customer_id = cus_xxx` dans `user_profiles`

---

# 🔄 Comment le premium est désactivé

Quand l'abonnement est annulé ou expiré, Stripe envoie un événement `customer.subscription.deleted` au webhook, qui remet automatiquement `premium = false`.

---

# 🔒 Sécurité RLS

La règle RLS sur les défis utilise la fonction `user_is_premium()` pour filtrer ce que voit l'utilisateur :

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

# 🎨 Interface Settings — chips catégories et niveaux

Dans la page `Settings.vue`, les chips de catégories et niveaux se comportent ainsi :

**User gratuit**
- Toutes les chips sont grisées avec 🔒
- Non cliquables

**User premium**
- Toutes les chips sont grises par défaut
- Vertes quand sélectionnées
- Reclique pour désélectionner

---

# 🧪 Tester le système

**Vérifier l'activation en BDD :**
```sql
select user_id, premium, stripe_customer_id
from public.user_profiles
where user_id = 'ton-user-id';
```

**Remettre un user en gratuit pour retester :**
```sql
update public.user_profiles
set premium = false, stripe_customer_id = null
where user_id = 'ton-user-id';
```

---

# 🗂️ Fichiers concernés

```
src/
├── views/
│   ├── Premium.vue          ← page d'abonnement
│   └── PremiumSuccess.vue   ← page de confirmation
├── stores/
│   └── settingsStore.js     ← isPremium computed
└── router/
    └── index.js             ← route /premium/success
```

---

*Wiki MicroDéfis — v1.0 — Mars 2026*