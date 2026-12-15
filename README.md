# Oak & Willow product research

Research on the Canadian zero-waste brand at oakandwillow.store, for designing our own DIY-inspired line.

| File | What's in it |
|---|---|
| [catalog.csv](catalog.csv) | All 133 products in the shop: category, type (made in-house, sourced tool, digital, service), starting price in CAD, size, listed ingredients or materials, a short summary in our words, and the product link. Opens in Excel or Google Sheets. |
| [diy-recipes.md](diy-recipes.md) | Starting recipes for each of the 51 products the brand makes itself, built from its listed ingredients, plus safety and Canadian selling notes. |
| [process-guide.md](process-guide.md) | What makes each product family work: published ratios, temperatures, preservative and scent limits, common failures and fixes, testing, and Canadian labelling rules, each tied to a supplier or regulator source. |
| [ingredient-glossary.md](ingredient-glossary.md) | Plain-English guide to every ingredient in the catalog: what it is, its job, typical amounts, which products use it, and safety notes. |
| [us-compliance.md](us-compliance.md) | Which ingredients are allowed in the US and California, Washington's 2027 formaldehyde-releaser ban, MoCRA registration and labelling, bug-spray and toothpaste rules, and cleaner swaps. |
| [margins.csv](margins.csv) and [best-sellers-and-margins.md](best-sellers-and-margins.md) | Estimated cost per unit, gross margin and margin after labour for 29 in-house products, best-seller signals from the site, and a ranked list of where to start. |
| [starter-line.md](starter-line.md) | A 5-product starter line (shampoo bar, conditioner bar, hand-wash concentrate, dry shampoo, toilet pods) built from 14 shared ingredients, with final recipes, a Germall-free preservative choice, one shopping list and start-up costs. |
| [brand-style-notes.md](brand-style-notes.md) | How the brand's range, scents, pricing, packaging and voice work, and where a new line could stand apart. |

## Notes on the data
- Collected 14–15 December 2026 from the shop pages and the product sitemap. Some pages were read from cached copies up to about 7 weeks old; seasonal scents and prices change often.
- Prices are the "From" price shown on the site (smallest size, usually marked as sale). Per-scent and per-size prices are only visible in the site's drop-downs, which we could not read.
- `ingredients_exactly_as_listed_on_site` is copied word for word in the site's order, typos included. `ingredient_source` says whether the site gives a list, only names materials in the description, or gives nothing. 17 sourced tools and vessels were not checked because the fetch limit was reached.
- `ingredient_order_rule` explains whether order is meaningful: Canadian cosmetic labels must be in descending order (ingredients under 1% and colourants can go last in any order), but cleaning products, candles and bug sprays have no such rule, and the website text is not the legal label. `order_check` flags lists where the order clearly is not by amount (for example the leave-in conditioner lists water 5th).
- Seasonal versions' lists leave out the fragrance oil entirely.
- Seasonal and "LIMITED EDITION" items share the core product's base with a seasonal fragrance oil.
- Descriptions are summarised, not copied. Their brand name, artwork, product names and photos are theirs; use your own for anything you sell.
- The brand does not publish amounts. Recipe quantities are set inside the sourced ranges in process-guide.md, and anything without a source is marked as unsourced maker convention.
