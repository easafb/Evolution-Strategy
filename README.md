# Optimization of the Schwefel Function using Evolution Strategies

This repository contains the implementation and statistical analysis of an Evolution Strategy (ES) algorithm applied to the Schwefel function. The project is built with the **jMetalPy** framework and includes a mutation-parameter sweep, a statistical significance test, and a scalability test across dimensions. Everything lives in a single notebook: `EvolutionStrategy.ipynb`.

## Workflow

```mermaid
flowchart TD
    A["Schwefel problem<br/>bounds -500..500"] --> B["(μ, λ) Evolution Strategy<br/>μ=10, λ=100, non-elitist"]
    B --> C["Parameter sweep<br/>distribution index 10 / 20 / 50, 10 runs each"]
    C --> D{"Kruskal-Wallis test<br/>p < 0.05?"}
    D -- yes --> E["Pick index with lowest mean fitness"]
    D -- no --> F["Fall back to default index 20.0"]
    E --> G["Scalability test<br/>10, 50, 100 dimensions"]
    F --> G
    G --> H["Matplotlib plot of best fitness"]
```

## The Problem: Schwefel Function

The Schwefel function is a non-convex, highly multimodal landscape commonly used to benchmark optimization algorithms.

$$f(x) = 418.9829 \cdot d - \sum_{i=1}^{d} x_i \sin(\sqrt{|x_i|})$$

**Key characteristics:**
* **Search space:** each variable is bounded between $-500$ and $500$.
* **Global minimum:** $f(x) \approx 0$ at $x_i \approx 420.9687$.
* **Challenge:** the global minimum lies far from the next-best local minima, so algorithms tend to converge prematurely in suboptimal valleys.

## Algorithm Configuration

A $(\mu, \lambda)$ **Evolution Strategy** from jMetalPy is used:
* **Population:** $\mu = 10$ parents, $\lambda = 100$ offspring.
* **Selection:** non-elitist (`elitist=False`) — parents are replaced every generation by the best offspring.
* **Mutation:** Polynomial Mutation with probability $1/d$ (where $d$ is the number of variables).
* **Termination:** a fixed number of function evaluations (see each experiment below).

## Experiment 1: Mutation Strength Sweep

The **distribution index** of Polynomial Mutation controls step size (lower index → larger, more exploratory steps). Three values were compared on the 30-dimensional problem:

| Setting | Value |
|---|---|
| Dimensions | 30 |
| Distribution indices | 10.0, 20.0, 50.0 |
| Runs per index | 10 |
| Evaluation budget per run | 100 |

A **Kruskal-Wallis H-test** (non-parametric) was applied to the final fitness values of the three groups. If $p < 0.05$, the index with the lowest mean fitness is selected; otherwise the notebook falls back to the default index of 20.0.

**Result (from the committed notebook run):**
* $H = 1.5174$, $p = 0.4683$ → **no statistically significant difference** between the three indices.
* The notebook therefore used the default **distribution index 20.0** for the next experiment.

> **Note:** a budget of 100 evaluations with $\lambda = 100$ amounts to roughly a single generation, so this sweep mostly reflects random initialization rather than the effect of mutation strength. Re-running the sweep with a larger budget (e.g. 5,000+ evaluations) is needed before drawing conclusions about the best index.

## Experiment 2: Scalability (Curse of Dimensionality)

Using the selected index (20.0), a single run was performed at each dimensionality, all with a budget of **10,000 evaluations**:

| Dimensions | Best fitness (lower is better, optimum = 0) |
|---|---|
| 10 | 473.98 |
| 50 | 7,719.29 |
| 100 | 19,535.14 |

The error grows sharply with dimensionality, and with this budget the algorithm does not reach the global optimum even at 10 dimensions. Results are plotted with Matplotlib in the notebook. Since each dimension was run only once, these numbers are indicative rather than statistically robust.

## Dependencies

* Python 3.8+
* `jmetalpy`
* `scipy` (Kruskal-Wallis test)
* `numpy`
* `matplotlib`

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/easafb/Evolution-Strategy.git
   cd Evolution-Strategy
   ```
2. Install the dependencies:
   ```bash
   pip install jmetalpy scipy numpy matplotlib
   ```
3. Open the notebook and run all cells in order:
   ```bash
   jupyter notebook EvolutionStrategy.ipynb
   ```
   The notebook also works in Google Colab (the first cell installs `jmetalpy`).

Results will vary between runs because the algorithm is stochastic and no random seed is set.
