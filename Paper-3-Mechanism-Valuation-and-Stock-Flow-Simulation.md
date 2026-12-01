# FORMALIZING MICRO-CAPITAL
## Mechanism Valuation ($Y_{\text{AES}}$) and 5-Channel Macroeconomic Stock-Flow Modeling

**PAPER III — QUANTITATIVE WORKING SPECIFICATION • VERSION 0.2 DRAFT (UNDER CALIBRATION) • AUGUST 2026**

*A formal mathematical specification for measuring skill-weighted human effort, AI task-horizon substitution, competitive decay, and multi-decade household capital-foundation dynamics.*

> **Epistemic & version notice:** This specification isolates the mathematical micro-foundations and 2025–2048 stock-flow simulation previously embedded in `v0.9` of the main CAES paper, decoupling them from the foundational premise ([Paper I](Paper-1-The-0.25-Economy-Foundational-Framework.md)), applied OSINT discovery ([Paper II](Paper-2-OSINT-Problem-Mining-and-Application-Strategy.md)), and the macro-historical study ([Paper IV](Paper-4-Foundational-Engines-of-Civilization.md)). Separating this quantitative layer allows equations, dimensional constants, AI benchmarks, and simulation code (`artifacts/simulation/sim_v01.py`) to be critiqued, falsified, and re-versioned transparently. **Section 8 documents the dimensional, graduation, and endogenous-coupling upgrades queued for `v0.2`.**

---

## 1. Operational funnel-to-cash-flow interface ($C_{\text{daily}}, C_{\text{net}}$)

Linking the operational Income Engine funnel ([Paper I, Section 8](Paper-1-The-0.25-Economy-Foundational-Framework.md)) to discrete daily accounting defines gross-of-compute cash flow $C_{\text{daily}}(t)$ and net cash flow $C_{\text{net}}(t)$ (in cents per day):

$$C_{\text{daily}}(t) = I_{\text{exp}}(t) \times r_{\text{conv}}(t) \times P_{\text{unit}}(t) \times R_{\text{rep}}(t) - K_{\text{direct}}(t)$$

$$C_{\text{net}}(t) = C_{\text{daily}}(t) - K_{\text{energy}}(t), \qquad K_{\text{energy}}(t) = N_{\text{tokens}}(t) \cdot p_{\text{token}}(t) + K_{\text{infra}}(t)$$

where:
- $I_{\text{exp}}(t)$: Daily qualified buyer exposures routed from the distribution channel.
- $r_{\text{conv}}(t)$: Fraction of exposures completing a verified payment event.
- $P_{\text{unit}}(t)$: Gross price in cents per completed payment event (bundled across billing cycle $\tau_{\text{cycle}}$ so fixed processor fees do not consume micro-margins).
- $R_{\text{rep}}(t)$: Expected repeat-purchase or subscription renewal factor over $\tau_{\text{cycle}}$.
- $K_{\text{direct}}(t)$: Processor fees, marketplace commissions, non-compute fulfillment costs, and expected daily refunds.
- $K_{\text{energy}}(t)$: Daily expenditure on AI compute tokens ($N_{\text{tokens}} \cdot p_{\text{token}}$) and hosting/infrastructure rails ($K_{\text{infra}}$).

A mechanism behaves like productive capital rather than linear piecework only as marginal human maintenance per additional dollar of daily revenue approaches zero ($\partial m_{\text{maint}} / \partial C_{\text{daily}} \to 0$).

---

## 2. The Human Effort Law and the $\text{MES}_{2022}$ Skill Anchor

Evaluating a \$0.25/day mechanism requires dividing active human effort by consistent output. Raw clock-hours of "an average person" introduce two distortions: unassisted build velocity varies across orders of magnitude by background, and AI/cognitive tooling makes an unanchored human hour drift over time.

### 2.1 Historical skill standard ($\text{MES}_{2022} = 1.0$)
To establish a fixed historical reference unit, `v0.9` anchors technical execution complexity to **the average Mechatronics Engineer in 2022 ($\text{MES}_{2022} = 1.0$)**—the final baseline year prior to frontier LLM code synthesis, spanning physical/mechanical systems, electronics, closed-loop control, and software architecture.

