# Philosophie

MicroDéfis est conçu autour d'un principe simple : **une action par jour, une progression visible, une motivation continue.**

L'interface doit être sans friction — l'utilisateur ouvre l'app, voit son défi, le complète, et c'est tout.

---

# 🧭 Principes UX

**Simplicité**
- Une seule action principale par page
- Pas de surcharge d'informations
- Navigation claire et intuitive

**Feedback immédiat**
- Animations de validation après completion 🔥
- Mise à jour instantanée du streak et des XP
- Messages de confirmation clairs

**Motivation**
- Streak visible en permanence pour encourager la régularité
- Système de niveaux et XP pour récompenser la progression
- Badges à débloquer pour les jalons importants 🏆

**Personnalisation**
- Choix de la langue (FR / EN)
- Choix du thème (clair / sombre)
- Choix des catégories et niveaux préférés (premium)
- Avatar personnalisable

---

# 🌍 Multilingue

L'app est disponible en français et en anglais. La langue peut être changée à tout moment dans les paramètres. Les titres et descriptions des défis sont stockés en double (`title_fr`, `title_en`, `description_fr`, `description_en`).

---

# 🎨 Thèmes

Deux thèmes disponibles : **clair** et **sombre**. Le choix est sauvegardé en base de données et en `localStorage` pour être appliqué dès l'ouverture de l'app, avant même que les données Supabase soient chargées.

---

# 📊 Progression

- **Streak** → nombre de jours consécutifs avec un défi complété
- **XP** → points accumulés à chaque défi complété
- **Niveau** → débloqué au fur et à mesure des XP
- **Badges** → récompenses pour les étapes clés (7 jours, 30 jours, 100 défis...)

---

# 🔔 Notifications

L'utilisateur peut activer un rappel quotidien à l'heure de son choix. La notification s'affiche même si l'app est fermée, grâce au Service Worker.

---

*Wiki MicroDéfis — v1.0 — Mars 2026*