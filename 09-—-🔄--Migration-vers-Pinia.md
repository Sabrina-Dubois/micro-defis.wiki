# Pourquoi Pinia ?

Avant Pinia, les données étaient gérées localement dans chaque composant. Cela posait plusieurs problèmes :

- Les données n'étaient pas partagées entre les pages
- Chaque page rechargait ses données depuis Supabase indépendamment
- La maintenance était difficile car la logique était dispersée

Pinia centralise l'état global de l'app et synchronise toutes les pages automatiquement.

---

# 🎯 Objectifs de la migration

- Centraliser toutes les données dans des stores
- Synchroniser toutes les pages sans rechargements inutiles
- Séparer clairement la logique (stores) de l'affichage (vues)
- Simplifier la maintenance et les évolutions futures

---

# 📋 Ordre de migration

La migration se fait dans cet ordre, du plus simple au plus complexe :

**1. `DailyChallenge.vue`**
- Premier composant migré
- Utilise `challengeStore` et `statsStore`

**2. `Calendar.vue`**
- Utilise `statsStore` pour les completions
- Dépend des données déjà chargées par DailyChallenge

**3. `Profile.vue`**
- Utilise `userStore` et `statsStore`
- Affiche les données déjà disponibles dans les stores

**4. `Settings.vue`**
- Utilise `settingsStore` et `userStore`
- Le plus complexe car gère les préférences et les notifications push

---

# ✅ Règles à respecter

- Les vues n'appellent **jamais** Supabase directement
- Les vues appellent uniquement les actions des stores
- Les stores appellent les `services/` pour parler à Supabase
- Chaque store a un `reset()` appelé à la déconnexion

---

# 🔗 Flux après migration

```
Vue (Settings.vue)
    ↓ appelle
settingsStore.setLanguage("en")
    ↓ appelle
settingsService.upsertPreferences(userId, { language: "en" })
    ↓ met à jour
Supabase (user_preferences)
```

---

*Wiki MicroDéfis — v1.0 — Mars 2026*