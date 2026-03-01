# 📁 03 — Structure du projet

## Arborescence complète

```
microdefis/
├── public/
│   ├── sw.js                  → Service Worker (PWA + notifications push)
│   └── images/                → Icônes et images statiques
│
├── src/
│   ├── components/            → Composants réutilisables
│   │   └── FlameLoader.vue    → Loader animé
│   │
│   ├── views/                 → Pages principales de l'app
│   │   ├── DailyChallenge.vue → Défi du jour
│   │   ├── Calendar.vue       → Calendrier des completions
│   │   ├── Profile.vue        → Profil utilisateur
│   │   ├── Settings.vue       → Préférences
│   │   ├── Premium.vue        → Page d'abonnement
│   │   ├── PremiumSuccess.vue → Confirmation après paiement
│   │   └── Login.vue          → Connexion / inscription
│   │
│   ├── stores/                → Stores Pinia (état global)
│   │   ├── userStore.js       → Identité utilisateur
│   │   ├── challengeStore.js  → Défi du jour
│   │   ├── statsStore.js      → Streaks, XP, niveau
│   │   └── settingsStore.js   → Préférences + push notifications
│   │
│   ├── services/              → Appels Supabase
│   │   ├── profileService.js  → Auth, profil utilisateur
│   │   ├── settingsService.js → Préférences, push_subscriptions
│   │   ├── challengeService.js→ Défis, assignments, completions
│   │   └── statsService.js    → Statistiques et completions
│   │
│   ├── router/
│   │   └── index.js           → Routes de l'application
│   │
│   ├── lib/
│   │   └── supabase.js        → Configuration du client Supabase
│   │
│   └── assets/                → Images, icônes, styles globaux
│
├── supabase/
│   └── functions/             → Edge Functions Supabase
│       ├── create-checkout-session/ → Crée la session Stripe
│       ├── stripe-webhook/          → Reçoit les événements Stripe
│       └── notifications/           → Envoie les notifications push
│
├── .env                       → Variables d'environnement (ne pas commiter)
├── vite.config.js             → Configuration Vite
└── package.json               → Dépendances du projet
```

---

## 📌 Règles importantes

- Les `views/` n'appellent **jamais** Supabase directement — elles passent par les stores
- Les `services/` ne contiennent **que** des appels Supabase, pas de logique métier
- Le fichier `.env` ne doit **jamais** être commité sur GitHub
- Le `sw.js` doit rester dans `public/` pour être accessible à l'URL racine

---

*Wiki MicroDéfis — v1.0 — Mars 2026*