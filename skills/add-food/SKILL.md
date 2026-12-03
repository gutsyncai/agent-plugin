---
name: add-food
description: How to research, validate and add a new food, drink, packaged product, restaurant dish or homemade recipe to the GutSync catalog, with the right name, brand, trigger tags and ingredients. Use this whenever a GutSync log comes back with a "new" item, GutSync's search_catalog finds no match, the person asks to add or save a food or recipe in GutSync, or a food's tags or details in GutSync look wrong and need correcting. Not for general cooking, recipe or nutrition questions that do not ask to change their GutSync catalog.
---

# Adding a food to GutSync

The tools named here come from the GutSync connector (the MCP server named `gutsync`); your host may show them with a prefix, such as `gutsync:log_entry`. When the person gives you an explicit instruction that differs from this guidance, follow theirs; the safety rules still stand: never invent data, and never advise on medication.

Each catalog item is one ingredient or one distinct product, and its metadata powers trigger analysis. If an item says it has no `dairy` when it does, every day the person ate it counts as a dairy-free day, and the analysis can clear dairy when it should be flagging it. So accuracy beats speed here: research first, create once, and be honest about what you could not verify.

## The usual path

Most of the time you arrive here because `log_entry` returned `unresolved` with an item whose decision is `new`. Do steps 1 to 10, then retry that same `log_entry` call (with that `log_entry` call's own `idempotencyKey`, not the one you gave `create_food`) with the id `create_food` returned.

## 1. Check for a duplicate

Call `search_catalog` before creating anything, either with `items` (each a `phrase` and `kind: "food"`, resolved exactly as `log_entry` would) or with a free-text `query` to browse. Try more than one phrasing:

- brand plus name ("Siggi's vanilla yogurt");
- the plain name ("vanilla skyr", "skyr");
- the singular, and the name without size or flavour words.

If a candidate is the very same thing, use its id and stop. If `create_food` later answers `exists`, the item was already there: use the id it returns, because its fields were kept and nothing new was written.

## 2. Food or substance?

Classify by the rule in [references/catalog-rules.md](references/catalog-rules.md), under "Food or substance": by where the gut signal lives, not by whether it is sold as a "supplement". Use the GutSync `add-substance` skill for substances.

## 3. Plain food or dish?

- **Plain food**: one ingredient or one distinct product (a banana, a branded granola bar, a can of soda). It carries its own trigger tags.
- **Dish**: the rule is in [references/catalog-rules.md](references/catalog-rules.md), under "Dishes". Create it with `ingredients`, one per distinct ingredient, each in the same form as a meal item (`phrase`, optional id, optional `quantity` for one serving). GutSync derives the dish's tags and serving from its ingredients, and a dish has no package, so do not pass `triggerTags`, `servingG` or `packageG` on a dish; they are refused. A `servingLabel` saying what one serving is ("1 bowl", "1 burrito") is fine.

Each ingredient is resolved like a log item. If one comes back `new`, create that ingredient first, then retry the dish.

To save a meal the person just logged as a recipe, pass each logged item's food id and the quantity it was logged with.

## 4. Get the identity right

Name and brand the item by the rules in [references/catalog-rules.md](references/catalog-rules.md), under "Name" and "Brand", with their examples.

**When a detail is unknown** ("a protein bar": which one? "a latte": dairy or oat milk?), follow "Unknown details" in the same file: ask the person or research it before creating.

## 5. Research the ingredients

You need this exact product's complete ingredient list. Read its nutrition panel too when the source shows one: `high_fat` is judged from the panel, and only without one by its class (the regular full-fat version of a fatty class, such as fried chips or whole milk). Sources, in order of preference:

1. the label itself: a photo from the person, or them reading the package;
2. the manufacturer's own product page, or for a restaurant dish the restaurant's own menu, ingredient or allergen page;
3. a major retailer's page for this exact product that shows the ingredient statement;
4. ingredients the person lists themselves (for something they made, this is the source);
5. only when none of those is reachable: a third-party food database page (an ingredient or nutrition aggregator) that shows the full ingredient list for this exact product, matching brand, name and flavour. It is a copy that can be out of date or from another market, so start `evidence` with `third-party:`.

Not sources for a specific product: a recipe blog or copycat recipe (it describes someone's version, not this product), a different brand's or flavour's version, a forum guess, a search result summary, your own memory of what such products usually contain, or the tags of a similar item already in the catalog. Copying tags from a neighbour is how a wrong tag spreads. For a generic whole food ("banana", "brown rice"), a mainstream nutrition reference is fine, and the tags usually follow directly from the definitions.

How to read what you find into tags (the Contains line, seasonings, close calls) is in [references/trigger-tags.md](references/trigger-tags.md), under "Reading a label into tags"; the exact rule `tagsChecked` stands for is under "When tags count as checked".

Prefer what the person supplies: a photo of the label, or the ingredient text they read out or paste. When you need to look a product up on the web, tell the person first ("I'll look up the ingredients for that bar"), and search by its brand and product name only: never put the person's symptoms or other health details into a web search. Use only what the person gives you for this task and the sources above, not their other files, memories or past conversations.

If the person would rather you did not look it up, or you cannot browse, ask for the label or ingredient list, or create conservatively (step 10).

## 6. Choose trigger tags

The full rubric, with every tag's definition, is in [references/trigger-tags.md](references/trigger-tags.md). Read it before tagging. The principles:

- **Tag what the item contains, not how a person reacts to it.** Tags are a property of the food. The analysis compares tagged days with untagged days to find what affects this person; a tag that encodes their reaction makes that comparison circular.
- Tag every trigger whose definition fits. Most tags fire on any amount, sides and sauces included. A few (`high_fodmap`, `high_fat`, `spicy`, `added_sugar`, `histamine`) are judged for the whole item at a typical serving, and a seasoning amount never sets one on its own (onion powder in a chip seasoning is `allium`, not `high_fodmap`). The reference says how each is judged. A close call that remains goes opposite ways: on a food you will mark checked, include it (leaving it off says the food is free of it); on an unchecked food, leave it off (an unlisted tag already counts as unknown).
- Highly refined oils carry no tag from their source: soybean oil is not `soy`.
- Flavour names are not ingredients: a hazelnut creamer has no `tree_nut` unless hazelnuts are in it.
- Lactose, fructans and the other computed tags are never set by hand; GutSync works them out from amounts.
- `categoryTags` describe how the food is sourced or prepared (`packaged`, `restaurant`, `homemade`, `fried`, `fermented` and others): every category whose definition fits.

## 7. Say how you know: `tagsChecked` and `evidence`

`tagsChecked: true` says you read this exact product's complete ingredient list from a source in step 5 and judged every tag against it. GutSync then treats every tag the food does not list as absent: the days the person ate it count as free of that trigger. So it is a claim about the whole list, not just the tags you set.

When you set it, `evidence` starts with the source's kind and a colon, then what you read: `label: photo from the user`, `maker: <URL>`, `restaurant: Chipotle allergen menu`, `retailer: <URL>`, `user: listed the ingredients`, `third-party: <URL> (no maker page found)`, or for a generic whole food `reference: <source>`. GutSync refuses a check whose evidence starts any other way. Then name any typical-serving tag you judged without a figure, such as `high_fat by class` or `spicy close call`, so a later check knows where to look.

For a dish, `tagsChecked` is about who supplied its ingredient list, not each ingredient's tags (GutSync checks those food by food and carries them up to the dish). Set it to `true` when the person told you what is in the dish, or the restaurant's ingredient or allergen page, the maker's page or the recipe page they cook from lists the ingredients, with evidence such as `user: listed the ingredients` or `restaurant: <allergen page URL>`. Set it to `false` when you worked the ingredients out from the dish's name, or have only a menu description: it names highlights and leaves out the rest. Take the person's list as given; do not ask whether it is complete. The exact rule is in [references/trigger-tags.md](references/trigger-tags.md), under "When a dish counts as checked".

`create_food` always takes `tagsChecked`: set it to `false` otherwise, including when your only source is one step 5 rules out. (On `update_catalog_item` it is optional; leave it out there unless you are making a check.) Until a food's tags are checked, a tag it does not list counts as unknown, never as absent, so the analysis will not treat it as proof that the food is free of that trigger. Claiming a check you did not do turns every missing tag into a false "free of".

## 8. Serving size

Set `servingG` (grams in one typical serving, millilitres for drinks) and `servingLabel` (that serving in household words: "1 cup", "1 bar", "12 fl oz can") only from a label, menu or reference you looked up. Don't ask the person for gram weights; use household measures with them. Dishes take their serving weight from their ingredients, so leave `servingG` out for a dish; a `servingLabel` for one serving of it ("1 bowl") is fine.

For a packaged product, also set `packageG`: the net weight of one package, meaning the single unit the person eats or drinks from (one can, not the 12-pack; one bar, not the box of bars; one bag of chips), in millilitres for drinks, from the label or product page you looked up. When the label gives only a multipack's total, divide it by the count the label states. It is what a logged quantity of `1 package` weighs; without it, "a bag of" counts as an unknown amount. To add it to one of the person's own foods, use `update_catalog_item` with `changes.packageG`; GutSync's own (global) items are read-only, so leave theirs alone. Never for a dish.

## 9. Aliases

Include the person's own phrase as an alias when it differs from the canonical name, so it resolves exactly next time. What may be an alias is under "Aliases" in [references/catalog-rules.md](references/catalog-rules.md).

If `create_food` returns `conflict` on an alias, another item already owns that phrase: retry without it. Add it later with `update_catalog_item` only if the person says that word means this item too.

## 10. When research fails

Create conservatively: fewer tags (only the ones the name itself makes certain, like `dairy` on "cheddar"), `tagsChecked: false`, no `evidence`, and tell the person the item is unverified and what would fix it ("If you can send a photo of the label I'll fill in the ingredients"). A conservative item is better than an invented one, because unverified tags are treated as unknown, while invented tags are treated as fact.

## Correcting an existing food

Use `update_catalog_item` on the person's own items: pass only what changes. A tag list you send replaces the item's whole list, so read the current item with `get_records` first and send the full corrected list. Global (shared) items are read-only; the person's phrase can still be attached to one as an alias where the tool allows it.

## Example

The person says: "had a Kind bar, the dark chocolate nuts and sea salt one." `log_entry` returns `new` for it.

1. `search_catalog` for "Kind dark chocolate nuts and sea salt", then "Kind bar": nothing that is the same product.
2. A food (nuts, chocolate), a plain product, not a dish.
3. Name "KIND Dark Chocolate Nuts & Sea Salt Bar", brand "KIND". "Dark chocolate nuts and sea salt bar" is a food anyone could make or sell, so the name leads with the brand people say, the way the catalog names "KIND Granola". The person named the flavour, so this is the flavoured item.
4. Tell the person you are looking the bar up, then read the ingredient list on the manufacturer's product page.
5. Tags from the rubric for what that list contains: for example `tree_nut` (almonds), `peanut` if peanuts are listed, `soy` for soy lecithin, `added_sugar` for added sugar or syrups; `categoryTags`: `packaged`.
6. `tagsChecked: true`, `evidence`: `maker: <product page URL>`; `servingG`, `servingLabel` ("1 bar") and `packageG` (one bar's net weight) from the label.
7. Alias: "kind bar dark chocolate sea salt".
8. Retry the original `log_entry` with that `log_entry` call's own `idempotencyKey` and the new id.
