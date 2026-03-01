# C'est quoi une PWA ?

Une PWA est une application web qui se comporte comme une app native. Elle peut être installée sur le téléphone ou le desktop, fonctionne hors-ligne et peut envoyer des notifications push.

---

# ✨ Fonctionnalités PWA de MicroDéfis

- Installable sur mobile (iOS et Android) et desktop
- Icône sur l'écran d'accueil
- Lancement en plein écran sans barre de navigateur
- Fonctionne hors-ligne grâce au cache du Service Worker
- Notifications push même app fermée

---

# ⚙️ Service Worker (`public/sw.js`)

Le Service Worker est le cœur de la PWA. Il tourne en arrière-plan dans le navigateur et gère deux choses :

**Cache PWA**
- Met en cache les fichiers de l'app à l'installation
- Sert les fichiers depuis le cache si l'utilisateur est hors-ligne

**Push Notifications**
- Reçoit les notifications push envoyées par le serveur
- Les affiche même si l'app est fermée

**Événements écoutés :**
- `install` → met en cache les fichiers de l'app
- `fetch` → sert les fichiers depuis le cache si hors-ligne
- `push` → reçoit la notification et l'affiche
- `notificationclick` → ouvre l'app quand l'utilisateur clique sur la notif

> ⚠️ Le fichier `sw.js` doit absolument être dans `public/` et non dans `src/`. Il doit être accessible à l'URL racine de l'app (ex: `https://monapp.com/sw.js`).

---

# 📋 Versioning du Service Worker

Le Service Worker utilise un système de version pour forcer le renouvellement des abonnements push quand le code change.

Dans `settingsStore.js` :
```javascript
const SW_VERSION = "v5";
```

Dans `sw.js` :
```javascript
const CACHE = "microdefis-v5";
```

> ⚠️ Ces deux valeurs doivent toujours être synchronisées. Quand tu mets à jour le SW, incrémente les deux en même temps.

---

# 📱 Installation sur iOS

Sur iPhone, l'utilisateur doit :
1. Ouvrir l'app dans Safari
2. Appuyer sur le bouton "Partager"
3. Sélectionner "Sur l'écran d'accueil"

> ⚠️ Les notifications push sur iOS nécessitent iOS 16.4+ et que l'app soit installée sur l'écran d'accueil.

---

# 🤖 Installation sur Android

Sur Android, le navigateur affiche automatiquement une bannière d'installation. L'utilisateur peut aussi l'installer depuis le menu du navigateur → "Ajouter à l'écran d'accueil".

---

*Wiki MicroDéfis — v1.0 — Mars 2026*