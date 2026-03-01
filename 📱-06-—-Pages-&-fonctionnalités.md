# 🎯 DailyChallenge

Page principale de l'application. Affichée à l'ouverture de l'app.

**Ce qu'elle fait :**
- Affiche le défi du jour assigné à l'utilisateur
- Bouton "Compléter" pour valider le défi
- Met à jour le streak 🔥 et les XP après validation
- Adapte le titre et la description selon la langue active

**Store utilisé :** `challengeStore`, `statsStore`

---

# 📅 Calendar

Vue mensuelle de l'activité de l'utilisateur.

**Ce qu'elle fait :**
- Affiche un calendrier du mois en cours
- Marque les jours complétés ✅
- Permet de naviguer entre les mois
- Affiche le résumé du streak et des stats

**Store utilisé :** `statsStore`

---

# 👤 Profile

Page de profil et de statistiques détaillées.

**Ce qu'elle fait :**
- Affiche l'avatar, le username et le niveau
- Montre les badges débloqués 🏆
- Affiche les statistiques détaillées (streak, XP, total complétés)
- Permet de changer l'avatar

**Store utilisé :** `userStore`, `statsStore`

---

# ⚙️ Settings

Page de configuration complète de l'application.

**Ce qu'elle fait :**
- Modifier le username
- Activer/désactiver les notifications push 🔔
- Choisir l'heure de rappel (slider)
- Changer la langue (FR / EN)
- Changer le thème (clair / sombre)
- Choisir ses catégories et niveaux préférés (premium uniquement)

**Store utilisé :** `userStore`, `settingsStore`

---

# 👑 Premium

Page de présentation et de souscription au plan premium.

**Ce qu'elle fait :**
- Présente les avantages du premium
- Affiche les 3 plans tarifaires (hebdo, mensuel, annuel)
- Redirige vers Stripe Checkout au clic
- Affiche le tableau comparatif Gratuit vs Premium
- Affiche les témoignages et la FAQ

**Store utilisé :** `userStore`

---

# 🎉 PremiumSuccess

Page de confirmation affichée après un paiement Stripe réussi.

**Ce qu'elle fait :**
- Confirme l'activation du premium
- Recharge le profil utilisateur pour mettre à jour le statut premium
- Redirige vers la page principale

**Store utilisé :** `userStore`, `settingsStore`

---

# 🔐 Login

Page d'authentification.

**Ce qu'elle fait :**
- Connexion par email / mot de passe
- Inscription d'un nouvel utilisateur
- Redirection automatique si déjà connecté

---

# 🔗 Routes de l'application

```javascript
/               → DailyChallenge (page principale)
/calendar       → Calendar
/profile        → Profile
/settings       → Settings
/premium        → Premium
/premium/success → PremiumSuccess
/login          → Login
```

---

*Wiki MicroDéfis — v1.0 — Mars 2026*