### 2.2 Setup vs. maintenance decomposition and Apprentice-to-Master graduation
Over an amortization horizon of $T$ days, daily skill-weighted human input $E_{\text{daily}}(t)$ (in $\text{MES}_{2022}$-minutes per day) and the Human Effort Ratio $\varepsilon_{\text{human}}(t)$ are defined as:

$$E_{\text{daily}}(t) = \frac{S_{\text{setup}} \cdot M_{\text{setup}}}{T} + S_{\text{maint}} \cdot m_{\text{maint}}(t), \qquad \varepsilon_{\text{human}}(t) = \frac{E_{\text{daily}}(t)}{C_{\text{daily}}(t)}$$

On initial launch rails, a system builder absorbs complex architecture ($M_{\text{setup}}$) and wraps routine oversight into low-friction workflows ($S_{\text{maint}} \approx 0.05\,\text{MES}_{2022}$). Under Paper I's **Apprentice → Master graduation principle**, low $S_{\text{maint}}$ is **entry scaffolding, not a permanent ceiling**: as an operator scales a mechanism from \$0.25/day toward \$100+/day or detaches onto an independent stack, they deliberately invest higher-skill engineering, delegation, or strategic management ($S_{\text{maint}} \uparrow$) while expanding $C_{\text{daily}}(t)$ orders of magnitude faster.

| Launch cadence profile ($C_{\text{daily}} = 25\text{¢/d}$, $T = 365\text{d}$) | Setup ($M_{\text{setup}}, S_{\text{setup}}$) | Maintenance ($m_{\text{maint}}, S_{\text{maint}}$) | Daily effort ($E_{\text{daily}}$) | Effort ratio ($\varepsilon_{\text{human}}$) | Structural classification |
| --- | --- | --- | --- | --- | --- |
| **One-time rail setup** | $60\text{m}$ @ $0.05\,\text{MES}$ | $0\text{m/d}$ @ $0.05\,\text{MES}$ | $0.0082\,\text{MES-m/d}$ | $0.00033\,\text{MES-m/¢/d}$ | Pure micro-capital asset; stackable |
| **Monthly checklist oversight** | $60\text{m}$ @ $0.05\,\text{MES}$ | $2\text{m/d}$ @ $0.05\,\text{MES}$ | $0.108\,\text{MES-m/d}$ | $0.0043\,\text{MES-m/¢/d}$ | Viable launch micro-engine on shared rails |
| **5-min/day routine task** | $30\text{m}$ @ $0.05\,\text{MES}$ | $5\text{m/d}$ @ $0.05\,\text{MES}$ | $0.254\,\text{MES-m/d}$ | $0.0102\,\text{MES-m/¢/d}$ | Transitional signal; requires batching or automation |
| **Unabstracted engineer task** | $120\text{m}$ @ $1.0\,\text{MES}$ | $5\text{m/d}$ @ $1.0\,\text{MES}$ | $5.33\,\text{MES-m/d}$ | $0.213\,\text{MES-m/¢/d}$ | Unleveraged engineering labor at micro-scale |

---

## 3. Non-human compute energy and task-horizon equivalence ($\Phi_{\text{skill}}$)

Replacing human maintenance with automated agents shifts effort from biological hours (capped at 24 hours/day) into horizontally scalable compute tokens. Anchoring AI capability to **METR's 50%-Task-Completion Time Horizon ($H_{50}(m, t)$)**—the task duration (in $\text{MES}_{2022}$-minutes) that model $m$ completes autonomously at $50\%$ reliability at epoch $t$:

$$H_{50}(m, t) = H_{50}(m, t_0) \cdot 2^{(t - t_0) / T_{\text{double}}}, \qquad P_{\text{pass}}(m, k, t) = \frac{1}{1 + \left(\dfrac{H_{\text{MES}}(k)}{H_{50}(m, t)}\right)^{\beta_m}}$$

