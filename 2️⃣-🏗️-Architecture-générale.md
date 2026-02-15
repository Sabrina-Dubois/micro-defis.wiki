## 2️⃣ 🏗️ Architecture générale

Micro Défis est une application web permettant aux utilisateurs de :
* Compléter un défi chaque jour 🎯
* Suivre leur progression (🔥 streak, XP, niveau)
* Visualiser leur activité via un calendrier
* Gérer leurs préférences et profil
* Débloquer des niveaux et badges 🏆

### **Objectif** principale 
-> Créer une habitude quotidienne simple et motivante.

2️⃣ 🏗️ Architecture générale

Stack technique
* ⚡ Vue 3
* ⚡ Vite
* 🧠 Pinia (gestion d’état)
* ☁️ Supabase (authentification + base de données)
* 🎨 Vuetify (interface utilisateur)
* 📲 PWA installable

Principe global
	•	Supabase = source de vérité (données)
	•	Pinia = état centralisé dans le frontend
	•	Composants = affichage uniquement

Pattern global