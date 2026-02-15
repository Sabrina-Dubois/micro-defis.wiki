# 2️⃣ 🏗️ Architecture générale

## Stack technique
* ⚡ Vue 3
* ⚡ Vite
* 🧠 Pinia (gestion d’état)
* ☁️ Supabase (authentification + base de données)
* 🎨 Vuetify (interface utilisateur)
* 📲 PWA installable

## Principe global
* **Supabase** = source de vérité (données)
* **Pinia** = état centralisé dans le frontend
* **Composants** = affichage uniquement

## Pattern global

load → store → affichage → action → update store → sync BDD
