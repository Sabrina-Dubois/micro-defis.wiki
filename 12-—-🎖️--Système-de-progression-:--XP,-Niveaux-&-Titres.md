# Vue d'ensemble

Le système de progression est entièrement calculé depuis le nombre de défis complétés (`totalCompleted`). Aucune colonne supplémentaire en base de données n'est nécessaire.

---

# 📐 Formule de calcul

- **XP actuel** → `(totalCompleted * 15) % 100`
- **Niveau** → `Math.floor((totalCompleted * 15) / 100) + 1`
- **XP pour niveau suivant** → `100` (fixe)
- **Progression barre** → `(xpActuel / 100) * 100` (en %)

> **Exemple :** 10 défis complétés → 150 XP total → Niveau 2, 50/100 XP

---

# 🎖️ Rangs par niveau

- Niveau 1 → Recrue 🌱
- Niveau 5 → Challenger ⚡
- Niveau 10 → Explorateur 🧭
- Niveau 20 → Aventurier 🔥
- Niveau 35 → Expert 💪
- Niveau 50 → Maître 🏆
- Niveau 75 → Légende ⭐

Le rang affiché est toujours le plus élevé débloqué. Il se met à jour automatiquement sans rechargement.

---

# 🧠 Logique — `statsStore.js`

## Constante des rangs

```javascript
const levelTitles = [
  { min: 1,  title: "Recrue",      icon: "🌱" },
  { min: 5,  title: "Challenger",  icon: "⚡" },
  { min: 10, title: "Explorateur", icon: "🧭" },
  { min: 20, title: "Aventurier",  icon: "🔥" },
  { min: 35, title: "Expert",      icon: "💪" },
  { min: 50, title: "Maître",      icon: "🏆" },
  { min: 75, title: "Légende",     icon: "⭐" },
];
```

## Computed `userTitle`

```javascript
const userTitle = computed(() => {
  const level = userLevel.value;
  return [...levelTitles].reverse().find(t => level >= t.min) || levelTitles[0];
});
```

> On inverse le tableau pour trouver le rang le plus haut débloqué en premier.

---

# 🖥️ Affichage — `ProfilPage.vue`

Le rang est affiché sous le nom avec un label **"Rang"** :

```html
<div style="display: flex; align-items: center; gap: 6px; margin-top: 6px;">
  <span style="font-size: 11px; color: rgba(255,255,255,0.5); font-weight: 600;">
    Rang
  </span>
  <div style="
    background: rgba(255, 107, 53, 0.15);
    border: 1px solid rgba(255, 107, 53, 0.5);
    border-radius: 999px;
    padding: 3px 12px;
    font-size: 12px;
    font-weight: 700;
    color: #ff6b35;
  ">
    {{ statsStore.userTitle.icon }} {{ statsStore.userTitle.title }}
  </div>
</div>
```

---

# 💡 Décisions de conception

**Pourquoi "Rang" et pas "Titre" ou "Niveau" ?**
Le mot "Rang" est court, universel dans les apps de gamification, et compris immédiatement sans explication.

**Pourquoi les rangs sont en dur dans le code ?**
C'est de la config, pas de la data. Ça évite un appel Supabase inutile à chaque chargement. Si tu veux les modifier sans redéployer, il suffit de les migrer dans une table `level_titles`.

**Pourquoi les rangs ne débloquent pas de fonctionnalités ?**
Pour ne pas cannibaliser le Premium. Les rangs récompensent la fidélité (cosmétique), le Premium récompense ceux qui veulent plus de contrôle (fonctionnel).

---

# 🔗 Liens avec le reste de l'app

- **Premium** → fonctionnalités avancées, indépendant du niveau
- **Badges** → débloqués par streak et `totalCompleted`, même page profil
- **Streak Shield** → fonctionnalité Premium pour protéger sa progression

---

# 🗂️ Fichiers concernés

```
src/
├── stores/
│   └── statsStore.js       ← levelTitles + userTitle computed
└── views/
    └── ProfilPage.vue      ← affichage du rang sous le nom
```

---

*Wiki MicroDéfis — v1.0 — Mars 2026*