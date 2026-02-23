# OpenBowl

🌐 **English** · [Español](README_ES.md) · [中文](README_CN.md)

📖 [Formulas](docs/formulas.md) · [Prep Methods](docs/prep-methods.md) · [Soaking](docs/soaking-protocol.md) · [Bioavailability](docs/bioavailability-hacks.md) · [Nutrition Data](docs/nutrition-methodology.md) · [FAQ](docs/faq.md)

**An open-source, nutrient-dense daily bowl. Versioned like software, eaten like food.**

<p align="center">
  <img src="assets/setup-overview.jpg" alt="OpenBowl setup: Joyoung machine with ingredient jars" width="600">
</p>

<p align="center">
  <em>Six ingredients, one bowl, zero guesswork.</em>
</p>

---

## The Recipe

This is where it all starts. A friend who's obsessed with biohacking and healthy aging wrote me this formula. I tried it, liked it, and thought: more people should know about this. So I put it here, with the idea of improving it over time with her help and the help of whoever wants to join.

| Ingredient   | Dry Weight | Soak Overnight? | Notes                              |
| ------------ | ---------- | --------------- | ---------------------------------- |
| Chickpeas    | 45 g       | Yes             |                                    |
| Black beans  | 45 g       | Yes             |                                    |
| White beans  | 45 g       | Yes             | Navy, cannellini, or similar       |
| Lentils      | 10 g       | Yes (for simplicity) | Could soak separately      |
| Flax seeds   | 20 g       | **No**          | Gels if soaked, add dry or last    |
| Quinoa       | 20 g       | No (rinse well) | Rinse to remove saponins           |

**Water:** 800–1200 ml, depending on how thick you want it.

<p align="center">
  <img src="assets/dry-mix-detail.jpg" alt="Dry ingredient mix inside the Joyoung jug" width="360">
</p>

<p align="center">
  <em>185 g of dry ingredients, ready for water and a cook cycle.</em>
</p>

### How to Make It

You don't need any special equipment. A pot and a blender will do.

1. **Soak** the legumes (chickpeas, black beans, white beans, lentils) for 8–12 hours, overnight.
2. **Rinse** everything well, especially quinoa (it has a bitter coating called saponins).
3. **Cook** in boiling water for about 45–55 minutes, until all legumes are completely soft.
4. **Add** flax seeds and quinoa in the last 15–20 minutes (or cook separately).
5. **Blend** to your desired texture.
6. **Adjust** water until it feels right.

**Target texture:** thick, spoonable cream. The spoon should stand up, but it's still moist. Not a drink.

> **Got a Joyoung-style soy milk maker?** That works too, and it's actually what I use daily. See [docs/prep-methods.md](docs/prep-methods.md) for details. The machine is convenient, not required.

> **Soaking details:** [docs/soaking-protocol.md](docs/soaking-protocol.md) covers what to soak, what not to, and what to do if you accidentally soaked everything together (it's fine, don't panic).

---

## Why This Exists

Most recipes live on a food blog, wrapped in a life story and seventeen ads. This one lives on GitHub. That sounds absurd, and it kind of is, but hear me out.

If this bowl is going to be one of the main things I eat, day after day, I want to know exactly what changed and when. I want to track what works and what doesn't. I want other people to be able to try it, tweak it, and tell me what they found.

Recipes are usually "a handful of this, vibes, and hope." That's fine for a dinner party. It doesn't work for something you eat every day and actually want to optimize over time.

So here we are: a GitHub repo for a bowl of legumes. Version control, changelogs, known issues, pull requests. The whole thing. Practical, open-source biohacking for a daily meal.

**The long-term goal?** To iteratively find something close to the holy grail of daily nutrition for healthy aging. Not through miracle claims or guru protocols, but through documentation, real-world testing, and honest reporting of what works. Think of it as a very slow, very delicious science experiment.

---

## The Formula System

The original recipe above is great, but it doesn't cover everything your body needs on its own. That's expected, and it's fine. The idea is to build on it in layers.

| Level     | Name         | What It Does                               |
| --------- | ------------ | ------------------------------------------ |
| Formula 1 | **BASE**     | The recipe above. Protein, fiber, minerals, satiety. |
| Formula 2 | **COMPLETE** | Base + a few simple additions to close the most common gaps. |
| Formula 3 | **PLUS++**   | Complete + optional advanced stuff for the curious. |

### Formula 1, BASE

This is the recipe you just read. ~37 g of protein, ~31 g of fiber, good iron, magnesium, folate, and more. It's a strong meal. It's not a complete diet by itself, and it doesn't pretend to be.

**What it doesn't cover:** B12, Vitamin D, iodine, EPA/DHA omega-3, vitamin C (destroyed by cooking), calcium, and depending on what else you eat, vitamins A/K and choline.

### Formula 2, COMPLETE

