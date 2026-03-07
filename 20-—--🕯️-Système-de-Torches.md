# 1. Concept

Les torches permettent aux utilisateurs Premium de protéger leur flamme (streak) lorsqu'ils ratent un jour.

| | |
|---|---|
| 🔥 | Flamme = nombre de jours consécutifs de défis complétés |
| 🕯️ | Torche allumée = protection disponible |
| 🧯 | Extincteur = slot vide, torche consommée ou pas encore gagnée |
| 👑 | Réservé aux utilisateurs Premium uniquement |

## Règles

- Maximum **3 torches** en stock
- Gain d'une torche tous les **7 jours de streak consécutifs**
- Utilisation **manuelle** via une modale (choix de l'utilisateur)
- Si l'utilisateur décline → pas de nouvelle proposition ce jour-là
- Si l'utilisateur utilise une torche → une complétion est insérée pour hier

---

# 2. Base de données

## Colonnes ajoutées à `user_profiles`

```sql
ALTER TABLE public.user_profiles
  ADD COLUMN IF NOT EXISTS streak_shields integer NOT NULL DEFAULT 0,
  ADD COLUMN IF NOT EXISTS shields_last_earned date;

-- Contrainte max 3 torches
DO $$ BEGIN
  IF NOT EXISTS (SELECT 1 FROM pg_constraint WHERE conname = 'max_shields') THEN
    ALTER TABLE public.user_profiles
      ADD CONSTRAINT max_shields CHECK (streak_shields <= 3);
  END IF;
END $$;
```

## Trigger — Attribution automatique

S'exécute après chaque insertion dans `daily_completions`. Si l'utilisateur est Premium et que son nombre de flames est un multiple de 7 → +1 torche (max 3).

```sql
CREATE OR REPLACE FUNCTION public.check_and_award_shield()
RETURNS TRIGGER AS $$
BEGIN
  IF (SELECT premium FROM public.user_profiles WHERE user_id = NEW.user_id) = true
  AND (SELECT flames FROM public.user_profiles WHERE user_id = NEW.user_id) % 7 = 0
  AND (SELECT coalesce(shields_last_earned, '2000-01-01')
       FROM public.user_profiles WHERE user_id = NEW.user_id) < CURRENT_DATE
  THEN
    UPDATE public.user_profiles
    SET streak_shields = LEAST(streak_shields + 1, 3),
        shields_last_earned = CURRENT_DATE
    WHERE user_id = NEW.user_id;
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER award_shield_on_completion
AFTER INSERT ON public.daily_completions
FOR EACH ROW EXECUTE FUNCTION public.check_and_award_shield();
```

## Fonction RPC — Utilisation d'une torche

Appelée depuis le front via `supabase.rpc()`. Vérifie que l'utilisateur est Premium et a une torche disponible, puis décrémente.

```sql
CREATE OR REPLACE FUNCTION public.use_shield(p_user_id uuid)
RETURNS boolean AS $$
DECLARE
  v_shields integer;
  v_premium boolean;
BEGIN
  SELECT streak_shields, premium INTO v_shields, v_premium
  FROM public.user_profiles WHERE user_id = p_user_id;

  IF v_premium = true AND v_shields > 0 THEN
    UPDATE public.user_profiles
    SET streak_shields = streak_shields - 1
    WHERE user_id = p_user_id;
    RETURN true;
  END IF;
  RETURN false;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

---

# 3. Affichage visuel

Les 3 slots sont toujours affichés. Emoji selon état :

| État | Emoji | Condition |
|------|-------|-----------|
| Torche allumée | 🕯️ | `i <= streakShields` |
| Slot vide | 🧯 | `i > streakShields` |

Le 🧯 (extincteur) a été choisi pour représenter une torche consommée ou pas encore gagnée — il évoque "absence de feu" sans être négatif comme un ❌.

```html
<span v-for="i in 3" :key="i" class="shield-icon" :class="{ empty: i > streakShields }">
  {{ i > streakShields ? "🧯" : "🕯️" }}
</span>
```

## États possibles

- 0 torche → 🧯🧯🧯 + label "Plus de torches · complète des défis pour en gagner"
- 1 torche → 🕯️🧯🧯
- 2 torches → 🕯️🕯️🧯
- 3 torches → 🕯️🕯️🕯️
- Non Premium → bloc grisé + "🔒 Torches réservées au Premium"

---

# 4. Front-end

## `userStore.js` — Ajout de streak_shields

```js
// State
const profile = ref({
  username: 'Username',
  avatar_emoji: '👤',
  email: '',
  premium: false,
  streak_shields: 0   // 👈 ajouté
});

// Dans loadUser()
profile.value.streak_shields = profileData.streak_shields ?? 0;

// Getter
const streakShields = computed(() => profile.value.streak_shields);

// Dans return {}
streakShields,
```

## `statsStore.js` — Détection du jour raté

`checkMissedDay()` retourne `true` si avant-hier était complété mais pas hier, et que l'utilisateur n'a pas encore décliné aujourd'hui.

```js
function checkMissedDay() {
  const userStore = useUserStore();
  if (hasDeclinedToday(userStore.userId)) return false;

  const yesterday = getLocalISODate(-1);
  const dayBefore = getLocalISODate(-2);

  const missedYesterday = !completedDaysSet.value.has(yesterday);
  const hadStreakBefore = completedDaysSet.value.has(dayBefore);

  return missedYesterday && hadStreakBefore;
}
```

## `statsStore.js` — Utilisation d'une torche

`useShield()` appelle la RPC Supabase, puis insère une complétion pour hier afin de boucher le trou.

```js
async function useShield() {
  const { data } = await supabase.rpc('use_shield', {
    p_user_id: userStore.userId
  });

  if (data === true) {
    const yesterday = getLocalISODate(-1);
    const { data: challenge } = await supabase
      .from('challenges').select('id').limit(1).single();

    await supabase.from('daily_completions').upsert({
      user_id: userStore.userId,
      day: yesterday,
      challenge_id: challenge.id,
    });

    await userStore.loadUser();
    return true;
  }
  return false;
}
```

## Persistance du déclin

Si l'utilisateur clique "Laisser mourir ma flamme", on stocke la date dans `localStorage` pour ne pas reproposer jusqu'au lendemain.

```js
function markDeclinedToday(userId) {
  localStorage.setItem(`shield_declined_${userId}`, getLocalISODate(0));
}

function hasDeclinedToday(userId) {
  return localStorage.getItem(`shield_declined_${userId}`) === getLocalISODate(0);
}
```

## `DailyPage.vue` — Appel de la modale

```js
// Dans onMounted, après loadCompletions()
checkShieldOffer();

function checkShieldOffer() {
  if (!isPremium.value) return;
  if (streakShields.value <= 0) return;
  if (statsStore.checkMissedDay()) {
    showShieldModal.value = true;
  }
}

function declineShield() {
  statsStore.markDeclinedToday(userStore.userId);
  showShieldModal.value = false;
}
```

---

# 5. Flux utilisateur

## Scénario — Gain d'une torche

1. L'utilisateur complète son défi du jour
2. Le trigger `check_and_award_shield` s'exécute
3. Si `flames % 7 == 0` et Premium → +1 torche (max 3)
4. Le front recharge le profil → compteur mis à jour

## Scénario — Jour raté

1. L'utilisateur ouvre l'app après avoir raté hier
2. `onMounted` appelle `checkMissedDay()`
3. Si Premium + torches dispo + avant-hier complété + hier raté → modale affichée
4. L'utilisateur clique **"Utiliser une torche"** → `useShield()` → torche -1 → complétion insérée pour hier
5. Toast de confirmation affiché 🕯️

## Scénario — Déclin

1. L'utilisateur clique **"Laisser mourir ma flamme"**
2. `markDeclinedToday()` stocke la date dans `localStorage`
3. La modale ne réapparaît pas jusqu'au lendemain

---

# 6. Réinitialisation manuelle (tests)

Remettre les torches après des tests :

```sql
UPDATE public.user_profiles
SET streak_shields = 3
WHERE user_id = 'TON-USER-ID';
```

Effacer le déclin localStorage (console navigateur) :

```js
localStorage.removeItem('shield_declined_TON-USER-ID')
```

---

*🕯️ Système implémenté le 07/03/2026*
