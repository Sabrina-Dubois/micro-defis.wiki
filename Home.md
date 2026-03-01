# 📚 Wiki MicroDéfis

> Documentation technique complète du projet MicroDéfis PWA.
> Dernière mise à jour : Mars 2026

---

## 🗂️ Table des matières

1. 🌟 Présentation du projet
2. 🏗️ Architecture générale
3. 📁 Structure du projet
4. 🧠 Gestion d'état — Stores Pinia
5. 🗄️ Base de données Supabase
6. 📱 Pages & fonctionnalités
7. 🎯 Expérience utilisateur
8. 📲 PWA
9. 🔄 Migration vers Pinia
10. 🚀 Déploiement
11. 🔔 Push Notifications
12. 👑 Système Premium
13. 💳 Intégration Stripe

---

## ⚡ Démarrage rapide

```bash
# Installer les dépendances
npm install

# Lancer en local
npm run dev

# Build production
npm run build
```

---

## 🔑 Concepts clés

**Pattern global :**
```
load → store → affichage → action → update store → sync BDD
```

**Séparation des responsabilités :**
- `services/` → parle à Supabase directement
- `stores/` → état et logique métier
- `views/` → affichage uniquement, appelle les stores

---

## 🔗 Liens utiles

- [[Dashboard Supabase](https://supabase.com/dashboard)](https://supabase.com/dashboard)
- [[Dashboard Stripe](https://dashboard.stripe.com/test)](https://dashboard.stripe.com/test)
- [[Documentation Vue 3](https://vuejs.org/)](https://vuejs.org)
- [[Documentation Supabase](https://supabase.com/docs)](https://supabase.com/docs)

---

*Wiki MicroDéfis — v1.0 — Mars 2026*