Accounting for human verification and rework $H_{\text{rework}}(k)$ when an autonomous run fails (with probability $1 - P_{\text{pass}}$) over effective token budget $\bar{N}_{\text{eff}}(m, k, t)$ gives Token-to-$\text{MES}_{2022}$ Skill Equivalence:

$$\Phi_{\text{skill}}(m, k, t) = \frac{\max\!\Big(0, \; P_{\text{pass}}(m, k, t) \cdot H_{\text{MES}}(k) - \big(1 - P_{\text{pass}}(m, k, t)\big) \cdot H_{\text{rework}}(k)\Big)}{\bar{N}_{\text{eff}}(m, k, t)} \quad \left[\frac{\text{MES}_{2022}\text{-min}}{\text{token}}\right]$$

In `v0.9` (`sim_v01.py`), synthetic token-skill energy was written as $E_{\text{token}}(t) = N_{\text{tokens}}(t) \cdot p_{\text{token}}(t) \cdot \Phi_{\text{skill}}(m, k, t)$ *(see Section 8 for the `v0.2` revision separating monetary compute cost from rework drag)*. The $\Phi_{\text{skill}}$ curve captures **the Horizon Cliff**: assigning an un-decomposed $15\text{-minute}$ engineering task to a short-horizon model ($H_{50} \le 8\text{ min}$) drives rework above time saved ($\Phi_{\text{skill}} = 0$), whereas decomposing rails into $2\text{-minute}$ modular checks or routing to verified long-horizon agents restores positive net skill substitution:

| Model Class $m$ (`sim_v01.py` reference) | Horizon $H_{50}(m,t)$ | Pass Rate ($15\text{m}$ Task) | $\Phi_{\text{skill}}$ ($15\text{m}$ / $1\text{k}$ tok) | Pass Rate ($2\text{m}$ Subtask) | $\Phi_{\text{skill}}$ ($2\text{m}$ / $1\text{k}$ tok) | Rail Role |
| --- | --- | --- | --- | --- | --- | --- |
| **Small Classifier / Router (8B)** | $1.5\text{ min}$ | $2.5\%$ | $0.000$ | $38.7\%$ | $0.201$ | Fast intent/schema routing only |
| **Mid-Tier Chat LLM (70B)** | $8.0\text{ min}$ | $26.8\%$ | $0.000$ | $90.2\%$ | $1.137$ | Decomposed $2\text{m}$ modular checks |
| **Frontier Coding/Tool Agent** | $50.0\text{ min}$ | $87.3\%$ | $0.985$ | $99.4\%$ | $0.793$ | Autonomous parser/workflow repair |
| **Frontier Verified Agent** | $110.0\text{ min}$ | $96.0\%$ | $1.475$ | $99.8\%$ | $0.998$ | Guarded multi-step pipeline maintenance |

---

## 4. Decay ($L_{\text{decay}}^{\text{total}}$), copycat crowding ($\kappa_{\text{crowd}}$), and extractive penalty ($\chi_{\text{evil}}$)

Left unmaintained, every real-world mechanism decays as APIs change, equipment wears, buyer needs shift, and imitators enter. Total decay factor $L_{\text{decay}}^{\text{total}}(t)$ is bounded strictly above $1.0$:

$$L_{\text{decay}}^{\text{total}}(t) = \Big(1 + \lambda_{\text{drift}}(t) + \kappa_{\text{crowd}}(t)\Big) \cdot (1 + \chi_{\text{evil}})^2 > 1$$

1. **Technical and market drift ($\lambda_{\text{drift}}(t) > 0$):** Baseline fractional decay from upstream software changes, physical depreciation, and shifting buyer preferences.
2. **Copycat crowding ($\kappa_{\text{crowd}}(t) > 0$):** Models competitive imitation attracted by net profitability $C_{\text{net}}(t)$, divided down by niche demand headroom ($D_{\text{headroom}}$ — paced internally via **capacity-gated slotting**), replication difficulty ($1 + S_{\text{clone}} \cdot M_{\text{clone}}$), ongoing product iteration velocity ($1 + V_{\text{novelty}}$), and brand/community/switching moat ($1 + M_{\text{comm}}$):
   $$\kappa_{\text{crowd}}(t) = \frac{C_{\text{net}}(t)}{D_{\text{headroom}}(t) \times \big(1 + S_{\text{clone}} \cdot M_{\text{clone}}\big) \times \big(1 + V_{\text{novelty}}(t)\big) \times \big(1 + M_{\text{comm}}(t)\big)}$$
