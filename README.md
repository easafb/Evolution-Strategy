# Optimization of the Schwefel Function using Evolution Strategies

This repository contains the implementation and statistical analysis of an Evolution Strategy (ES) algorithm designed to optimize the Schwefel function. The project was built using the **jMetalPy** framework and includes hyperparameter tuning, statistical validation, and scalability testing.

## The Problem: Schwefel Function

The Schwefel function is a complex, non-convex, and highly multimodal mathematical landscape commonly used to benchmark optimization algorithms. 

$$f(x) = 418.9829 \cdot d - \sum_{i=1}^{d} x_i \sin(\sqrt{|x_i|})$$

**Key Characteristics:**
* **Search Space:** bounded between $-500$ and $500$ for each dimension.
* **Global Minimum:** $f(x) = 0$, located at $x_i = 420.9687$. 
* **Challenge:** The global minimum is geometrically distant from the next best local minima. The landscape is designed to deceive algorithms into converging prematurely in suboptimal local valleys.

## Algorithm Architecture

The optimization is performed using a $(\mu, \lambda)$ **Evolution Strategy**:
* **Population:** $\mu = 10$ (Parents), $\lambda = 100$ (Offspring).
* **Selection:** Non-elitist. Only the best offspring survive to become the new parents, enforcing strict continuous evolution.
* **Exploration Operator:** Polynomial Mutation.
* **Termination Criterion:** $5,000$ function evaluations.

## Experimental Methodology & Statistical Validation

To determine the optimal mutation strength for escaping the Schwefel function's local minima, a parameter sweep was conducted on the **Distribution Index** of the Polynomial Mutation (testing values such as 10.0, 20.0, and 50.0). Each configuration was run 10 times to account for stochastic variance.

A **Kruskal-Wallis H-test** (a non-parametric statistical method) was applied to the results to prove statistical significance. 

**Findings:**
* The test yielded a **p-value < 0.05**, mathematically proving that mutation strength significantly impacts performance.
* **Index 10.0** emerged as the optimal parameter. A lower distribution index creates a more aggressive mutation (larger step sizes), granting the algorithm the required **exploration** capability to jump out of wide local minima.

## Scalability Testing (Curse of Dimensionality)

Using the statistically proven optimal parameter (Index 10.0), the algorithm's scalability was tested across increasing levels of complexity. The problem was evaluated at:
* **10 Dimensions**
* **50 Dimensions**
* **100 Dimensions** (Budget increased to 10,000 evaluations)

The results are plotted using Matplotlib to visualize how the error margin scales as the search space expands exponentially.

## Dependencies

* Python 3.8+
* `jmetalpy`
* `scipy` (for Kruskal-Wallis statistical testing)
* `matplotlib` & `numpy` (for data visualization and array operations)

## How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/schwefel-evolution-strategy.git](https://github.com/your-username/schwefel-evolution-strategy.git)
