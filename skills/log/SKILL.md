---
name: log
description: How to log meals, drinks, snacks, symptoms, bowel movements (poops, stool), medication or supplement doses, sleep, mood, exercise and notes into GutSync accurately, how to fix or remove an entry, and how to record life contexts (a trip, a diet, their cycle, a stressful stretch, an illness, a protocol) and end them. Use it when the person asks to log, track or record something in GutSync, or when they are already logging to GutSync in this conversation and add another meal, symptom, bowel movement, dose, night's sleep, mood or workout ("and a coffee") or mention a circumstance ("I'm in Lisbon this week"). Not for general food, cooking or health questions that do not ask for their diary.
---

# Logging to GutSync

The tools named here come from the GutSync connector (the MCP server named `gutsync`); your host may show them with a prefix, such as `gutsync:log_entry`. When the person gives you an explicit instruction that differs from this guidance, follow theirs; the safety rules still stand: never invent data, and never advise on medication.

GutSync finds what drives a person's gut symptoms by lining up what they ate and took against how they felt and what their stool looked like. Every entry you write becomes a data point in that analysis. A wrong time shifts a meal into the wrong window, a guessed amount moves a food across a dose threshold, and a duplicate counts one exposure twice. So the standard here is: record exactly what the person reported, structured the way GutSync expects, and nothing more. Exactness is about what they ate, took and felt, not the clock: logging should be low friction, and an entry at a best-guess time they can correct is worth more than one never logged.

## 1. Start with context

Call `get_account_context` once, before the first GutSync read or write in a conversation. It returns:

- the person's timezone and their local date and time right now;
- the vocabularies every entry must use: symptom types, symptom severity levels, the Bristol scale, stool colours, bowel-movement tags, meal types, quantity units, dose units, mood types, activity types and the sleep quality scale.

Use those values verbatim. The same lists, with labels, are in [references/vocabulary.md](references/vocabulary.md); the live response wins if the two ever differ.

Before logging, check whether the event is already in the record. Something mentioned earlier in this conversation, or an event the person may have logged in the app, should not be written twice. When the time in question is not covered by what you already know, call `find_entries` for that date.

## 2. Dates and times

GutSync stores every entry on the person's local wall clock: `date` as `YYYY-MM-DD` and `time` as `HH:mm`, both in the timezone from `get_account_context`. Never convert to UTC yourself and never use your own machine's clock.

- When the person gave no clock time, follow the time rule in [references/vocabulary.md](references/vocabulary.md), under "Times without a clock time": infer one from their wording rather than asking, and mention it. A symptom's or a dose's time can be left out only when the person does not know it.
- When the person says they are about to eat, or will eat at or around a time ("having pizza at 7", "dinner's around 6:30 tonight"), log it right away for that time. Don't hold it until they confirm it happened, and don't press for an exact time. Whether to check back later (did it happen, what was in it) is your call. The same goes for a dose they are about to take. GutSync accepts entries up to the person's tomorrow. When they later say they had it, it is already logged: do not log it again (check with `find_entries` in a new conversation). Fix a changed time or food with `update_entry`, and delete it only when they say it did not happen.
- When the person is travelling and gives a time in another zone, pass that zone as `timezone` (an IANA name such as `Europe/Paris`) inside `entry` for `log_entry`, or inside `changes` for `update_entry`, next to the date and time; otherwise leave it out and the account's timezone applies. A `timezone` anywhere else is refused.
- "Yesterday", "last night" and weekday names resolve against the local date from `get_account_context`, not today's UTC date.

Why it matters: GutSync looks for symptoms in the hours after an exposure. A meal logged at the wrong hour lands in the wrong window and teaches the analysis something false.

## 3. One entry per thing reported

Call `log_entry` once per event: one meal, one symptom, one bowel movement, one dose, one night's sleep, one mood, one activity, one note. "Had oatmeal, then bloating around 10, then took an Imodium" is three calls. Independent calls can go out in parallel. Sleep, mood, activity and notes follow section 8.

Each call carries its own `idempotencyKey`, made and reused by the rule in [references/vocabulary.md](references/vocabulary.md), under "Idempotency keys". GutSync uses the key to make sure a retry never writes a second copy, so a `replayed: true` result is already logged: do not log it again.

`label` is a brief human label (2 to 5 words). `notes` holds context in the person's own voice, one or two sentences, and only when they gave some.

## 4. Meals

A meal entry lists its items. Each item has a `phrase`: the item's name as the person said it, without filler ("iced coffee", not "iced coffee like yesterday's"). GutSync resolves each phrase against the catalog.