3. **Extractive penalty ($\chi_{\text{evil}} \ge 0$):** Penalizes spam, deceptive lock-in, scalping, or zero-sum toll-boothing ($\chi_{\text{evil}} > 0$), which provoke chargebacks, platform bans, and regulatory enforcement.

---

## 5. Tail-risk ($R_{\text{risk}}^{\text{eff}}$), necessities parity ($C_{\text{real}}$), and recursive output ($Y_{\text{AES}}$)

### 5.1 Entropy ratio and tail-risk exposure
$$\Sigma_{\text{entropy}}(t) = \frac{E_{\text{token}}(t)}{L_{\text{decay}}^{\text{total}}(t)}, \qquad R_{\text{risk}}^{\text{eff}}(t) = p_{\text{fail}}\big(L_{\text{decay}}^{\text{total}}(t)\big) \times \frac{L_{\text{liability}}}{C_{\text{real}}(t)} \times (1 + \chi_{\text{evil}})^2$$

### 5.2 Real necessities basket ($B_{2022}$) and survival labor freed
Deflating nominal net cash flow by the cost of a baseline 2022 necessities basket $B_{\text{col}}(t) / B_{2022}$ (shelter, food, utilities, healthcare, essential transport) anchors real purchasing power $C_{\text{real}}(t)$, while comparing real output against real net hourly wage $W_{\text{real}, 2022}(t)$ measures **minutes of compulsory survival labor freed per day**:

$$C_{\text{real}}(t) = \big[C_{\text{daily}}(t) - K_{\text{energy}}(t)\big] \times \frac{B_{2022}}{B_{\text{col}}(t)}, \qquad L_{\text{freed}}(t)\;[\text{min/day}] = 60 \times \frac{C_{\text{real}}(t)}{W_{\text{real}, 2022}(t)}$$

### 5.3 Operational longevity confidence ($\mathcal{C}_{\text{conf}}$) and master recursive index ($Y_{\text{AES}}$)
$$\mathcal{C}_{\text{conf}}(t) = \left(1 - e^{-T_{\text{obs}} / \tau_{\text{cycle}}}\right) \times \left(\frac{T_{\text{horizon}}}{T_{\text{horizon}} + \tau_{\text{cycle}}}\right)$$

$$y_{\text{AES}}(t) = \sum_{i=1}^{N} \frac{C_{\text{real}, i}(t) \cdot \mathcal{C}_{\text{conf}, i}(t)}{1 + \varepsilon_{\text{human}, i}(t) + \gamma \, \Sigma_{\text{entropy}, i}(t) + R_{\text{risk}, i}^{\text{eff}}(t)}$$

$$Y_{\text{AES}}(t) = \mathcal{R}(t) \cdot \Big[ (1 - \alpha) \, Y_{\text{AES}}(t-1) + \alpha \, y_{\text{AES}}(t) \Big], \qquad \mathcal{R}(t) = \frac{1}{1 + \dfrac{\max\big(0, \; Y_{\text{AES}}(t-1) - y_{\text{AES}}(t)\big)}{Y_{\text{AES}}(t-1) + \delta}}$$

---

## 6. Master variable reference and illustrative numerical profiles

