# C'est quoi Sentry ?

Sentry surveille ton app en temps réel et t'envoie une alerte par email dès qu'une erreur se produit chez un utilisateur.

Sans Sentry, tu ne saurais qu'une erreur existe que si un utilisateur te la signale.  
Avec Sentry, tu reçois automatiquement :
- La page où l'erreur s'est produite
- Le message d'erreur exact
- Le navigateur et l'appareil de l'utilisateur
- Les actions qu'il faisait juste avant que ça plante

> Sentry ne s'active qu'en **production**. En local, il est complètement inactif.

---

# Plan gratuit

| Limite | Valeur |
|---|---|
| Erreurs/mois | 5 000 |
| Membres | 1 |
| Historique | 30 jours |
| CB requise | ❌ Non |

Largement suffisant pour démarrer.

---

# Installation

## 1 — Package npm

```bash
npm install @sentry/vue
```

## 2 — Variable d'environnement

Dans ton `.env` :
```
VITE_SENTRY_DSN=https://ton-dsn@sentry.io/...
```

Dans **Vercel → Settings → Environment Variables** :
```
VITE_SENTRY_DSN = https://ton-dsn@sentry.io/...
```

> Le DSN est la clé qui identifie ton projet Sentry.  
> Tu le trouves dans : Sentry → Settings → Projects → micro-defis → Client Keys (DSN)

## 3 — Intégration dans main.js

Sentry est déjà configuré dans `main.js`. Voici ce que fait chaque option :

```js
Sentry.init({
  app,                    // L'app Vue à surveiller

  dsn: import.meta.env.VITE_SENTRY_DSN, // Ton DSN depuis le .env

  integrations: [
    Sentry.browserTracingIntegration({ router }), // Trace sur quelle page l'erreur s'est produite
  ],

  tracesSampleRate: 0.1,        // 10% des sessions tracées pour les perfs
                                // → augmente si tu veux plus de données
                                // → baisse si tu dépasses le quota gratuit

  replaysOnErrorSampleRate: 1.0, // 100% des erreurs ont un replay vidéo
                                 // → tu vois exactement ce que l'user faisait
})
```

---

# Comment voir les erreurs ?

1. Va sur [sentry.io](https://sentry.io)
2. Connecte-toi → ton projet **micro-defis**
3. Clique sur **Issues** dans le menu gauche

Chaque erreur affiche :
- Le message d'erreur
- La page concernée (ex: `/premium/success`)
- Le nombre d'utilisateurs impactés
- La date et l'heure

---

# Tester que Sentry fonctionne

Pour vérifier que Sentry reçoit bien les erreurs après un déploiement, tu peux ajouter temporairement ce bouton dans n'importe quelle page Vue :

```vue
<button @click="throw new Error('Test Sentry')">
  Tester Sentry
</button>
```

Clique dessus en prod → va dans Sentry → Issues → tu dois voir l'erreur apparaître en moins d'une minute.

> ⚠️ Retire ce bouton après le test !

---

# Notifications par email

Par défaut Sentry t'envoie un email à chaque nouvelle erreur.

Pour configurer les alertes :  
**Sentry → Alerts → Create Alert Rule**

Règles recommandées pour démarrer :
- Alerte si une erreur apparaît pour la **première fois**
- Alerte si une erreur touche **plus de 10 utilisateurs**

---

# Quand mettre à jour le DSN ?

Si tu régénères ton DSN Sentry (ex: rotation de clés), tu dois mettre à jour :
1. Ton `.env` local
2. La variable `VITE_SENTRY_DSN` dans Vercel
3. Redéployer sur Vercel

---

# Liens utiles

- [Dashboard Sentry](https://sentry.io)
- [Documentation @sentry/vue](https://docs.sentry.io/platforms/javascript/guides/vue/)
- [Gestion des alertes](https://docs.sentry.io/product/alerts/)
