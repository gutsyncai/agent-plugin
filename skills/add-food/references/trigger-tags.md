# GutSync trigger-tag rubric

_Generated from GutSync's server constants. Edits to this file are overwritten._

The tags `create_food` and `update_catalog_item` accept, with the definitions the seeded catalog and the in-app agent tag by. Tag every one whose definition fits what the item contains, never how a person reacts to it.

## Trigger tags (`triggerTags`)

"Judged at" says how much has to be there. "Any amount" tags fire on any amount, sides and sauces included. "Typical serving" tags are judged for the whole item at a typical serving, so garlic-infused oil can be `allium` without being `high_fodmap`.

Two rules from the rubric apply to every tag: highly refined oils carry no tag from their source (soybean oil is not `soy`), and flavour names are not ingredients (a hazelnut creamer has no `tree_nut`).

| Tag | Label | Judged at | Definition |
| --- | --- | --- | --- |
| `dairy` | Dairy | any amount | Contains cow, goat, or sheep milk solids (lactose or milk protein), such as milk, cream, butter, cheese, yogurt, whey, or casein. |
| `gluten` | Gluten | any amount | Contains wheat, barley, rye, or an ingredient made from them. |
| `egg` | Egg | any amount | Contains egg white, egg yolk, or whole egg. |
| `soy` | Soy | any amount | Contains soy protein, soy lecithin, or soy isoflavones (tofu, soy sauce, tempeh, edamame); tracked apart from legume. |
| `peanut` | Peanut | any amount | Contains peanut or a peanut-derived ingredient; tracked apart from tree nut and legume. |
| `tree_nut` | Tree Nut | any amount | Contains a tree nut: almond, walnut, cashew, pecan, pistachio, hazelnut, macadamia, or Brazil nut. |
| `sesame` | Sesame | any amount | Contains sesame seeds, tahini, or sesame oil (toasted or cold-pressed), such as a sesame-seed bun, hummus, or a dish finished with sesame oil. |
| `fish` | Fish | any amount | Contains finfish or an ingredient made from it, such as salmon, tuna, anchovies (in Caesar dressing and Worcestershire sauce), fish sauce, or bonito; shellfish has its own tag. |
| `shellfish` | Shellfish | any amount | Contains a crustacean or mollusk, such as shrimp, crab, lobster, crawfish, clams, mussels, oysters, scallops, squid, or octopus, or an ingredient made from one (oyster sauce, shrimp paste, clam broth). |
| `high_fodmap` | High FODMAP | typical serving | Carries elevated FODMAPs (lactose, fructans, galactans, polyols, or excess fructose) at a typical serving, per Monash guidance. |
| `allium` | Allium | any amount | Contains onion, garlic, leek, shallot, chive, or another allium. |
| `legume` | Legume | any amount | Contains beans, lentils, chickpeas, peas, or another pulse; soy and peanut have their own tags. |
| `cruciferous` | Cruciferous | any amount | Contains broccoli, cauliflower, cabbage, Brussels sprouts, kale, or another cruciferous vegetable. |
| `sugar_alcohol` | Sugar Alcohol | any amount | Contains a sugar alcohol such as sorbitol, xylitol, erythritol, maltitol, or mannitol. |
| `nightshade` | Nightshade | any amount | Contains tomato, potato, eggplant, or bell or chili peppers. |
| `caffeine` | Caffeine | any amount | Contains a meaningful amount of caffeine. |
| `alcohol` | Alcohol | any amount | Contains ethanol. |
| `high_fat` | High Fat | typical serving | Fat supplies the largest share of the item's calories, or it is the full-fat version of its class (whole milk, ribeye, full-fat yogurt); judged by calorie share, not grams per 100 g. |
| `spicy` | Spicy | typical serving | Capsaicin-forward or culturally hot. |
| `artificial_sweetener` | Artificial Sweetener | any amount | Contains a non-sugar sweetener such as aspartame, sucralose, acesulfame K, saccharin, or stevia glycosides. |
| `added_sugar` | Added Sugar | typical serving | Contains sugar added as an ingredient (cane sugar, corn syrup, or honey in a sweetened product); pure single-ingredient sweeteners such as honey or maple syrup, and the sugar naturally in fruit or milk, do not count. |
| `histamine` | Histamine | typical serving | A high-histamine food: aged or fermented cheese, cured meat, fermented drinks, or fish that was not flash-frozen. |
| `carbonated` | Carbonated | any amount | Contains dissolved carbon dioxide, like soda, sparkling water, or beer. |

## Reading a label into tags

The rules `create_food` and `update_catalog_item` state on `triggerTags`, word for word:

Reading an ingredient list: a tag judged on any amount needs an ingredient the list names. The Contains line adds its allergens even when the list hides them in a flavoring. "May contain", shared-equipment lines, and "spices" or "natural flavor" alone add nothing.

