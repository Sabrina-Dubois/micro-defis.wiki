# 📚 Wiki MicroDefis — Documentation technique

> Documentation complète du projet MicroDefis PWA.  
> Dernière mise à jour : Février 2026

---

## 🗂️ Table des matières

1. [🏗️ Architecture générale](#architecture)
2. [🔔 Système de notifications](#notifications)
3. [👑 Système Premium](#premium)
4. [🗄️ Base de données Supabase](#supabase)
5. [⚙️ Edge Functions](#edge-functions)
6. [📱 Service Worker](#service-worker)
7. [🚀 Déploiement](#deploiement)
8. [🧪 Tester les fonctionnalités](#tests)

---

## 🏗️ Architecture générale {#architecture}

MicroDefis est une **Progressive Web App (PWA)** construite avec :

- **Frontend** : Vue 3 + Vuetify + Vite
- **Backend** : Supabase (base de données + auth + edge functions)
- **Notifications** : Web Push via VAPID + Supabase Edge Functions
- **Paiement** : Stripe (abonnements)
- **Hébergement** : Supabase Edge Functions pour le backend, Vercel/Netlify pour le front

```
Utilisateur (PWA)
      ↓
  Vue 3 + Vuetify
      ↓
  Supabase (Auth + DB)
      ↓
  Edge Functions (notifications, paiement)
      ↓
  Stripe (premium) / Web Push (notifs)
```

---

*Wiki généré avec ❤️ pour MicroDefis*
