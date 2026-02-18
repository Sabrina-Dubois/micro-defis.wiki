

**🔔 Wiki --- Push Notifications**

*Micro Défis --- Documentation technique*

**1. Architecture générale**

Le système de push notifications repose sur 4 briques qui travaillent
ensemble :

> 🌐 VAPID Keys --- identifient ton serveur auprès des navigateurs
>
> ⚙️ Service Worker (sw.js) --- reçoit les notifications côté navigateur
>
> 🗄️ Supabase (push_subscriptions) --- stocke les abonnements des
> utilisateurs
>
> ☁️ Edge Function (notifications) --- envoie les push depuis le serveur
>
> ⏱️ pg_cron --- exécute l\'Edge Function automatiquement chaque minute

Flux complet :

> User active le switch → permission navigateur → PushSubscription créée
>
> → sauvegardée dans push_subscriptions (Supabase)
>
> → pg_cron toutes les minutes → Edge Function \'notifications\'
>
> → vérifie reminder_time == heure actuelle UTC
>
> → web-push envoie → sw.js reçoit → notif sur le téléphone 📱

**2. Clés VAPID**

Les clés VAPID (Voluntary Application Server Identification) permettent
au navigateur de vérifier que les notifications viennent bien de ton
serveur.

**Génération (une seule fois)**

> npx web-push generate-vapid-keys

**Où les mettre**

-   Clé publique → dans .env du projet Vue

> VITE_VAPID_PUBLIC_KEY=ta_cle_publique

-   Clé privée → dans Supabase → Settings → Edge Functions → Secrets

> VAPID_PUBLIC_KEY=ta_cle_publique
>
> VAPID_PRIVATE_KEY=ta_cle_privee

**⚠️ Important :** La clé privée ne doit JAMAIS être dans le code ou le
.env côté app. Si tu la perds, tous les abonnés doivent se réabonner.

**3. Service Worker (public/sw.js)**

Le Service Worker tourne en arrière-plan dans le navigateur. Il a deux
rôles :

-   Cache PWA --- permet à l\'app de fonctionner hors-ligne

-   Push receiver --- reçoit les notifications même si l\'app est fermée

**📁 Emplacement obligatoire :** *public/sw.js (pas dans src/ --- doit
être accessible à l\'URL racine)*

**Événements écoutés**

-   install --- met en cache les fichiers PWA

-   fetch --- sert les fichiers depuis le cache si hors-ligne

-   push --- reçoit la notification et l\'affiche

-   notificationclick --- ouvre l\'app quand l\'utilisateur clique sur
    la notif

**4. Table Supabase --- push_subscriptions**

Cette table stocke l\'abonnement push de chaque utilisateur.

**Structure**

> id UUID (clé primaire)
>
> user_id UUID → référence auth.users
>
> subscription TEXT → objet PushSubscription sérialisé en JSON
>
> reminder_time TEXT → heure du rappel ex: \'20:00\'
>
> updated_at TIMESTAMPTZ

**RLS activée**

Chaque utilisateur ne peut voir et modifier que sa propre ligne.

**5. Edge Function --- notifications**

Fonction serverless déployée sur Supabase. Elle s\'exécute côté serveur,
pas dans le navigateur.

**Ce qu\'elle fait**

-   Récupère l\'heure actuelle en UTC (HH:MM)

-   Cherche dans push_subscriptions les users avec reminder_time ==
    heure actuelle

-   Envoie une notification push à chacun via web-push

-   Retourne un JSON avec le nombre de succès/échecs

**Déploiement**

Via le dashboard Supabase → Edge Functions → New function → coller le
code → Deploy.

**Variables d\'environnement utilisées**

> SUPABASE_URL → automatique
>
> SUPABASE_SERVICE_ROLE_KEY → automatique
>
> VAPID_PUBLIC_KEY → à ajouter dans Secrets
>
> VAPID_PRIVATE_KEY → à ajouter dans Secrets

**6. Cron --- pg_cron**

pg_cron est une extension PostgreSQL qui permet de planifier des tâches.

**Activation**

Supabase → Database → Extensions → chercher \'pg_cron\' → Enable (schema
pg_catalog).

