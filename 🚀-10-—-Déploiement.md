# 🌐 Déployer sur Vercel

## Étape 1 — Créer un compte Vercel

Va sur [[vercel.com](https://vercel.com/)](https://vercel.com) et crée un compte gratuit en te connectant avec ton compte GitHub.

---

## Étape 2 — Importer le projet

1. Dans le dashboard Vercel, clique sur **"Add New Project"**
2. Sélectionne ton repo GitHub `microdefis`
3. Vercel détecte automatiquement que c'est un projet **Vite**
4. Laisse les paramètres par défaut :
   - **Framework Preset** → Vite
   - **Build Command** → `npm run build`
   - **Output Directory** → `dist`

---

## Étape 3 — Configurer les variables d'environnement

Avant de déployer, ajoute toutes les variables d'environnement dans Vercel → **Settings → Environment Variables** :

```
VITE_SUPABASE_URL=https://xxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJxxx
VITE_VAPID_PUBLIC_KEY=ta_cle_vapid_publique
VITE_STRIPE_PUBLIC_KEY=pk_live_xxx
VITE_STRIPE_PRICE_WEEKLY=price_xxx
VITE_STRIPE_PRICE_MONTHLY=price_xxx
VITE_STRIPE_PRICE_YEARLY=price_xxx
```

> ⚠️ Ne jamais mettre de clé secrète (`sk_` ou `whsec_`) dans les variables Vercel — ces clés ne vont que dans les Secrets Supabase.

---

## Étape 4 — Déployer

Clique sur **"Deploy"**. Vercel build et déploie l'app. Tu obtiens une URL publique du type `microdefis.vercel.app`.

---

## Étape 5 — Déploiements automatiques

À partir de maintenant, chaque `git push` sur la branche `main` déclenche automatiquement un nouveau déploiement sur Vercel. Aucune action manuelle nécessaire.

---

## Étape 6 — Configurer un domaine personnalisé (optionnel)

Dans Vercel → **Settings → Domains**, tu peux ajouter ton propre nom de domaine (ex: `microdefis.app`).

---

# ✅ Checklist avant la mise en production

**Supabase**
- [ ] Rejouer le script SQL de migration
- [ ] Vérifier que les Edge Functions sont déployées
- [ ] Vérifier que le JWT est désactivé sur `create-checkout-session` et `stripe-webhook`
- [ ] Configurer les secrets Stripe de production dans Supabase Secrets
- [ ] Vérifier que pg_cron est actif pour les notifications

**Stripe**
- [ ] Créer les produits en mode production
- [ ] Récupérer les nouveaux `price_id` de production
- [ ] Créer un webhook en mode production avec l'URL de prod
- [ ] Récupérer le nouveau `whsec_xxx` de production

**Vercel**
- [ ] Toutes les variables d'environnement de production sont configurées
- [ ] Le déploiement s'est terminé sans erreur
- [ ] Tester la route `/premium/success` en prod
- [ ] Tester un vrai paiement Stripe en production

---

*Wiki MicroDéfis — v1.0 — Mars 2026*