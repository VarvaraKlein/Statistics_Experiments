# Statistics_Experiments
Real statistic experiment/computer simulation. "All these restless rolling dice are chasing balance in the ice". "Osakesed tantsivad pimedas otsides oma vaikset rada".

# Stochastic Convergence & Experimental Error Modeling

A Python-based statistical simulation exploring the **Law of Large Numbers (LLN)**, convergence rates (\(\propto 1/\sqrt{N}\)), and the impact of human measurement error by comparing **Monte Carlo simulations** against **real-world physical trials**.

*(Available with built-in multilingual console & plot outputs: **English**, **Russian**, and **Spanish**)*

---

## 📌 Project Overview

In experimental physical chemistry and laboratory analytics, empirical measurements always fluctuate around theoretical expectations due to finite sample sizes and operator error. This project bridges theoretical probability and hands-on experimentation by:
1. **Vectorized Monte Carlo Simulation:** Modeling discrete random sampling (`NumPy`) across varying series counts, sample sizes, and baseline probabilities.
2. **Theoretical Benchmarking:** Comparing single-run stochastic trajectories and 1,000-run ensemble averages against analytical binomial error decay curves.
3. **Empirical Validation & Operator Error:** Ingesting real manual trial data from Excel (`Pandas`) and wrapping empirical curves in **95% human counting-error confidence corridors** alongside ± 1σ theoretical spread funnels.

---

## 📐 Mathematical Framework

For a discrete binomial process with theoretical probability p and cumulative trials N:

* **Expected Standard Deviation Corridor (± 1σ):**
  \[\sigma(\%) = \pm 100 \cdot \sqrt{\frac{p(1 - p)}{N}}\]

* **Theoretical Mean Absolute Deviation Trend:**
  \[\Delta_{\text{theory}}(\%) = 100 \cdot \sqrt{\frac{p(1 - p)}{N} \cdot \frac{2}{\pi}}\]

* **Operator Counting-Error Propagation:** Models random recording slips (± 1 count with probability \(p_{\text{err}}\)), propagating cumulative uncertainty as \(\propto \sqrt{N \cdot p_{\text{err}}}\).

---

## 📊 Key Visualizations

* **Convergence & Parameter Sensitivity:** Tracks absolute deviation vs. number of series, draws per series, and target event probability, accompanied by Pearson correlation coefficients (r).
* **Simulation vs. Physical Experiment (Absolute & Signed):** Overlays manual trial results (`experiment.xlsx`) onto theoretical ± 1σ spread funnels to distinguish random noise from systematic bias.

*(Tip: Add screenshots of your generated plots here once your 50 series are complete!)*

---

## 🚀 Quick Start

1. **Install dependencies:**
   ```bash
   pip install numpy pandas matplotlib openpyxl
   ```
2. **Set your preferred language** at the top of the script:
   ```python
   LANG = "en"  # Options: "en", "ru", "es"
   ```
3. **Run the simulation** and place your empirical data in `experiment.xlsx` (with a `fives_count` column) to generate comparative plots.