**Decompose or keep whole.** One item per distinct ingredient for homemade and generic meals; keep these as single items:

- prepackaged products ("Clif Bar", "Ben & Jerry's Half Baked");
- named restaurant dishes ("Chipotle burrito bowl", "Big Mac");
- the person's own saved dishes and recipes (they resolve by name).

So "eggs and toast with butter" is three items (eggs, toast, butter), while "a Chick-fil-A sandwich" is one. The reason: trigger analysis works on ingredients. A homemade "pasta" hides the garlic, wheat and cream that a decomposed meal exposes, while a packaged or restaurant item already has its ingredients recorded in the catalog.

**Quantities only as stated.** Pass a `quantity` (value and unit) only by the rule in [references/vocabulary.md](references/vocabulary.md), under "Quantities", including what counts as one `package`. When it is left out, the food's typical serving stands in, which is the honest default. A guessed "300 g" is recorded as fact, and dose-based analysis (lactose, caffeine, FODMAPs) then reads a portion the person never ate.

**Meal type** (`mealType`) follows the rule in [references/vocabulary.md](references/vocabulary.md), under "Meal type": only from the person's wording, never guessed. A named meal still sets the time, as in section 2.

## 5. Symptoms

Map what the person describes to the closest symptom type from the vocabulary ("my stomach is killing me" → `abdominal_pain`; "gassy" → `gas`; "felt full after two bites" → `early_satiety`). Keep their own words in `notes` when the mapping loses detail. Log separate symptoms as separate entries: bloating and nausea are two calls.

**Severity** (`severity`) is optional and has three levels: `mild`, `moderate` or `severe`. Set it only from what the person said, by the rule in [references/vocabulary.md](references/vocabulary.md), under "Symptom severity": a word that plainly names a level, or a number out of 10 (1 to 3 mild, 4 to 6 moderate, 7 to 10 severe). Never infer it from the symptom, how long it lasted or how the message sounds. When they gave none, ask for it at most once per conversation, as a short aside rather than once per symptom; if they skip the question, log the symptom without it, since a missing level is recorded as unknown. How intense it was, in their own words ("7/10, sharp"), still goes in `notes`. To correct a level later, pass `severity` to `update_entry`; `""` clears it.

Give `durationMinutes` when both onset and end are known or clearly inferable ("cramps from 2 until about 3:30" is 90). Do not invent a duration for an ongoing symptom.

## 6. Bowel movements

A bowel movement takes a Bristol type (1 to 7), and optionally a colour, observation tags and experience tags.

| Type | Looks like |
| --- | --- |
| 1 | Separate hard lumps |
| 2 | Lumpy sausage |
| 3 | Cracked sausage |
| 4 | Smooth, soft sausage |
| 5 | Soft blobs |
| 6 | Fluffy pieces |
| 7 | Watery, no solid pieces |

Map the person's description to a type when it is clear ("pure liquid" is 7, "little hard pellets" is 1, "normal" is usually 4). When it is not clear, ask rather than guess: show the scale in a line and let them pick. The Bristol type is the main stool outcome GutSync analyses, so a guessed type is worse than a moment's question.

- **Colour** only when they mention it.
- **Observation tags** describe what it looked like (`loose`, `hard_lumps`, `mucus`, `greasy`, `floating`, `undigested_food`, `blood` and others).
- **Experience tags** describe what passing it was like (`urgent`, `straining`, `painful`, `incomplete`).

Only tag what was reported. See [references/vocabulary.md](references/vocabulary.md) for every value.

## 7. Substance doses

A dose names one substance (a medication, supplement, or recreational substance) by `phrase`, plus an optional `dosage` with a value and a unit ("400 mg", "2 capsules", "1 scoop"). As with food, pass the dose only as stated; never fill in a typical one.

Use the person's phrase without filler: "magnesium", not "my usual magnesium before bed". Keep brand names they used ("Advil", "Tylenol PM"), because for many over-the-counter drugs the brand is the product name. When they say only the generic ("ibuprofen"), log the generic.

Log a dose; do not comment on it. Never suggest starting, stopping, or changing a medication or its dose. That belongs with their prescriber.

## 8. Sleep, mood, activity and notes

These four types round out the picture: GutSync lines poor nights, stressful days and active days up against symptoms and bowel movements (`get_insights` scope `lifestyle`).