| Symbol | Variable Name | `v0.9` Unit | Role in Specification |
| --- | --- | --- | --- |
| $\text{MES}_{2022}$ | Historical Skill Unit | $1.0 = \text{2022 Mechatronics Eng.}$ | Pre-LLM technical proficiency anchor |
| $M_{\text{setup}}, S_{\text{setup}}$ | Setup Time & Skill | Minutes, $\text{MES}_{2022}$ | Build effort amortized over $T$ days |
| $m_{\text{maint}}, S_{\text{maint}}$ | Maint. Time & Skill | Min/day, $\text{MES}_{2022}$ | Recurring human oversight effort |
| $\varepsilon_{\text{human}}(t)$ | Human Effort Ratio | $\text{MES-min / (¢/day)}$ | Skill-weighted human effort per daily cent *(normalized in `v0.2`)* |
| $\Phi_{\text{skill}}(m, k, t)$ | Token Skill Equiv. | $\text{MES-min / token}$ | Net human engineering minutes saved per token |
| $L_{\text{decay}}^{\text{total}}(t)$ | Total Decay Factor | Dimensionless ($> 1.0$) | Drift + copycat crowding amplified by $(1+\chi_{\text{evil}})^2$ |
| $\kappa_{\text{crowd}}(t)$ | Copycat Crowding | Dimensionless ($> 0$) | Imitation pressure relative to headroom, friction, novelty & moat |
| $R_{\text{risk}}^{\text{eff}}(t)$ | Tail-Risk Exposure | Dimensionless | Expected failure loss relative to daily real output |
| $C_{\text{real}}(t)$ | Real Net Output | 2022 necessities-¢ / day | Net daily cash flow deflated by $B_{\text{col}}(t)/B_{2022}$ |
| $\mathcal{C}_{\text{conf}}(t)$ | Longevity Confidence | Score $\in (0, 1)$ | Cycle survival $\times$ forward autonomous horizon |
| $Y_{\text{AES}}(t)$ | Recursive Output Index | 2022 necessities-¢ / day | Consistency-gated autonomous net output |

| Synthetic Mechanism Profile ($C_{\text{real}} = 25\text{¢/d}$) | $\varepsilon_{\text{human}}$ | $L_{\text{decay}}^{\text{total}}$ | $\Sigma_{\text{entropy}}$ & $R_{\text{risk}}^{\text{eff}}$ | $\mathcal{C}_{\text{conf}}(90\text{d})$ | Recursive $Y_{\text{AES}}(90\text{d})$ | Qualitative Behavior Illustrated |
| --- | --- | --- | --- | --- | --- | --- |
| **A. Low-Maintenance Rail Asset** ($\chi_{\text{evil}} = 0$) | $0.0012$ | $1.03$ | $\Sigma = 0.02$, $R = 0.01$ | $0.91$ | $22.05\text{ ¢/d}$ ($88\%$) | Low human drag + multi-cycle durability |
| **B. Unabstracted Manual Script** ($\chi_{\text{evil}} = 0$) | $0.2130$ | $1.15$ | $\Sigma = 0.00$, $R = 0.08$ | $0.60$ | $11.58\text{ ¢/d}$ ($46\%$) | Penalized by daily engineering labor |
| **C. Extractive Spam / Scalp Bot** ($\chi_{\text{evil}} = 1.5$) | $0.0050$ | $8.44$ | $\Sigma = 0.45$, $R = 3.10$ | $0.14$ | $0.31\text{ ¢/d}$ ($1\%$) | Collapsed by ban horizon & tail-risk |
| **D. One-Off Viral Fluke** ($25\text{¢}$ on $d=1$, then $0$) | $0.0100$ | $1.20$ | $\Sigma = 0.01$, $R = 0.02$ | $0.03$ | $0.00\text{ ¢/d}$ ($0\%$) | Filtered out by $\mathcal{R}(t)$ gate |

---

## 7. Five-channel macroeconomic stock-flow framework (2025–2048)

`artifacts/simulation/sim_v01.py` tracks **132 million U.S. households** across four wealth tiers (Bottom 50%, 50th–90th, 90th–99th, Top 1%) and four generational cohorts (Silent/Boomer, Gen X, Millennial, Gen Z/Alpha) over 2025–2048 across five explicit channels: (1) Legacy Private Wealth Stocks ($\approx \$160.0\text{T}$ Fed DFA baseline), (2) Intergenerational Transfers ($\$124\text{T}$ Cerulli window), (3) Democratic Government Outlays ($\$7.0\text{T/yr}$ CBO baseline), (4) Labor Income & Outside-Option Bargaining ($\$15.0\text{T/yr}$ initial), and (5) Newly Formed Productive Capital Foundations ($K_{\text{CAES}}(t)$).

