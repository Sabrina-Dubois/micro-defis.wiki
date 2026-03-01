# 🏗️ 02 — Architecture générale

## Stack technique

- **Vue 3 + Vite** → Frontend
- **Vuetify** → Interface utilisateur
- **Pinia** → Gestion d'état
- **Supabase** → Base de données + Auth + Edge Functions
- **Stripe** → Paiements et abonnements premium
- **Web Push + VAPID** → Notifications push
- **Vercel** → Hébergement frontend

---

## 🗺️ Schéma global

```
Utilisateur (PWA)
      ↓
  Vue 3 + Vuetify
      ↓
  Pinia (stores)
      ↓
  Supabase (Auth + BDD + Edge Functions)
      ↓
  Stripe (premium) / Web Push (notifications)
```

---

## 🔑 Principe global

```
load → store → affichage → action → update store → sync BDD
```

Les données viennent toujours de Supabase, transitent par les stores Pinia, et sont affichées par les vues. Les vues ne parlent **jamais** directement à Supabase.

---

## 🗂️ Séparation des responsabilités

- `services/` → parle à Supabase directement
- `stores/` → état global et logique métier
- `views/` → affichage uniquement, appelle les stores
- `components/` → composants réutilisables

---

## ☁️ Côté serveur (Supabase)

- **Auth** → gestion des utilisateurs (inscription, connexion)
- **Base de données** → PostgreSQL avec RLS (Row Level Security)
- **Edge Functions** → fonctions serverless (Stripe, notifications)
- **pg_cron** → tâches planifiées (envoi des notifications)

---

*Wiki MicroDéfis — v1.0 — Mars 2026*