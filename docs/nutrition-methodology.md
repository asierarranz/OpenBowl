[← Home](../README.md) · [Formulas](formulas.md) · [Prep Methods](prep-methods.md) · [Soaking](soaking-protocol.md) · [Bioavailability](bioavailability-hacks.md) · **Nutrition Data** · [FAQ](faq.md)

# Nutrition Estimation Methodology

How the nutritional numbers in this project are estimated, and why you should treat them as useful approximations, not lab results.

---

## Data Sources

Estimates come from:

1. **USDA FoodData Central** (primary), the U.S. Department of Agriculture's food composition database. Values are based on dry weight of raw ingredients.
2. **Standard food composition tables**, used to cross-reference where discrepancies exist.
3. **Manufacturer labels**, for fortified products (soy milk, nutritional yeast) where fortification levels vary by brand.

All values are for **dry weight** of ingredients as measured before soaking.

---

## How We Calculate

For each ingredient: look up the nutritional content per 100 g (dry/raw) in USDA FoodData Central, multiply by the recipe amount, and sum across all ingredients. Then apply cooking loss estimates where relevant.

### Cooking Losses

| Nutrient     | Estimated Loss | Notes                                         |
| ------------ | -------------- | --------------------------------------------- |
| Folate       | 30–50%         | Water-soluble, significant heat degradation   |
| Vitamin C    | 70–90%         | Assumed negligible after cooking               |
| Thiamine (B1)| 20–30%         | Moderate heat sensitivity                     |
| Riboflavin   | 10–20%         | Relatively stable                             |
| Minerals (Fe, Zn, Mg, Ca) | ~5–10% | Heat-stable, but some leach into cooking water |
| Protein      | Negligible     | Heat changes structure but not total content  |
| Fiber        | Negligible     | Heat-stable                                   |

**Important:** In OpenBowl, the cooking water is consumed (legumes are blended in their cooking liquid), so mineral leaching losses are largely recovered. This is a genuine advantage of the bowl format.

---

## Sources of Uncertainty

**Ingredient variability:** Mineral content (especially selenium, zinc, iron) varies depending on where the crop was grown and soil conditions. "Chickpeas" covers many varieties with different profiles. Protein content can vary 15–20% between batches.

**Fortified products:** Calcium, vitamin D, and B12 levels in soy milk vary dramatically between brands and countries. "Nutritional yeast" is not inherently a B12 source, only fortified brands are. Always check labels.

**Bioavailability:** The numbers in the tables represent total content, not absorbed amount. How much you actually absorb depends on the form of the nutrient, what you eat it with, and individual factors like gut health and iron status. See [bioavailability-hacks.md](bioavailability-hacks.md).

---

## Confidence Levels

| Estimate Type           | Confidence  | Why                                             |
| ----------------------- | ----------- | ----------------------------------------------- |
| Macros (protein, carbs, fat, fiber) | **High** | Well-characterized, minimal cooking impact |
| Major minerals (Fe, Zn, Mg) | **Moderate** | Good database values, but ingredient variability is real |
| Trace minerals (Se, I)  | **Low**     | Highly dependent on soil and origin             |
| Water-soluble vitamins  | **Moderate** | Cooking losses add uncertainty                 |
| Fortified product content | **Variable** | Brand-dependent, check labels                |
| Bioavailable amounts    | **Low–Moderate** | Depends on individual factors and meal composition |

---

## Coverage by Formula Level

Estimated coverage as a percentage of daily targets. Ranges reflect uncertainty.

| Nutrient          | Formula 1 (Base)  | Formula 2 (Complete) | Formula 3 (Plus++) |
| ----------------- | ----------------- | -------------------- | ------------------- |
| Protein           | 60–75%            | 60–75%               | 60–75%+             |
| Fiber             | 100%+             | 100%+                | 100%+               |
| Iron (total)      | 50–70%            | 50–70% + Vit C boost | 50–70% + optimized  |
| Zinc              | 50–70%            | 50–70%               | 60–80%              |
| Magnesium         | 65–90%            | 65–90%               | 70–95%              |
| Folate            | 80–120%           | 80–120%              | 80–120%             |
| B12               | 0%                | 100%+                | 100%+               |
| Vitamin D         | 0%                | 20–40%               | 80–100%             |
| Vitamin C         | ~0% (cooked)      | 50–100%              | 80–120%             |
| Iodine            | 0–5%              | 60–100%              | 80–100%             |
| Calcium           | 15–25%            | 50–80%               | 70–100%             |
| EPA + DHA         | Negligible        | 60–100%              | 80–120%             |
| Selenium          | 10–80% (variable) | 10–80% (variable)    | 80–120%             |
| Choline           | 15–30%            | 25–45%               | 40–70%              |

**Caveats:** percentages are for the bowl and formula additions only, not your entire day. "100%+" means the serving likely meets the full daily target. Ranges reflect ingredient variability, cooking losses, and brand differences. Iron represents total content, not absorbed amount.

---

## How to Improve These Estimates

Contributions to nutritional accuracy are particularly welcome:

- **Lab testing:** If you have access to food composition analysis, testing the actual prepared bowl would be invaluable.
- **Regional data:** Legume nutritional profiles vary by region.
- **Brand data:** Documented fortification levels for specific soy milk or nutritional yeast brands help everyone.
- **Research:** Relevant studies on non-heme iron absorption with specific co-factors.

Open an issue with the `nutrition-data` label or submit a PR.

---

*Approximate knowledge consistently applied beats precise knowledge you never look up. These numbers are good enough to make informed decisions, and the project gets more accurate with every contribution.*