Typical-serving tags (high_fodmap, high_fat, spicy, added_sugar, and histamine) are judged for the whole item, so besides the list they can rest on the nutrition panel, on how the item is sold, or on its class, as each line below says. An ingredient in a seasoning blend, or listed after salt, is a seasoning amount: it still sets its any-amount tags but makes no typical-serving tag on its own (onion powder in a chip seasoning is allium, not high_fodmap). How each is judged:
- high_fodmap: a FODMAP source as the item itself or a main ingredient, elevated at a typical serving per Monash guidance.
- high_fat: from the nutrition panel (fat g × 9 against protein and carbohydrate g × 4); without a panel, the regular full-fat version of a fatty class (fried chips, whole milk, ribeye) is high_fat.
- spicy: hot peppers as a main ingredient, or the item is sold as hot or spicy.
- added_sugar: sugar, syrup or honey added to a sweetened product; a panel's 0 g added sugars rules it out.
- histamine: an aged or fermented cheese, cured meat, fermented drink, or fish that was not flash-frozen, as the item itself or a main ingredient.

Close calls go the opposite way on checked and unchecked foods. On a food whose tags you mark checked, list a typical-serving tag that is still a close call after that: an extra tag only adds the day to that tag's exposed side, while a tag missing from a checked food counts the day as free of it. On an unchecked food, list only tags you are sure of: a tag it does not list already counts as unknown, so a guessed tag only adds a false exposure.

## When tags count as checked

The rule the same tools state on `tagsChecked`, word for word:

Checked tags (tagsChecked): checked means you have this exact item's complete ingredient list from a source below and judged every trigger tag against it, using the nutrition panel when the source shows one. A panel is not required: without one, high_fat goes by class as its line above says. GutSync then reads every tag the food does not list as absent, so a wrong check is a false "free of".

Sources, best first: the label itself (the user's photo or reading of the package); the maker's own product page, or for a restaurant dish the restaurant's ingredient or allergen page; a major retailer's page showing the ingredient statement; the ingredients the user lists. A third-party food database counts only when none of those is reachable and it shows the full ingredient list of this exact item (brand, name and flavor). Never a source: a recipe or copycat, another brand's or flavor's version, a forum, a results-page snippet, your memory, or the tags of a similar catalog item. For a generic whole food (banana, brown rice), a mainstream nutrition reference counts. Without a source, leave the tags unchecked and list only the tags the name makes certain.

## When a dish counts as checked

The rule the same tools state on `tagsChecked` for a dish, word for word:

Checked dishes (tagsChecked on a food made of ingredients): it is about who supplied the ingredient list, not about each ingredient's tags, which GutSync checks food by food and carries up to the dish. Checked when the user said what is in the dish, when the restaurant's ingredient or allergen page or the maker's page lists its ingredients, or when the user cooks it from a recipe page that lists them. Unchecked when you inferred the ingredients from the dish's name or a similar recipe, or have only a menu description, which names highlights and leaves out the rest. Take the user's list as given: never ask them whether it is complete. An unchecked dish leaves every trigger it does not carry unknown; a checked one leaves unknown only what its unchecked ingredients do.

## Computed tags (never set these)

GutSync computes these from the amounts in a sitting. They are not accepted on a food.

| Tag | Definition |
| --- | --- |
| `lactose` | Lactose, the milk sugar, at or above the cut-off in one sitting: summed from the amounts in a meal's dairy, never tagged by hand. |
| `fructan` | Fructans (the FODMAP in wheat, rye, barley, onion, and garlic) at or above the cut-off in one sitting: summed from a meal's amounts, never tagged by hand. |
| `gos` | Galacto-oligosaccharides (the FODMAP in beans, lentils, and chickpeas) at or above the cut-off in one sitting: summed from a meal's amounts, never tagged by hand. |
| `polyol` | Sorbitol or mannitol (the FODMAP polyols in stone fruit, apples, pears, mushrooms, and cauliflower) at or above the cut-off in one sitting: summed from a meal's amounts, never tagged by hand. |
| `excess_fructose` | Fructose in excess of glucose (the FODMAP in apples, pears, mango, honey, agave, and high-fructose corn syrup) at or above the cut-off in one sitting: summed from a meal's amounts, never tagged by hand. |

## Food categories (`categoryTags`)

How the food is sourced or prepared: every category whose definition fits.

| Tag | Label | Definition |
| --- | --- | --- |
| `ultra_processed` | Ultra Processed | An industrial formulation, such as candy, soda, processed cheese, or chips. |
| `packaged` | Packaged | Sold as a shelf-stable or refrigerated packaged good. |
| `restaurant` | Restaurant | A dish typically eaten at a sit-down restaurant. |
| `fast_food` | Fast Food | A branded fast-food chain item. |
| `homemade` | Homemade | Prepared from scratch in a home kitchen. |
| `fried` | Fried | Deep-fried or pan-fried in a significant amount of oil. |
| `fermented` | Fermented | Made by microbial fermentation, such as aged cheese, yogurt, sauerkraut, kimchi, kombucha, beer, or wine. |
| `raw` | Raw | Eaten unpasteurized or uncooked, such as raw milk, sashimi, or steak tartare. |
| `whole_food` | Whole Food | Minimally processed, with only basic added ingredients (salt, cultures, rennet) and nothing industrial such as added sugar, emulsifiers, gums, colorings, or flavorings. |
