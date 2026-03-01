# Architecture générale

Le système de push notifications repose sur 4 briques qui travaillent ensemble :

- **VAPID Keys** → identifient ton serveur auprès des navigateurs
- **Service Worker (`sw.js`)** → reçoit les notifications côté navigateur
- **Supabase (`push_subscriptions`)** → stocke les abonnements des utilisateurs
- **Edge Function (`notifications`)** → envoie les push depuis le serveur
- **pg_cron** → exécute l'Edge Function automatiquement chaque minute

---

# 🔄 Flux complet

```
User active le switch notifications
    ↓
Permission navigateur demandée
    ↓
PushSubscription créée dans le navigateur
    ↓
Sauvegardée dans push_subscriptions (Supabase)
    ↓
pg_cron toutes les minutes → Edge Function "notifications"
    ↓
Vérifie reminder_time == heure actuelle UTC
    ↓
web-push envoie la notification
    ↓
sw.js reçoit → notif affichée sur le téléphone 📱
```

---

# 🔑 Clés VAPID

Les clés VAPID (Voluntary Application Server Identification) permettent au navigateur de vérifier que les notifications viennent bien de ton serveur.

**Génération (une seule fois) :**
```bash
npx web-push generate-vapid-keys
```

**Où les mettre :**

Clé publique → dans `.env` du projet Vue :
```
VITE_VAPID_PUBLIC_KEY=ta_cle_publique
```

Clé publique et privée → dans Supabase → Settings → Edge Functions → Secrets :
```
VAPID_PUBLIC_KEY=ta_cle_publique
VAPID_PRIVATE_KEY=ta_cle_privee
```

> ⚠️ Ne jamais exposer la clé privée côté frontend.

---

# 🗄️ Table `push_subscriptions`

Stocke l'abonnement push de chaque utilisateur.

- `user_id` → référence `auth.users`
- `subscription` → objet PushSubscription sérialisé en JSON
- `reminder_time` → heure du rappel en UTC (ex: `20:00`)
- `reminder_time_local` → heure dans le fuseau de l'utilisateur
- `timezone` → fuseau horaire (ex: `Europe/Paris`)
- `updated_at` → date de dernière mise à jour

RLS activée — chaque utilisateur ne peut voir et modifier que sa propre ligne.

---

# ☁️ Edge Function `notifications`

Fonction serverless déployée sur Supabase. Elle s'exécute côté serveur toutes les minutes via pg_cron.

**Ce qu'elle fait :**
1. Récupère l'heure actuelle en UTC (format `HH:MM`)
2. Cherche dans `push_subscriptions` les users avec `reminder_time == heure actuelle`
3. Envoie une notification push à chacun via `web-push`
4. Retourne un JSON avec le nombre de succès et d'échecs

**Variables d'environnement utilisées :**
- `SUPABASE_URL` → automatique
- `SUPABASE_SERVICE_ROLE_KEY` → automatique
- `VAPID_PUBLIC_KEY` → à ajouter dans Secrets
- `VAPID_PRIVATE_KEY` → à ajouter dans Secrets

---

# ⏱️ pg_cron

pg_cron est une extension PostgreSQL qui permet de planifier des tâches automatiquement.

**Activation :**
Supabase → Database → Extensions → chercher `pg_cron` → Enable (schema `pg_catalog`)

**Configuration :**
```sql
select cron.schedule(
  'notifications-rappels',
  '* * * * *',
  $$
    select net.http_post(
      url := 'https://TON_PROJET.supabase.co/functions/v1/notifications',
      headers := '{"Authorization": "Bearer TON_SERVICE_ROLE_KEY"}'::jsonb
    )
  $$
);
```

> ⚠️ Remplace `TON_PROJET` et `TON_SERVICE_ROLE_KEY` par tes vraies valeurs.

---

# 📱 Particularités iOS

- Nécessite iOS 16.4 minimum
- L'app doit être installée sur l'écran d'accueil (PWA)
- Les notifications ne fonctionnent pas depuis Safari sans installation

**Renouvellement automatique de l'abonnement :**

Quand le Service Worker est mis à jour, les abonnements push peuvent devenir orphelins sur iPhone. Le `settingsStore` gère cela automatiquement via `checkSubscriptionFresh()` — il compare la version du SW stockée en `localStorage` avec la version actuelle, et renouvelle l'abonnement si nécessaire.

> ⚠️ Quand tu mets à jour `sw.js`, incrémente `SW_VERSION` dans `settingsStore.js` ET `CACHE` dans `sw.js` en même temps.

---

# ✅ Checklist de configuration

- [ ] Clés VAPID générées
- [ ] `VITE_VAPID_PUBLIC_KEY` dans `.env`
- [ ] `VAPID_PUBLIC_KEY` + `VAPID_PRIVATE_KEY` dans Supabase Secrets
- [ ] Table `push_subscriptions` créée avec RLS
- [ ] `sw.js` complété avec les événements `push` et `notificationclick`
- [ ] Edge Function `notifications` déployée
- [ ] pg_cron activé et configuré

---

*Wiki MicroDéfis — v1.0 — Mars 2026*