Chaque store a un rôle précis.
On évite de mélanger les responsabilités.

## 👤 userStore

**Responsabilité** : l’identité utilisateur

Contient :
	•	authUser
	•	username
	•	avatar
	•	date d’inscription

**Actions principales**  :
	•	loadUser()
	•	updateProfile()
	•	changeAvatar()


## 🔥 statsStore

 **Responsabilité**  : les performances

Contient :
	•	currentStreak
	•	bestStreak
	•	totalCompleted
	•	xpTotal
	•	level

**Actions principales**  :
	•	loadStats()
	•	calculateStreaks()


## 🎯 challengeStore

**Responsabilité**  : le défi du jour

Contient :
* assignment du jour
* challengeTitle
* challengeDescription
* isDone

**Actions principales** :
* `loadTodayChallenge()`
* `markAsCompleted()`


## ⚙️ settingsStore

**Responsabilité** : les préférences utilisateur

Contient :
* notificationsEnabled
* reminderTime
* language
* theme
* preferredCategories
* preferredLevels

Actions principales :
* `loadPreferences()`
* `updatePreference()`
* `setLanguage()`
* `setTheme()`