Take Formula 1 and add a small "cold completion pack" to cover the gaps. The idea is to make it dead simple.

| When      | What                                                                        |
| --------- | --------------------------------------------------------------------------- |
| Morning   | Fortified soy milk (calcium, vitamin D) + a piece of fruit                 |
| Main meal | OpenBowl + squeeze of lemon, iodized salt, and optionally a B12 + algae oil capsule |

That's it. Two moments in your day. Easy to remember, easy to sustain.

### Formula 3, PLUS++

For people who want to go further. Optional modules like selenium (Brazil nuts), choline (soy lecithin), creatine, targeted greens, and polyphenol timing strategies. Nothing here is required. Think of it as the experimental branch.

**Full details on all three formulas:** [docs/formulas.md](docs/formulas.md)

---

## Nutritional Coverage at a Glance

| Nutrient            | Formula 1 (Base) | Formula 2 (Complete) | Formula 3 (Plus++) |
| ------------------- | ----------------- | -------------------- | ------------------- |
| Protein             | ✅ Strong (~37 g)  | ✅ Strong             | ✅ Strong            |
| Fiber               | ✅ Excellent (~31 g) | ✅ Excellent        | ✅ Excellent         |
| Iron (non-heme)     | ✅ Good (~11 mg)   | ✅✅ + Vit C boost    | ✅✅ Optimized       |
| Zinc                | ✅ Moderate        | ✅ Moderate           | ✅ Moderate+         |
| Magnesium           | ✅ Good (~285 mg)  | ✅ Good               | ✅ Good              |
| Folate              | ✅ Excellent       | ✅ Excellent          | ✅ Excellent         |
| B12                 | ❌ Gap             | ✅ Covered            | ✅ Covered           |
| Vitamin D           | ❌ Gap             | ⚠️ Partial            | ✅ Covered           |
| Vitamin C           | ❌ Cooked out      | ✅ Added cold         | ✅ Added cold        |
| Iodine              | ❌ Gap             | ✅ Iodized salt       | ✅ Iodized salt      |
| Calcium             | ⚠️ Low             | ✅ Fortified soy milk | ✅ Covered           |
| EPA/DHA Omega-3     | ⚠️ ALA only (flax) | ✅ Algae oil          | ✅ Algae oil         |
| Selenium            | ⚠️ Variable        | ⚠️ Variable           | ✅ Brazil nut        |
| Choline             | ⚠️ Low             | ⚠️ Partial            | ✅ Soy lecithin      |

> ✅ = well covered · ⚠️ = partial or variable · ❌ = notable gap
>
> These are estimates. See [docs/nutrition-methodology.md](docs/nutrition-methodology.md) for how the numbers are calculated and where they might be off.

---

## Reporting Scales

If you try this and want to share your results (please do), here's a simple way to describe what happened:

**Texture (T0–T4):** T0 = soup, T1 = drinkable cream, T2 = thick cream, **T3 = spoonable (target)**, T4 = too dense

**Digestive tolerance (D0–D3):** D0 = no issues, D1 = mild bloating, D2 = moderate, D3 = significant discomfort

**Complexity (C1–C3):** C1 = base only, C2 = base + complete pack, C3 = full plus++ stack

**Availability (A1–A3):** A1 = supermarket only, A2 = + health store, A3 = includes supplements

---

## Want to Help?

This is an open project. If you've tried a variation, found a data error, have a different prep method, or just want to fix a typo, you're welcome to contribute. No formal process needed for small things, just open an issue or a PR.

See [CONTRIBUTING.md](CONTRIBUTING.md) for a bit more detail, but honestly, the bar is low: be specific, be kind, and if you changed the recipe, tell us how it went.

---

## More Reading

| Doc | What's in it |
| --- | ------------ |
| [docs/formulas.md](docs/formulas.md) | Full formula specs for Base, Complete, and Plus++ |
| [docs/prep-methods.md](docs/prep-methods.md) | Joyoung machine workflow + pot & blender method |
| [docs/soaking-protocol.md](docs/soaking-protocol.md) | What to soak, what not to, troubleshooting |
| [docs/bioavailability-hacks.md](docs/bioavailability-hacks.md) | How to get more nutrition out of the same food |
| [docs/nutrition-methodology.md](docs/nutrition-methodology.md) | How the numbers are estimated and where they're uncertain |
| [docs/faq.md](docs/faq.md) | Common questions answered |

---

## License

Code and templates are [MIT](LICENSE). Recipe content and docs are [CC-BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Use it, share it, improve it.

This project is maintained in English. Translations are welcome, especially Spanish.

OpenBowl is not medical advice. It's a recipe project with nutritional estimates. Your needs are your own. Talk to a professional if you're unsure.

---

*Built with legumes, markdown, and an unreasonable commitment to reproducibility.*

*Original recipe inspired by Mimi, who handed over the seed formula on a napkin, no version control attached.* 😉
