# CAES Paper Suite (4-Paper Modular Architecture)

To prevent versioned mathematical formulas, simulation parameters, dated OSINT scrapes, and broad historical essays from entangling with one another, CAES is organized into **four independent, modular papers**. Each paper is maintained in Markdown alongside synchronized LibreOffice (`.odt`) and Word (`.docx`) editions:

| Paper | Focus & Architectural Role | Markdown Master | LibreOffice `.odt` & Word `.docx` |
| --- | --- | --- | --- |
| **Paper 1 (`v1.0`)**<br>*The \$0.25 Economy: Capital Formation as Infrastructure* | **Foundational Specification:** Universal economic & institutional specification: the \$0 → \$0.25 causal threshold, Payment Events, Income Construction Ladder, AI limits & human liability, how growing foundations create better jobs, polarity shift on falling labor participation, the 6 infrastructure layers & 5 mandatory invariants, and a clean bridge to Paper II. | [`Paper-1-The-0.25-Economy-Foundational-Framework.md`](Paper-1-The-0.25-Economy-Foundational-Framework.md) | [`.odt`](Paper%201%20-%20The%20$0.25%20Economy%20-%20Capital%20Formation%20as%20Infrastructure%20v1.0.odt) · [`.docx`](Paper%201%20-%20The%20$0.25%20Economy%20-%20Capital%20Formation%20as%20Infrastructure%20v1.0.docx) |
| **Paper 2 (`v0.9`)**<br>*The CAES Reference Implementation: Fractal Rails, OSINT Discovery & The \$0.25 Lab* | **Complete CAES Implementation Blueprint:** Part I covers the Fractal Rail & Governance Mechanism (absorbed layers, bilateral MoR licensing, slotting, physical/education rails, `1099`/LLC cliff wrappers, \$0.25 Lab); Part II covers the OSINT Signal Stack, AI Problem Miner, Money Graphs, Conversion, and Staged Experiments. | [`Paper-2-OSINT-Problem-Mining-and-Application-Strategy.md`](Paper-2-OSINT-Problem-Mining-and-Application-Strategy.md) | [`.odt`](Paper%202%20-%20CAES%20OSINT%20Problem%20Mining%20and%20Application%20Strategy%20v0.9.odt) · [`.docx`](Paper%202%20-%20CAES%20OSINT%20Problem%20Mining%20and%20Application%20Strategy%20v0.9.docx) |
| **Paper 3 (`v0.2` Draft)**<br>*CAES Mechanism Valuation and Stock-Flow Simulation* | **Quantitative Valuation & Macro Modeling Spec:** Formal micro-equations ($\text{MES}_{2022}$, $\varepsilon_{\text{human}}$, $\Phi_{\text{skill}}$, $\kappa_{\text{crowd}}$, $Y_{\text{AES}}$), the 5-channel 2025–2048 household stock-flow framework, and the `v0.2` dimensional/endogenous calibration roadmap. | [`Paper-3-Mechanism-Valuation-and-Stock-Flow-Simulation.md`](Paper-3-Mechanism-Valuation-and-Stock-Flow-Simulation.md) | [`.odt`](Paper%203%20-%20CAES%20Mechanism%20Valuation%20and%20Stock-Flow%20Simulation%20v0.2.odt) · [`.docx`](Paper%203%20-%20CAES%20Mechanism%20Valuation%20and%20Stock-Flow%20Simulation%20v0.2.docx) |
| **Paper 4 (`v0.1` Skeleton)**<br>*Foundational Engines of Civilization* | **Historical & Institutional Study Skeleton:** How civilization turned seven elite monopolies (literacy, sanitation, energy, law, accounting, science, compute) into universal grids—and why leaving **capital formation** unfinished strands modern workers between Stone Age cash flow and sawed-off Guild walls. | [`Paper-4-Foundational-Engines-of-Civilization.md`](Paper-4-Foundational-Engines-of-Civilization.md) | [`.odt`](Paper%204%20-%20Foundational%20Engines%20of%20Civilization%20%28Skeleton%20v0.1%29.odt) · [`.docx`](Paper%204%20-%20Foundational%20Engines%20of%20Civilization%20%28Skeleton%20v0.1%29.docx) |

## Publishing Switch (`exe.bot/research`)

Which papers appear live on [`exe.bot/research`](https://exe.bot/research) is controlled by the root [`index.json`](index.json) manifest (fetched directly via GitHub Raw CDN with no app rebuild required).

Each entry in `index.json` has a `"published"` boolean switch:

```json
{
  "slug": "the-025-economy",
  "path": "Paper-1-The-0.25-Economy-Foundational-Framework.md",
  "published": true,
  "order": 1,
  "category": "CAES — Capital Formation",
  "title": "The $0.25 Economy: Capital Formation as Infrastructure",
  "date": "2026-08",
  "summary": "...",
  "tags": ["caes", "economics", "capital-formation", "infrastructure"]
}
```

- **Turn a paper on:** Set `"published": true`, commit, and `git push` to `main`. It appears at `exe.bot/research/<slug>` once GitHub Raw's cache refreshes (~1–5 minutes, or immediately via the Research Viewer **Refresh** button).
- **Hide a paper:** Set `"published": false` and push. Because `index.json` is present, the viewer never falls back to listing arbitrary `.md` files in the repo—only entries with `"published": true` (or omitted) are shown.
- **Add a new paper:** Add the `.md` file to this repo, add an entry under `"posts"` in `index.json` with `"published": true`, and push.
- **Note on visibility:** Because `raw.githubusercontent.com` serves from a public repository, `"published": false` only hides drafts from `exe.bot/research`; the raw `.md` files remain readable on GitHub.

## Rebuilding `.odt` and `.docx` Editions

Run [`../artifacts/paper/build_split_papers.py`](../artifacts/paper/build_split_papers.py) to regenerate all three `.docx` and `.odt` files deterministically from the CAES document template. Historical monolithic drafts (`v0.8` and `v0.9`) remain preserved untouched in [`../artifacts/paper/`](../artifacts/paper/source-map.md).

[Project map](../README.md) · [Migration & provenance log](../artifacts/paper/source-map.md)