> **Methodological qualification:** In `sim_v01.py`, Scenario 0, Scenario 1, and Scenario 2 set `annual_churn`, `caes_yield_rate`, `procurement_access_b50`, and 2048 mean output via **exogenous branch constants** rather than computing them dynamically from Sections 1–5. The outputs below illustrate accounting sensitivity under those assumed parameters rather than endogenous proof:

| Accounting Projection (2048 / Cumulative 2025–2048, Real 2022 USD) | Scenario 0: High-Friction Baseline (`22%` Churn, `12%` Yield) | Scenario 1: High-Churn Cheap Tools (`48%` Churn, `14%` Yield) | Scenario 2: Low-Churn Fractal Rails (`8.5%` Churn, `28%` Yield, `6.5%` Proc.) |
| --- | --- | --- | --- |
| **Bottom 50% Active Ownership Participation** | $2.0\%$ | $6.2\%$ | $29.8\%$ ($19.7\text{M}$ households) |
| **50th–90th Percentile Participation** | $2.7\%$ | $6.8\%$ | $32.3\%$ ($17.1\text{M}$ households) |
| **Exogenous Mean Bottom 50% Output (2048)** | $\$1.85/\text{day}$ | $\$3.10/\text{day}$ | $\$14.80/\text{day}$ |
| **Bottom 50% CAES Capital Stock (2048)** | $\$0.084\text{T}$ | $\$0.125\text{T}$ | $\$2.186\text{T}$ |
| **Bottom 50% Total Net Worth Stock (2048)** | $\$8.05\text{T}$ ($1.30\%$ share) | $\$8.15\text{T}$ ($1.32\%$ share) | $\$17.39\text{T}$ ($2.67\%$ share) |
| **50th–90th Total Net Worth Stock (2048)** | $\$128.36\text{T}$ ($20.69\%$ share) | $\$128.47\text{T}$ ($20.73\%$ share) | $\$146.37\text{T}$ ($22.44\%$ share) |

---

## 8. Open calibration audit & `v0.2` revision roadmap

1. **Strict dimensional homogeneity in $y_{\text{AES}}(t)$:** Multiply $\varepsilon_{\text{human}}(t)$ by a reference skill-wage conversion constant $w_{\text{MES}}$ (in $\text{¢}/\text{MES}_{2022}\text{-min}$) so human effort is expressed as a dimensionless imputed labor-cost ratio invariant to currency or time-unit scaling.
2. **Eliminating the $\Phi_{\text{skill}}$ penalty inversion:** Because monetary token cost $K_{\text{energy}}$ is already subtracted in $C_{\text{net}} = C_{\text{daily}} - K_{\text{energy}}$, replace $\Sigma_{\text{entropy}}$ in the denominator with **expected autonomous verification/rework drag** $(1 - P_{\text{pass}}) \cdot H_{\text{rework}}$ so smarter models increase rather than penalize $Y_{\text{AES}}$.
3. **Inflation parity in $L_{\text{freed}}(t)$:** Standardize on the real-to-real ratio $60 \cdot C_{\text{real}}(t) / W_{\text{real}, 2022}(t)$ (already corrected in Section 5.2 above).
4. **Aggregate niche capacity, slotting & bilateral license modeling:** Replace single-slot $D_{\text{headroom}}$ constants with aggregate niche demand divided by active competitors, and model bilateral Merchant-of-Record licensing, right-tail enterprise graduation, and entity-retained welfare-cliff compounding wrappers explicitly.
5. **Endogenous two-sector stock-flow coupling (`sim_v02.py`):** Derive cohort churn, yield, reservation wages, and digital-vs-physical necessity supply feedback endogenously from the micro-equations while enforcing strict double-entry conservation of household receipts.