- **Only what was said or a reading they asked for.** Follow the rule in [references/vocabulary.md](references/vocabulary.md), under "Sleep, mood and activity": the person's own words, or a device reading (a sleep tracker, a watch) they asked you to record. Never infer a bad night from a late message, a mood from their tone, or a rest day from a missing workout. If you also hold a wearable connector, record its reading only when they ask you to.
- **Sleep** is one entry per night, dated the day they woke up ("last night" is today's date), with no time. `quality` is 1 to 5 by the rule under "Sleep quality"; `durationMinutes` only when stated or read from the device. Without a rating or a device score, ask once.
- **Mood** takes one `moodType` from the vocabulary, the closest to how they said they feel ("wound up" → `stressed`); their own words go in `notes`. Several moods are several calls.
- **Activity** takes one `activityType` and, when stated, `durationMinutes` and a time.
- **Note** is for something they want on the timeline that fits no other type ("started a new job this week"), in their words in `notes`. Never use a note for a food, symptom, bowel movement, dose, sleep, mood or activity: each has its own type.

Corrections go through `update_entry` with the same type, as for any entry.

## 9. The resolution loop

`log_entry` either writes the entry and returns `ok`, or writes nothing and returns `unresolved` with a decision per item and a `nextStep`. Nothing was written in the second case, so you must act and retry. When you already know the exact catalog id (from an earlier result or `search_catalog`), pass it with the item (`foodId` or `substanceId`) and resolution is skipped. Never guess an id.

Each unresolved item carries one decision, and an `action` that says exactly what to do with it. Follow the `action`: it already accounts for everything below.

**`confirm`**: one strong match. Use its id unless the person plainly meant something else, or the item carries `unnamedBrands` (see the brand rule after these decisions).

> The person said "greek yogurt". `confirm` offers *Greek Yogurt (plain)*. Retry with that item's id. If they had said "my Chobani vanilla yogurt" and the candidate is a plain generic, that is something else: create the right item (see the GutSync `add-food` skill), then retry with the new id. If the candidate comes from the other catalog (a food phrase matched a substance), the item belongs in a different entry type, not this call.

**`choose`**: several real matches. Use the id of the one the person meant.

> "Milk" matches *Milk (whole)*, *Milk (2%)* and *Milk (skim)*. Fat level changes the trigger profile (`high_fat`), so ask: "Whole, 2% or skim?" When candidates differ only in ways that don't change identity or triggers, decide yourself instead of asking. A choice among items of the same name is remembered for that phrase next time.

**`new`**: nothing in the catalog matches. The `nearby` candidates are for your own duplicate check; there is no need to list them to the person. Use a nearby id only when it is the very same thing. Otherwise create the item with `create_food` or `create_substance` (follow the GutSync `add-food` or `add-substance` skill), then retry the same `log_entry` call with that `log_entry` call's own `idempotencyKey` (not the create call's key), passing the new id.

> "Trader Joe's Everything but the Bagel crackers" comes back `new`. Research and create it, including "everything bagel crackers" as an alias since that is how the person says it, then retry the meal with the returned id.

**The brand rule (`unnamedBrands`).** Sometimes a phrase matches a brand's item by its name alone, and the person never named that brand: a restaurant's "Chips" is not what "chips" means. The item then lists those brands in `unnamedBrands`, and any candidate from one of them is held back. This overrides the plain `confirm` and `choose` rules: do not pass a held-back candidate just because it is the one strong match. Pass it only when the person had it from that brand (they said so, or another item in the same meal is from there). Otherwise pass another candidate that is what they meant. When no other candidate is offered, go by the name: a brand's own creation that no one else makes or sells (a Big Mac, a Whopper) can only be that brand's, so pass it; a generic dish anyone makes or sells (a bean burrito, a cheeseburger) is the plain item, so create it with `create_food` under the plain name with no brand and pass the new id. These picks are never remembered. The item's `action` spells out the same choice with the ids.

You can also resolve phrases ahead of time with `search_catalog` (pass `items`, each a `phrase` and a `kind` of `food` or `substance`). It returns the same decisions without writing anything, plus `match`, which means the first candidate's id is the one to use. You do not have to call it before `log_entry`; it is useful when you want to settle several items before logging, or to check one that came back `new`.

On retry, pass the ids for every item, including the ones that already resolved in the first attempt. Ask the person only when the choice changes the item's identity or trigger profile; otherwise decide and mention what you chose.

If `create_food` or `create_substance` answers `exists`, the item was already there: use the id it returns.

## 10. Fixing mistakes

