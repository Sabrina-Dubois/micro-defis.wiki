# Principe

Chaque store a un rôle précis. On évite de mélanger les responsabilités. Les vues appellent uniquement les stores, jamais Supabase directement.

---

# 👤 userStore

**Responsabilité :** l'identité utilisateur

**État :**
- `userId` → identifiant unique de l'utilisateur
- `userName` → nom d'affichage
- `userEmail` → email
- `avatarEmoji` → avatar choisi
- `createdAt` → date d'inscription

**Actions principales :**
- `loadUser()` → charge l'utilisateur connecté depuis Supabase
- `updateProfile()` → met à jour username / avatar
- `changeAvatar()` → cycle parmi les avatars disponibles
- `logout()` → déconnexion + reset de tous les stores

---

# 🔥 statsStore

**Responsabilité :** les performances de l'utilisateur

**État :**
- `currentStreak` → série en cours
- `bestStreak` → meilleure série
- `totalCompleted` → total de défis complétés
- `userLevel` → niveau actuel
- `xpProgress` → XP dans le niveau en cours
- `xpRemaining` → XP restant pour passer au niveau suivant

**Actions principales :**
- `loadCompletions()` → charge toutes les completions depuis Supabase
- `calculateStreaks()` → calcule le streak actuel et le meilleur
- `addCompletion()` → enregistre un défi complété
- `getLast7Days()` → retourne les 7 derniers jours pour le calendrier
- `reset()` → remet à zéro à la déconnexion

---

# 🎯 challengeStore

**Responsabilité :** le défi du jour

**État :**
- `assignment` → assignment du jour (user_id + day + challenge_id)
- `challengeTitle` → titre du défi dans la langue active
- `challengeDescription` → description dans la langue active
- `isDone` → true si le défi a été complété aujourd'hui

**Actions principales :**
- `loadTodayChallenge()` → charge ou crée l'assignment du jour
- `markAsCompleted()` → marque le défi comme fait + met à jour les stats
- `refreshLanguage()` → recharge le titre/description dans la bonne langue
- `reset()` → remet à zéro à la déconnexion

---

# ⚙️ settingsStore

**Responsabilité :** les préférences utilisateur + push notifications

**État :**
- `notificationsEnabled` → notifications activées ou non
- `reminderTime` → heure du rappel (format HH:MM)
- `language` → langue active (`fr` ou `en`)
- `theme` → thème actif (`light` ou `dark`)
- `preferredCategories` → catégories favorites (premium)
- `preferredLevels` → niveaux favoris (premium)
- `isPremium` → true si l'utilisateur est abonné

**Actions principales :**
- `loadPreferences()` → charge les préférences depuis Supabase
- `loadCategories()` → charge la liste des catégories
- `loadLevels()` → charge la liste des niveaux
- `toggleNotifications()` → active/désactive + gère l'abonnement push
- `subscribeToPush()` → demande la permission + sauvegarde l'abonnement
- `setReminderTime()` → change l'heure de rappel + met à jour push_subscriptions
- `setChallengePreferences()` → sauvegarde catégories et niveaux favoris
- `setLanguage()` → change la langue
- `toggleTheme()` → bascule clair/sombre
- `reset()` → remet à zéro à la déconnexion

---

# 🔄 Reset à la déconnexion

Quand l'utilisateur se déconnecte, tous les stores sont réinitialisés pour éviter que les données d'un utilisateur restent en mémoire pour le suivant.

```javascript
// Dans userStore.logout()
statsStore.reset();
challengeStore.reset();
settingsStore.reset();
```

---

*Wiki MicroDéfis — v1.0 — Mars 2026*