# GutSync catalog rules

_Generated from GutSync's server constants. Edits to this file are overwritten._

The rules `create_food`, `create_substance` and `update_catalog_item` state on the fields they govern, word for word.

## Food or substance

Food vs substance — classify by where the gut signal lives, not the "supplement" label: food = carries a material food-chemistry trigger (allergen, FODMAP, fat) at typical dose, even as a powder (whey/pea protein); substance = chemically inert or taken for a mechanism (collagen, psyllium husk, fish oil, creatine, probiotics, medications). Only foods carry triggerTags, so misfiling drops the signal.

## Dishes

Dishes: a dish eaten as one thing (a homemade recipe the person repeats, a restaurant meal) is one food listing its ingredients (create_food's ingredients), each resolved like a log item; its tags come from them, so triggerTags is refused on a dish. List what it contains and never judge its chemistry; triggerTags is for a single ingredient or product.

## Name

Name: the name people naturally call it, singular unless naturally plural ("Banana", "Black beans"). Use "Base (qualifier)" only for close sibling variants of one canonical thing — "Milk (whole)", "Magnesium (glycinate)" — and keep standalone names when the modifier is the product identity ("Almond milk", never "Milk (almond)"). No quantities, sizes, or preparation — except supplements where strength is the SKU ("Vitamin D3 5000IU" yes; "Ibuprofen 200mg" no).

## Brand

Brand: the company behind the item: the restaurant for a menu item, the store for a store brand, otherwise the manufacturer. A branded name must still name this one product on its own. A distinctive product or menu name stands alone ("Diet Coke"/"Coca-Cola", "Doritos Nacho Cheese"/"Frito-Lay", "Big Mac"/"McDonald's"), and a company people don't say never goes in the name (not "Frito-Lay Doritos"). When the item's own words are generic, a food anyone makes or sells, lead the name with the brand people say, even though it repeats the brand field: "Trader Joe's Pita Chips"/"Trader Joe's", "Chobani Greek Yogurt"/"Chobani", "Chipotle Chips"/"Chipotle", "Chick-fil-A Cobb Salad"/"Chick-fil-A". Labels show the brand once, and the brand + name lookup reads it once. A named brand is a hard constraint, flavor is soft: resolve to the brand's umbrella item unless the user named the flavor; when only flavored SKUs exist, create a flavor-less brand umbrella with the brand's typical tags rather than dropping to a generic or guessing a flavor. Substances: leave brand EMPTY for OTC/Rx drugs whose name already carries it (Advil, Tylenol PM); fill it only where manufacturers genuinely compete on the same compound.

## Aliases

Aliases: the person's other phrasings for this item ("Oat Milk Latte" -> ["oat latte", "oatmilk latte"]), never a name or phrase another item already answers to (the server refuses it as a conflict). Not for patching a bad canonical name, and no "<brand> <category>" filler.

## Unknown details

If an unresolved detail changes the item's identity, ingredient makeup, brand, form, or likely trigger profile, ask the user or research before creating — neither a hyper-generic nor a hyper-specific guess.
