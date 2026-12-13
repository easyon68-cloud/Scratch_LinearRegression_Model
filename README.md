# Scratch_LinearRegression_Model

# 📈 Linear Regression From Scratch

Learn how machine learning really works by building **linear regression with gradient descent** using only NumPy, no scikit-learn.

[![Python](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/numpy-only-orange.svg)](https://numpy.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

👉 **Live demo:** `https://YOUR-USERNAME.github.io/linear-regression-from-scratch/` *(see "Publish the dashboard" below)*

## ✨ What's inside

| Part | Description |
|---|---|
| 📓 `notebooks/Linear_Regression_Scratch_explained.ipynb` | Beginner-friendly, step-by-step explanation with the maths, code and charts |
| 📓 `notebooks/Linear_Regression_Scratch_original.ipynb` | My first version, kept for reference |
| 🎮 `docs/index.html` | **Playground**: click to add points, change learning rate, replay training |
| 📊 `docs/index.html` (Dashboard tab) | Equation, cost, R², cost curve, "valley" chart, training log |
| 🐍 `src/linear_regression.py` | Small reusable `LinearRegressionScratch` class |

## 🧠 The idea in 30 seconds

We want a line `ŷ = m·x + c` that fits the data.

1. **Cost** (how wrong are we?): `J = 1/(2n) · Σ (ŷ − y)²`
2. **Gradient** (which way is downhill?): `∂J/∂m = 1/n · Σ (ŷ − y)·x`
3. **Update** (take a small step): `m = m − α · ∂J/∂m`
4. Repeat until the cost stops going down.

`α` (the *learning rate*) is the step size: too small is slow, too big overshoots.

## 🚀 Quick start

```bash
git clone https://github.com/YOUR-USERNAME/linear-regression-from-scratch.git
cd linear-regression-from-scratch
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/Linear_Regression_Scratch_explained.ipynb
```

Run the module directly:

```bash
python src/linear_regression.py
```

```python
from src.linear_regression import LinearRegressionScratch
model = LinearRegressionScratch(learning_rate=0.01, iters=500, fit_intercept=False)
model.fit([1, 2, 3, 4], [2, 4, 6, 8], m0=3)
print(model.m, model.predict(10))   # ~2.0  ~20.0
```

## 🎮 Dashboard and Playground

Open `docs/index.html` in any browser (just double-click, no server needed).

* **Playground tab:** click the chart to add points, then press ▶ to watch the line learn.
* **Dashboard tab:** equation, cost, R², convergence status, cost-vs-iteration and cost-vs-slope charts.
* Try `α = 0.6` to see **divergence**, and `α = 0.0001` to see learning that is far too slow.

### Publish the dashboard (free, GitHub Pages)
1. Push the repo to GitHub (below).
2. Repo → **Settings → Pages**.
3. Source: **Deploy from a branch**, Branch: `main`, Folder: `/docs`. Save.
4. After about a minute your site is live at `https://YOUR-USERNAME.github.io/linear-regression-from-scratch/`.

## 📁 Structure

```
linear-regression-from-scratch/
├── docs/index.html          # dashboard + playground
├── notebooks/               # explained + original notebooks
├── src/linear_regression.py # reusable class
├── requirements.txt
├── LICENSE
└── README.md
```

## 🔑 What I learned
* A model is just parameters + a cost + an update rule.
* Learning rate matters a lot.
* Gradient descent's answer matches the exact formula (`np.polyfit`).

## 🗺️ Next steps
- [ ] Multiple features (multivariate regression)
- [ ] Feature scaling
- [ ] Polynomial regression
- [ ] Logistic regression from scratch

## 📄 License
MIT. Replace `MohammedAsif` in `LICENSE` with your name.