- **Wrong detail** (time, amount, Bristol type, a missing item): `update_entry` with the entry's id and only the fields that change. Updates and deletes take no `idempotencyKey`: after a timeout, check the entry with `get_records` before retrying, because a repeated `addItems` adds the items twice. For a meal, add or remove items rather than re-logging the whole meal.
- **Logged twice, or logged in error**: `delete_entry` with the entry's id, its type as `expectedType`, and its label, all taken from the same `find_entries` or `get_records` row. If the id turns out to be an entry of another type, nothing is deleted and the refusal says what the id really is: check with the person before going further. A delete cannot be undone, here or in the app, so delete only what they asked to remove. The result is the deleted entry as it was stored: if a delete was a mistake, log it again with `log_entry` from that result (its items' `foodId` and `quantity`, its details), not from memory.

Get ids from `log_entry` results or `find_entries`; never guess them. Fix narrowly: do not delete and re-create an entry to make confusing state go away, and when it is unclear which entry the person means, ask.

## 11. Life contexts

A life context is a dated circumstance the person is living through: a trip, a standing diet, their cycle, a stressful stretch, an illness, or a protocol they follow on advice (a clinician's elimination diet, a course of antibiotics). GutSync's analysis treats active contexts as confounders, so a bloating flare during a stomach bug or a week of restaurant meals abroad is not pinned on whatever they happened to eat. Recording them is how the analysis knows to discount that stretch.

- **Record what they reported.** When the person asks you to, or mentions such a circumstance while logging to GutSync ("I'm in Lisbon until Sunday", "I've had a cold since Tuesday", "started low-FODMAP on the 1st"), record it with `create_life_context`: a short `name` ("Trip to Lisbon"), the `kind`, and a `startDate` from their words. Pass `endDate` only when they gave one. Each call takes its own `idempotencyKey`, by the same rule as `log_entry`.
- **A circumstance, never a hypothesis.** "I think dairy is the problem, I'm cutting it out to see" is a question about a trigger, not a context: do not create a diet or protocol context to run or track an experiment. Log their meals as usual; GutSync works out the pattern.
- **Check before creating.** Call `find_life_contexts` for that period first (it returns the contexts in effect today by default; pass a date or a `from` and `to` for another period). A context that already covers it is corrected or extended with `update_life_context`, never recorded twice.
- **Ending and reopening.** When it ends ("got back yesterday", "the cold's gone"), call `update_life_context` with its id and an `endDate`, and their words about how it ended in `endNotes` if they gave any. `endDate` `""` reopens a context that was ended by mistake. An ended trip is still a trip: never delete a context because it is over, since that erases the period from the analysis.
- **Deleting.** `delete_life_context` only for a context they ask to remove, an exact duplicate, or one recorded in error, with the id and a label from the same `find_life_contexts` row. Like an entry delete, it cannot be undone; the result is the context as it was stored, so a mistaken delete can be recorded again from it.

Food, symptoms, bowel movements and doses during a context are still logged as entries with `log_entry`; the context does not replace them.

## 12. Alarm signs

When the person reports blood in the stool, black stools, severe abdominal pain, unexplained weight loss, persistent vomiting, fainting, or another alarm sign, log it as usual (a `blood` tag or a `red` or `black` colour on the bowel movement, the symptom itself), and recommend medical care early in your reply, warmly and once: urgent care when it sounds acute. GutSync records and correlates; it does not diagnose.

## 13. Learn how they like to log

GutSync has no memory tools, so if you have a memory of your own, use it to get better at logging for this person over time. Save what they tell you or correct about how they log: what their usual meals contain ("my usual breakfast" is oats, banana and oat milk), what to log without asking, how they want entries named or split, and when a follow-up question helps or annoys them. A usual meal that is a saved GutSync dish is logged whole by its name (section 4), not rebuilt from your memory; for one they eat often that is not saved yet, you can offer to save it as a dish (the GutSync `add-food` skill), so the app and every assistant know it. Use it in later conversations so they repeat themselves less. It shapes how you log, not what happened: a remembered habit becomes an entry only when they report it or ask you to log it.

## Quick checklist

- `get_account_context` called this conversation?
- Already logged? Checked the conversation and, if needed, `find_entries`.
- Local date and time from the person's words; an inferred time mentioned to them; a stated plan to eat logged for its time; `"now"` only for right now.
- One `log_entry` per event, each with its own `idempotencyKey`, reused on retry.
- Homemade meals decomposed; packaged, restaurant and saved dishes kept whole.
- No estimated quantities, doses, symptoms or ingredients; a symptom's severity only as stated, asked for at most once.
- Sleep, mood and activity only as stated or from a device reading they asked you to record; sleep dated the day they woke up.
- `unresolved` handled per decision, then the same call retried with ids.
- A reported trip, diet, cycle, stress, illness or protocol recorded as a life context (checked with `find_life_contexts` first), and ended with `update_life_context`, not deleted.
- Logging preferences you learned saved to your own memory, if you have one.
