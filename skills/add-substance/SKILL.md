---
name: add-substance
description: How to add a new medication, supplement, vitamin, probiotic, fiber product or recreational substance such as nicotine or cannabis to the GutSync catalog with the right category, class tags and name. Use this whenever a GutSync dose log comes back with a "new" substance, search_catalog finds no match for a pill or supplement, or the person asks to add or correct a medication or supplement in GutSync. Not for general medication or supplement questions that do not ask to change their GutSync catalog.
---

# Adding a substance to GutSync

The tools named here come from the GutSync connector (the MCP server named `gutsync`); your host may show them with a prefix, such as `gutsync:log_entry`. When the person gives you an explicit instruction that differs from this guidance, follow theirs; the safety rules still stand: never invent data, and never advise on medication.

Substances are things a person takes for an effect: medications, supplements and recreational substances. GutSync tracks them because many act on the gut directly (NSAIDs, antibiotics, iron, metformin, laxatives, GLP-1 drugs), and a symptom pattern that follows a new medication should not be blamed on dinner. Getting the class right is what lets the analysis recognise that.

## 1. Check for a duplicate

Call `search_catalog` with the person's phrase and the generic name ("Advil" and "ibuprofen"; "Culturelle" and "probiotic"). If a candidate is the very same product, use its id. If `create_substance` answers `exists`, use the id it returns.

## 2. Substance or food?

Classify by where the gut signal lives. A substance is chemically inert as food, or taken for a mechanism: collagen, psyllium husk, fish oil, creatine, probiotics, medications. Something that carries a real food trigger at a typical dose (whey or pea protein, a sugar-sweetened drink mix) is a food: use the GutSync `add-food` skill, because only foods carry trigger tags.

Alcoholic drinks and caffeinated drinks are foods (they carry the `alcohol` and `caffeine` trigger tags). Caffeine pills and nicotine are substances.

## 3. Category

Pick one:

- `medication`: prescribed and over-the-counter drugs.
- `supplement`: dietary supplements, vitamins, minerals, probiotics, fiber supplements.
- `recreational`: nicotine, cannabis and similar.

## 4. Name and brand

- **Name**: the clean name people type, singular. Strength belongs in the name only where it is the product itself, as for many supplements ("Vitamin D3 5000IU"). For drugs, keep strength out ("Ibuprofen", not "Ibuprofen 200mg"); the dose goes on each logged entry instead.
- Use "Base (qualifier)" for close variants of one thing: "Magnesium (glycinate)", "Magnesium (citrate)". The form matters: citrate is a laxative, glycinate mostly is not.
- **Brand**: leave it empty for over-the-counter and prescription drugs whose name already carries it ("Advil", "Tylenol PM"). Fill it only where manufacturers genuinely compete on the same compound (two brands of the same probiotic strain, say), and then lead the name with that brand, the way the product is sold: "Thorne Magnesium Bisglycinate", brand "Thorne". GutSync shows the brand once, and the generic item keeps its plain name.
- **Aliases**: the person's own phrasings ("mag", "my vitamin D"), never a phrase another item already answers to.

If an unknown detail changes what the substance is (which magnesium? which probiotic strains?), ask or look it up before creating.

## 5. Class tags

`classTags` are pharmacological or functional classes. Give every class whose definition fits; a combination product can carry several (an NSAID-plus-antihistamine sleep aid). Leave the list empty when no GI-relevant class applies, rather than stretching one to fit. All classes and their definitions are in [references/substance-classes.md](references/substance-classes.md).

Ground the class in the product's active ingredients (the label, the manufacturer's page, a drug reference), not the marketing name.

## 6. Doses are logged, never advised

When the person logs a dose, record the value and unit they stated ("400 mg", "2 capsules") and nothing else.

- Never suggest starting, stopping, pausing, or changing a medication or its dose, and never propose an experiment that would do so. Medications and recreational substances are observational only in GutSync: their effect is read from normal logging, because changing them belongs with the person's prescriber.
- Do not volunteer a "typical dose" or fill in one the person did not state.
- If the person asks whether a medication could be behind their symptoms, say what their GutSync data shows (via `get_insights`), frame it as worth raising with their doctor, and leave the decision there.

## 7. Correcting an existing substance

Use `update_catalog_item` on the person's own items with only the fields that change. A class list you send replaces the whole list, so read the item with `get_records` first. Global (shared) items are read-only.

## Example

The person says: "took 2 of my Nature Made mag citrate."

1. `search_catalog`: "Nature Made magnesium citrate", then "magnesium citrate". Suppose a generic "Magnesium (citrate)" exists but no Nature Made one.
2. The person named a brand, and magnesium citrate is a compound brands compete on, so create "Nature Made Magnesium Citrate", brand "Nature Made", category `supplement`, `classTags` [`laxative`] (magnesium citrate is an osmotic laxative), alias "mag citrate".
3. Retry the `log_entry` dose, with that `log_entry` call's own `idempotencyKey`, the new id and `dosage` value 2, unit `tablet` or `softgel` per the product (2 of them, as stated; no milligrams added).