**Configuration**

Supabase → SQL Editor → exécuter :

> select cron.schedule(
>
> \'notifications-rappels\',
>
> \'\* \* \* \* \*\',
>
> \$\$ select net.http_post(
>
> url := \'https://TON_PROJET.supabase.co/functions/v1/notifications\',
>
> headers := \'{\"Authorization\": \"Bearer SECRET_KEY\"}\'::jsonb
>
> ) \$\$
>
> );

**⚠️ Attention UTC :** Supabase tourne en UTC. Si tu es en France (UTC+1
en hiver, UTC+2 en été), une notif à 20h00 heure française = 19h00 ou
18h00 UTC. Pense à ajuster l\'heure dans l\'app.

**7. Architecture du code**

Le projet suit une séparation stricte des responsabilités en 3 couches :

**services/ --- parle à Supabase**

-   profileService.js --- auth, profil utilisateur

-   settingsService.js --- préférences, push_subscriptions

-   challengeService.js --- défis, assignments, completions

-   statsService.js --- statistiques et completions

**stores/ --- état et logique**

-   userStore.js --- identité utilisateur

-   settingsStore.js --- préférences + logique push notifs

-   challengeStore.js --- défi du jour

-   statsStore.js --- streaks, XP, niveau

**views/ --- affichage uniquement**

Les vues appellent uniquement les stores, jamais Supabase directement.

**8. Détail des stores**

Chaque store a un rôle précis. On évite de mélanger les responsabilités.

**👤 userStore**

Responsabilité : l\'identité utilisateur

-   authUser, username, avatar, date d\'inscription

-   loadUser() --- charge l\'utilisateur connecté

-   updateProfile() --- met à jour username/avatar

-   changeAvatar() --- cycle parmi les avatars disponibles

-   logout() --- déconnexion + reset de tous les stores

**⚙️ settingsStore**

Responsabilité : les préférences utilisateur + push notifications

-   notificationsEnabled, reminderTime, language, theme

-   preferredCategories, preferredLevels, isPremium

-   loadPreferences() --- charge depuis Supabase

-   toggleNotifications() --- active/désactive + subscribeToPush()

-   subscribeToPush() --- demande permission + sauvegarde l\'abonnement

-   setReminderTime() --- change l\'heure + met à jour
    push_subscriptions

-   setLanguage(), setTheme() --- met à jour la préférence

**🎯 challengeStore**

Responsabilité : le défi du jour

-   assignment, challengeTitle, challengeDescription, isDone

-   loadTodayChallenge() --- charge ou crée l\'assignment du jour

-   markAsCompleted() --- marque le défi comme fait

-   refreshLanguage() --- recharge le titre/description dans la bonne
    langue

**🔥 statsStore**

Responsabilité : les performances utilisateur

-   currentStreak, bestStreak, totalCompleted

-   userLevel, xpProgress, xpRemaining

-   loadCompletions() --- charge toutes les completions

-   calculateStreaks() --- calcule le streak actuel et le meilleur

-   addCompletion() --- enregistre un défi complété

-   getLast7Days() --- retourne les 7 derniers jours pour le calendrier

**9. Checklist déploiement**

**✅ Fait**

-   Clés VAPID générées

-   VITE_VAPID_PUBLIC_KEY dans .env

-   VAPID_PUBLIC_KEY + VAPID_PRIVATE_KEY dans Supabase Secrets

-   Table push_subscriptions créée avec RLS

-   Colonnes ajoutées à user_preferences

-   sw.js complété avec push + notificationclick

-   Edge Function \'notifications\' déployée

-   pg_cron activé et configuré

**🔜 À faire**

-   Tester la réception sur téléphone en production

-   Gérer le décalage horaire UTC / heure locale

-   Nettoyer les subscriptions expirées (erreur 410 de web-push)

*Micro Défis --- Wiki généré automatiquement*