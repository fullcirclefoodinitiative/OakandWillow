# Likely best sellers and profit margins

**This is an estimate.** The brand publishes no sales numbers, so the best-seller ranking comes from signals on its own site, and the margins come from our DIY recipes priced with US supplier bulk prices. The full numbers are in [margins.csv](margins.csv).

## How it was worked out

- **Best-seller signals** come from the site's Best Sellers page and homepage, checked 15 Dec 2026, plus which products have refills or seasonal versions.
- **Retail price** is the brand's "From" price (usually the smallest size), converted to USD at 1 CAD = 0.6958 USD, the Bank of Canada rate on 11 Dec 2026.
- **Ingredient cost** uses our recipes in `diy-recipes.md`:
  - Priced from small-business bulk sizes (35–55 lb bags, 5 lb oils): baking soda $0.72/lb, citric acid $2.28/lb, SCI $5.69/lb, coconut oil $2.59/lb, shea butter $3.90/lb, soy wax $4.00/lb, CAPB $3.64/lb, lavender oil $37.42/lb, orange oil $14.94/lb (Bulk Apothecary); BTMS-50 $17.72/lb (Wholesale Supplies Plus).
  - **Estimated, not looked up:** the other ingredients, such as mango butter, cetyl alcohol, panthenol and the specialty oils. The `ingredient_prices` column in the CSV says which kind each row uses.
- **Packaging** (jar, tin, bag, label) is my estimate, not a quote.
- **Labour** is an estimated number of minutes per unit, valued at $25 an hour.
- **Not included:** shipping, payment fees, website costs, insurance and waste. Real net margins will be lower.
- **Sizes are assumed** where the site doesn't state them (bath bombs, candle, sprays, dishwasher powder, perfume). Those rows say "assumed".

## What the brand pushes as best sellers

Tagged "Best seller":
- Solid Dish Soap
- Toilet Cleaning Pods (their founding product)
- Laundry Powder
- Solid Shampoo
- Solid Conditioner
- Leave-In Conditioner Concentrate
- Dry Shampoo
- Soap Buttons
- Lip Butter
- Eco-friendly Brush Bundle (bought in, not made)

On the Best Sellers page without a tag: Foaming Hand Wash Concentrate, Dishwasher Powder, Toothpaste Tablets, Body Butter, Air Freshener. Most of the tagged products also come in seasonal versions, which suggests they sell steadily enough to refresh every season.

## Margins at a glance (gross margin, then margin after labour)

| Product | Retail USD | Cost/unit | Gross | After labour | Best-seller signal |
|---|---|---|---|---|---|
| Leave-In Conditioner Concentrate | $22.27 | $2.22 | 90% | 75% | Tagged |
| Foaming Hand Wash Concentrate | $9.05 | $0.59 | 93% | 75% | Best Sellers page |
| Solid Shampoo (full bar, price assumed C$20) | $13.92 | $2.03 | 85% | 70% | Tagged |
| Dry Shampoo | $13.22 | $2.22 | 83% | 67% | Tagged |
| Solid Conditioner | $13.92 | $2.72 | 80% | 65% | Tagged |
| Lip Butter | $6.26 | $0.93 | 85% | 59% | Tagged |
| Solid Dish Soap (refill) | $6.61 | $1.57 | 76% | 45% | Tagged, first product shown |
| Toilet Cleaning Pods (25) | $5.91 | $1.20 | 80% | 37% | Tagged, founding product |
| Laundry Powder (75 loads) | $11.83 | $5.77 | 51% | 23% | Tagged |
| Soap Buttons (300) | $11.13 | $4.32 | 61% | **−32%** | Tagged |

Others with high margins but no best-seller signal: Solid Perfume (96% gross), Pre-Wash Scalp Oil (88%), body oil, room spray and sugar scrub (82–86%).

## Ranked: where I'd start

1. **Shampoo and conditioner bars.** They're tagged best sellers with 65–70% margin after labour. They're light and small, so they're cheap to ship, and they show off the "no plastic bottle" story best. Drop the Germall Plus (see `us-compliance.md`).
2. **Foaming hand wash concentrate.** The best margin of the cleaning range, a quick powder mix, and it builds repeat refill orders.
3. **Dry shampoo.** A tagged best seller and the simplest recipe in the catalog (three powders). It also sells a $14 sprayer alongside it.
4. **Leave-in conditioner concentrate.** The highest price and a strong margin. Treat it as a second-wave product, because it's a water-based cream: it needs a preservative, careful process and stability testing before sale.
5. **Toilet pods and solid dish soap.** These are the brand's signature best sellers and the easiest things to get a buyer to try, but the margin after labour is only about 37–45%.
   - Pods are slow to press by hand; a multi-cavity mould or small press would help.
   - Dish soap ties up stock for a 4–10 week cure.
   - Good for drawing in customers, not for profit.

**Skip or rethink:**
- **Soap buttons.** At $25 an hour they lose about 32% per pack, unless you can make 300 tiny soaps in well under 20 minutes.
- **Hand-dipped birthday candles.** Too slow: about −17% after labour at $25 an hour.
- **Laundry powder.** About a 50% gross margin (23% after labour), and it's heavy, so shipping will eat most of the rest. Sell it locally or in bulk refills only.
- **Soy candles.** About 59% gross, mostly because of the jar and wick costs.

## Big caveats

- Shipping will change the ranking. Heavy powders (laundry, floor, dishwasher, bath salts) cost much more to ship than bars and oils.
- These margins use the brand's Canadian prices converted to USD. US shoppers may pay more or less. Check what US zero-waste shops charge before setting prices.
- Run a small batch of each product and weigh the real yields before trusting any of these numbers.
