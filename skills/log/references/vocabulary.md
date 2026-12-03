# GutSync logging vocabulary

_Generated from GutSync's server constants. Edits to this file are overwritten._

The exact values `log_entry` and `update_entry` accept. `get_account_context` returns the same lists at runtime; when the two differ, the live response wins.

## Contents

- Symptom types
- Symptom severity
- Bristol stool scale
- Stool colours
- Bowel-movement observation tags
- Bowel-movement experience tags
- Meal types
- Quantity units (meal items)
- Dose units (substances)
- Sleep, mood and activity
- Sleep quality
- Mood types
- Activity types
- Times without a clock time
- Quantities
- Meal type
- Idempotency keys

## Symptom types

Map what the person describes to the closest type. Their own words go in `notes`.

| Value | Label |
| --- | --- |
| `bloating` | Bloating |
| `nausea` | Nausea |
| `cramping` | Cramping |
| `diarrhea` | Diarrhea |
| `constipation` | Constipation |
| `gas` | Gas |
| `heartburn` | Heartburn |
| `abdominal_pain` | Abdominal Pain |
| `fatigue` | Fatigue |
| `brain_fog` | Brain Fog |
| `acid_reflux` | Acid Reflux |
| `belching` | Belching |
| `early_satiety` | Early Satiety |
| `loss_of_appetite` | Loss of Appetite |
| `rectal_pain` | Rectal Pain |
| `incomplete_evacuation` | Incomplete Evacuation |
| `urgency` | Urgency |
| `joint_pain` | Joint Pain |
| `headache` | Headache |
| `skin_issues` | Skin Issues |
| `dizziness` | Dizziness |
| `mouth_sores` | Mouth Sores |

## Symptom severity

Optional, least to most. Left out, the level is unknown. In `update_entry`, `""` clears a recorded level.

| Value | Label |
| --- | --- |
| `mild` | Mild |
| `moderate` | Moderate |
| `severe` | Severe |

The rule on `severity`, word for word:

Only a level the user stated: a word that plainly names one ("mild", "a little", "moderate", "severe", "awful") or a number out of 10, where 1 to 3 is mild, 4 to 6 moderate and 7 to 10 severe. Never infer it from the symptom, its duration or the tone of the message; when the user gave none, leave it out. Their own words about intensity still go in notes.

## Bristol stool scale

| Type | Looks like |
| --- | --- |
| `1` | Separate hard lumps |
| `2` | Lumpy sausage |
| `3` | Cracked sausage |
| `4` | Smooth, soft sausage |
| `5` | Soft blobs |
| `6` | Fluffy pieces |
| `7` | Watery, no solid pieces |

Types 1 and 2 lean constipated, 3 and 4 are the usual range, and 5 to 7 lean loose.

## Stool colours

| Value | Label |
| --- | --- |
| `brown` | Brown |
| `dark_brown` | Dark Brown |
| `light_brown` | Light Brown |
| `yellow` | Yellow |
| `green` | Green |
| `black` | Black |
| `red` | Red |
| `pale` | Pale |

## Bowel-movement observation tags

What the stool looked like.

| Value | Label |
| --- | --- |
| `narrow` | Narrow |
| `pencil_thin` | Pencil Thin |
| `ribbon` | Ribbon |
| `hard_lumps` | Hard Lumps |
| `loose` | Loose |
| `watery` | Watery |
| `greasy` | Greasy |
| `mucus` | Mucus |
| `blood` | Blood |
| `floating` | Floating |
| `undigested_food` | Undigested Food |

## Bowel-movement experience tags

What it felt like to pass.

| Value | Label |
| --- | --- |
| `painful` | Painful |
| `urgent` | Urgent |
| `incomplete` | Incomplete |
| `straining` | Straining |

## Meal types

| Value | Label |
| --- | --- |
| `breakfast` | Breakfast |
| `lunch` | Lunch |
| `dinner` | Dinner |
| `snack` | Snack |

## Quantity units (meal items)

`piece`, `slice`, `serving`, `bowl`, `plate`, `handful`, `package`, `small`, `medium`, `large`, `extra_large`, `cup`, `tbsp`, `tsp`, `fl_oz`, `ml`, `l`, `oz`, `g`, `lb`, `kg`

## Dose units (substances)

`mg`, `g`, `mcg`, `ml`, `drops`, `tablet`, `capsule`, `gummy`, `softgel`, `lozenge`, `patch`, `spray`, `puff`, `scoop`

## Sleep, mood and activity

The rule `log_entry` and `update_entry` state, word for word:

Record sleep, mood and activity only from what the user said, or from a device reading (a sleep tracker, a watch) they asked you to record. Never infer sleep or mood from anything else, such as the hour they wrote, how they sound, or a missing entry.

## Sleep quality

A sleep entry is dated the day the person woke up and takes no time. The rule on `quality`, word for word:

How well the user slept, 1 (very poor) to 5 (very good), as they rated it in words or numbers. When they asked you to record a device's reading and the device gives a 0 to 100 sleep score, map it evenly: 0 to 20 is 1, 21 to 40 is 2, 41 to 60 is 3, 61 to 80 is 4, 81 to 100 is 5. With neither, ask; never guess it.

## Mood types

| Value | Label |
| --- | --- |
| `stressed` | Stressed |
| `anxious` | Anxious |
| `irritable` | Irritable |
| `low_energy` | Low Energy |
| `depressed` | Depressed |
| `mood_swings` | Mood Swings |
| `happy` | Happy |
| `calm` | Calm |
| `energetic` | Energetic |
| `overwhelmed` | Overwhelmed |

## Activity types

| Value | Label |
| --- | --- |
| `walking` | Walking |
| `running` | Running |
| `weights` | Weights |
| `cycling` | Cycling |
| `swimming` | Swimming |
| `yoga` | Yoga |
| `hiit` | HIIT |
| `stretching` | Stretching |
| `sports` | Sports |
| `hiking` | Hiking |

## Times without a clock time

The rule `log_entry` states, word for word:

With no clock time given, infer one from the user's wording (breakfast about 08:00, lunch about 12:00, dinner about 18:30; "after work", "before bed" alike) and mention it. A meal or dose they say they will have at or around a time is logged right away for that time, not held for them to confirm. With no cue, use "now" for right now or just now; otherwise ask.

## Quantities

The rule on a meal item's `quantity`, word for word:

Only the amount the user stated ('2 slices', 'a large latte', 'half a cup'); never invent or estimate one, and never ask for it. One whole unit a person eats or drinks from as sold (a bag of chips, a can, a bottle, a bar, a packet) is unit 'package' ('half a bag' = 0.5, 'two cans' = 2); a multipack is its count of those units ('a 6-pack' = 6, 'a box of 4 bars' = 4), never 1. Never 'serving' and never only a note: one package weighs the food's recorded package size, and counts as an unknown amount until there is one. Left out, the food's typical serving stands in.

## Meal type

The rule on `mealType`, word for word:

Only when the user's wording names the meal ("for breakfast", "a snack", "dinner was…"); otherwise leave it out. Never infer it from the clock time and never ask for it: it only names the meal in the diary, and no analysis reads it.

## Idempotency keys

Only `log_entry`, `create_food` and `create_substance` take an `idempotencyKey`; updates and deletes take none. The rule on that key, word for word:

A unique string you generate (a UUID is ideal) for this one thing the user reported. Reuse the SAME key when you retry this call, including after an `unresolved` result or a timeout, so it is never written twice. Use a new key for each distinct event or item: once a call with this key has been written, GutSync refuses the key with different arguments. A result with `replayed: true` means this key had already written it.
