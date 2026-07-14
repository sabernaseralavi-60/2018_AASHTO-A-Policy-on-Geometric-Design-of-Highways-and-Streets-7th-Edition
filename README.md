# The Green Book Companion

**An independent, interactive guide to AASHTO's *A Policy on Geometric Design of Highways and Streets*, 2018 (7th Edition)** — written for people opening the subject for the first time, and useful enough to keep open in a tab if you design roads for a living.

### 🔗 [**Read it live →**](https://sabernaseralavi-60.github.io/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/)

[![Live Site](https://img.shields.io/badge/live%20site-GitHub%20Pages-2a78d6?style=flat-square)](https://sabernaseralavi-60.github.io/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/)
[![Built with Quarto](https://img.shields.io/badge/built%20with-Quarto-1baf7a?style=flat-square)](https://quarto.org)
[![License: MIT](https://img.shields.io/badge/license-MIT-eda100?style=flat-square)](LICENSE)

![Landing page](images/screenshot-landing.png)

## What this is

Ten chapters, one per real AASHTO chapter, each its own page — the same structure you'd get flipping through the physical book (à la [*R for Data Science*](https://r4ds.hadley.nz/)), but:

- **Explained in plain language first.** Every chapter opens with a short, jargon-free summary before any formula shows up.
- **Interactive, not static.** Real design equations — stopping sight distance, minimum curve radius, passing sight distance, vertical curve K-values, intersection sight distance — are wired to sliders that recompute instantly in your browser.
- **Written from scratch.** Every explanation, analogy, and example on this site is original writing, not copied from the source text. Numeric constants (the SSD table, the friction-factor curve, the passing-sight-distance table, and so on) were checked directly against the published book so the *numbers* are trustworthy — the *prose* isn't the book's.
- **For two audiences at once.** A newcomer can skim the plain-language box, drag a slider, and walk away with real intuition. A practicing engineer can jump straight to the equation, check the cited section number, and read the calculator's source with one click.

![Interactive Stopping Sight Distance calculator](images/screenshot-calculator.png)

## Chapters

| # | Chapter | What's inside |
|---|---|---|
| 1 | [New Framework for Geometric Design](https://sabernaseralavi-60.github.io/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/ch01-new-framework.html) | Context classification, multimodal design, performance-based flexibility |
| 2 | [Design Controls and Criteria](https://sabernaseralavi-60.github.io/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/ch02-design-controls.html) | Design speed, design vehicles (interactive explorer), driver performance |
| 3 | [Elements of Design](https://sabernaseralavi-60.github.io/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/ch03-elements-of-design.html) | SSD, minimum curve radius, passing sight distance, vertical curve K-values — all with calculators |
| 4 | [Cross-Section Elements](https://sabernaseralavi-60.github.io/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/ch04-cross-section.html) | Lanes, shoulders, medians — build a cross section live |
| 5 | [Local Roads and Streets](https://sabernaseralavi-60.github.io/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/ch05-local-roads.html) | Rural vs. urban local design, minimum design speed lookup |
| 6 | [Collector Roads and Streets](https://sabernaseralavi-60.github.io/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/ch06-collector-roads.html) | Local-vs-collector speed comparison, rural-town transitions |
| 7 | [Arterial Roads and Streets](https://sabernaseralavi-60.github.io/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/ch07-arterial-roads.html) | Access management, median-treatment trade-offs |
| 8 | [Freeways](https://sabernaseralavi-60.github.io/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/ch08-freeways.html) | Full access control, weaving, a simplified lane-count estimator |
| 9 | [Intersections](https://sabernaseralavi-60.github.io/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/ch09-intersections.html) | Intersection sight distance calculator, turning-radius reference |
| 10 | [Grade Separations and Interchanges](https://sabernaseralavi-60.github.io/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/ch10-grade-separations.html) | Interchange-type comparison, ramp design, warrants |

Plus a [glossary and further reading](https://sabernaseralavi-60.github.io/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/references.html) page.

## Tech stack

Every page is a [Quarto](https://quarto.org) document with embedded [Observable JS](https://observablehq.com/) — no backend, no build server for the reader. Charts are [Observable Plot](https://observablehq.com/plot/); everything renders and recalculates entirely client-side.

## Running it locally

```bash
# requires Quarto (https://quarto.org/docs/get-started/)
git clone https://github.com/sabernaseralavi-60/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition.git
cd 2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition
quarto preview
```

`quarto render` rebuilds the static site into `docs/`, which is what GitHub Pages serves.

## Contributing

Found an error, a broken link, or a chapter that could be clearer? [Open an issue](https://github.com/sabernaseralavi-60/2018_AASHTO-A-Policy-on-Geometric-Design-of-Highways-and-Streets-7th-Edition/issues) — corrections against the official Green Book text are especially welcome.

## Disclaimer

This is an independent, fan-made educational resource. It is **not** published, endorsed, or affiliated with AASHTO in any way, and it is **not** a substitute for the official *A Policy on Geometric Design of Highways and Streets*. Do not use it for final engineering design or construction documents — for real projects, use the official Green Book and the judgment of a licensed professional engineer.

## License

[MIT](LICENSE) for the code and site content. "Green Book" and the underlying design standards belong to AASHTO; this project claims no rights over them.
