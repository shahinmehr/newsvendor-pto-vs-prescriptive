# Best Forecast ≠ Best Decision — a Newsvendor Illustration

A small, self-contained notebook showing one idea: **in operational decisions under
uncertainty, the most accurate forecast does not always give the best decision.**

I built it while reading Schmidt & Pibernik (2025), *"Data-driven inventory control for
large product portfolios: A practical application of prescriptive analytics"*
(European Journal of Operational Research, 322(1), 254–269), to make the
*predict-then-optimize* vs. *prescriptive* distinction concrete for myself on the classic
**newsvendor** problem. It is a teaching example on synthetic data, not a research result.

## The idea

We order a quantity `q` before demand `D` is known. Being short costs `cu` per unit (lost
sales); being over costs `co` per unit (waste). The cost is asymmetric, and the optimal
order is the **critical fractile** of the demand distribution, `q* = F⁻¹(cu / (cu + co))`.

The notebook compares four ways of choosing `q`. Three of them mirror models from the paper:

| Method | Idea | In the paper |
| --- | --- | --- |
| **PTO** | Forecast mean demand, *assume* a Normal distribution, then order at the fractile | "Predict-Then-Optimize" |
| **SAA** | Feature-blind empirical quantile (naive baseline) | "SAA" baseline |
| **wSAA (kNN)** | Empirical quantile over feature-similar history — no distribution assumption | "wSAA" (weighted SAA) |
| **Oracle** | True conditional quantile — irreducible cost (lower bound) | — |

The demand process is deliberately **skewed and heteroskedastic**, which is what breaks the
convenient "Normal residuals, one global sigma" assumption behind PTO. A high service level
(critical ratio 0.90) is used on purpose: the paper shows the forecast-vs-decision gap is
largest where the cost asymmetry is strongest.

The paper's full model (GwSAA) goes further: it is multi-period and multi-product and adds
*cross-learning across related products*. Here we use the single-period, single-product
newsvendor — the basic building block — so the core idea is easy to see.

## Result

![decision cost comparison](decision_cost_comparison.png)

PTO produces an **accurate demand forecast** (lowest MSE, by construction) yet the **most
expensive decisions** among the data-driven methods, because translating a point forecast
through a misspecified distribution mishandles the asymmetric cost. The prescriptive
wSAA (kNN) approach optimises the decision objective directly and lands close to the oracle —
roughly an **8% lower decision cost than PTO** in this run.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook newsvendor_pto_vs_prescriptive.ipynb
```

## Caveat

Synthetic data and a single-period, single-product design, meant only to make the concept
tangible. Natural extensions: learned weights (e.g. Random Forest) instead of kNN, and
cross-learning across related products rather than fitting each product alone.

## Note on tooling

I used an AI assistant to help build and refine this notebook. The concept, the questions,
and the understanding are mine; the implementation was pair-programmed.
