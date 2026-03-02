# Vue d'ensemble

Le **Leaderboard** affiche les utilisateurs selon leur nombre d’**XP** et de **flammes** obtenues sur les défis.  
Chaque utilisateur voit sa position ainsi que celle des autres, avec mise en évidence de l’utilisateur connecté.

- **XP** : points cumulés pour chaque défi complété  
- **Flammes** : nombre total de défis validés  
- **Classement** : trié par XP décroissant  
- **Moi** : indique où se situe l’utilisateur connecté  

---

# 🗺️ Flux du classement

```
Frontend demande le leaderboard
        ↓
Fonction SQL get_leaderboard(p_limit) appelée
        ↓
Récupération des profils utilisateurs + défis complétés
        ↓
Calcul :
    xp = nombre de défis complétés × 10
    flames = nombre de défis complétés
        ↓
Tri par XP décroissant
        ↓
Top N utilisateurs retournés (p_limit)
        ↓
JSON envoyé au frontend
        ↓
Affichage du classement dans l’UI
```

---

# Étape 1 — Création de la fonction SQL `get_leaderboard`

Avant de créer la fonction, supprimer l’ancienne si elle existe :

```sql
DROP FUNCTION IF EXISTS public.get_leaderboard(integer);
```

Puis créer la nouvelle fonction :

```sql
CREATE FUNCTION public.get_leaderboard(p_limit int)
RETURNS TABLE(
    id uuid,
    rank bigint,
    name text,
    xp bigint,
    flames bigint,
    isMe boolean
)
LANGUAGE sql
AS $$
SELECT
    u.user_id AS id,
    ROW_NUMBER() OVER (ORDER BY COUNT(c.challenge_id) DESC) AS rank,
    u.username AS name,
    COUNT(c.challenge_id) * 10 AS xp,
    COUNT(c.challenge_id) AS flames,
    auth.uid() = u.user_id AS isMe
FROM public.user_profiles u
LEFT JOIN public.daily_completions c
    ON c.user_id = u.user_id
GROUP BY u.user_id, u.username
ORDER BY xp DESC
LIMIT p_limit;
$$;
```

---

# Étape 2 — Tester la fonction

```sql
SELECT * FROM public.get_leaderboard(20);
```

Exemple de résultat :

| id  | rank | name        | xp  | flames | isMe |
|-----|------|------------|-----|--------|------|
| ... | 1    | User 1     | 40  | 4      | true |
| ... | 2    | User 2     | 30  | 3      | false|
| ... | 3    | User 3     | 20  | 2      | false|

---

# Étape 3 — Intégration Frontend

- Appel de la fonction SQL via Supabase RPC  
- Récupération du JSON avec `rank`, `name`, `xp`, `flames`, `isMe`  
- Affichage du tableau dans l’UI avec mise en valeur de l’utilisateur connecté  

---

# Étape 4 — UI suggérée

- Afficher **Top 20 utilisateurs**  
- 🏆 Médailles pour les 3 premiers  
- 🔥 Nombre de flammes  
- ⭐ XP  
- Mise en évidence de l’utilisateur connecté (`isMe = true`)  

Exemple de tableau :

| Rang | Nom          | XP  | 🔥 |
|------|--------------|-----|---|
| 🥇 1 | User 1       | 40  | 4 |
| 🥈 2 | User 2       | 30  | 3 |
| 🥉 3 | User 3       | 20  | 2 |
| 4    | User 4       | 10  | 1 |
| …    | …            | …   | … |

---

# Étape 5 — Optimisations possibles

1. Stocker un **classement journalier** dans `leaderboard_cache` pour réduire les calculs  
2. Ajouter des **bonus XP** pour les défis premium ou streaks  
3. Filtrer par **catégorie ou niveau**  
4. Pagination pour voir tous les utilisateurs au-delà du Top 20  

---

# Étape 6 — Vérification

1. Compléter des défis avec différents utilisateurs  
2. Vérifier que `xp` et `flames` augmentent correctement  
3. Contrôler que l’utilisateur connecté est bien mis en évidence  
4. Vérifier la limite (`p_limit`) et l’ordre du classement  

---

# Fichiers concernés

```
supabase/functions/get_leaderboard/      ← fonction SQL
src/views/Leaderboard.vue                 ← récupère et affiche le tableau
src/components/LeaderboardRow.vue         ← ligne du tableau avec mise en valeur de l’utilisateur connecté
```

---

# ⚠️ Points d’attention

- Toujours utiliser `LEFT JOIN` pour inclure les utilisateurs sans complétions  
- Ne pas stocker le classement complet côté frontend  
- Limiter le nombre d’utilisateurs retournés pour éviter les gros payloads  
- Tester avec différents utilisateurs pour vérifier le tri et les rangs
