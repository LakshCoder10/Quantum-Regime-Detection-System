# ⚛️ Quantum Regime Detection System

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-IBM%20Quantum-6929C4?style=for-the-badge&logo=ibm&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Production-22C55E?style=for-the-badge)
![Hardware](https://img.shields.io/badge/Hardware-Real%20IBM%20Quantum-FF6B35?style=for-the-badge&logo=ibm&logoColor=white)
![Plotly](https://img.shields.io/badge/Visualizations-Plotly%20Dark-3D4DB7?style=for-the-badge&logo=plotly&logoColor=white)

**A production-grade hybrid quantum-classical system that detects stock market regimes using real IBM quantum hardware.**

*Quantum kernels. Variational circuits. 12 extraordinary visualizations. All in one Jupyter notebook.*

---

[📓 Open Notebook](#-getting-started) · [🧠 How It Works](#-how-it-works) · [📊 Visualizations](#-visualizations) · [⚙️ Installation](#-installation) · [🔬 Quantum Architecture](#-quantum-architecture)

</div>

---

## 🌐 What Is This?

Markets don't behave the same way all the time. They cycle through distinct structural **regimes** that drive returns, volatility, and correlations in completely different ways. Identifying which regime you're in — and predicting when it's about to change — is one of the most valuable edges in quantitative finance.

This system detects **4 market regimes** in real time:

| Regime | Characteristics | What Works |
|--------|----------------|------------|
| 🟢 **Bull Trending** | Low vol, sustained uptrend, momentum | Momentum strategies, long equity |
| 🔴 **Bear Crisis** | High correlation, everything falls | Defensive positioning, gold, bonds |
| 🟡 **High Volatility Crash** | Fat tails, VIX spike, correlation→1 | Hedges, vol strategies, cash |
| 🔵 **Low Volatility Grind** | Range-bound, mean-reverting | Mean reversion, income strategies |

What makes this different from every other regime detector: **it runs on real IBM quantum hardware.**

---

## 🧠 How It Works

This is a **hybrid quantum-classical system** — it combines the power of quantum computing with proven classical models into a single ensemble.

```
Raw Market Data (10 assets, 5 years)
        │
        ▼
Feature Engineering (21 features)
        │
        ▼
PCA Dimensionality Reduction (→ 4-6 components)
        │
   ┌────┴────────────────────────────────────┐
   │                                         │
   ▼  QUANTUM LAYER                          ▼  CLASSICAL LAYER
ZZFeatureMap + PauliFeatureMap           Hidden Markov Model (4 states)
        │                                Markov Switching Autoregression
Quantum Kernel Matrix                    Gaussian Mixture Model
(FidelityQuantumKernel)                         │
        │                                        │
PegasosQSVC Classifier                          │
TwoLocal Variational Ansatz                     │
        │                                        │
        └────────────────┬───────────────────────┘
                         │
                         ▼
              Ensemble Probability Vector
         (40% Quantum / 20% HMM / 20% MSA / 20% GMM)
                         │
                         ▼
              Regime Label + Transition Matrix
              + Rolling Entropy Warning Signal
                         │
                         ▼
           12 Interactive Plotly Visualizations
```

---

## ⚛️ Quantum Architecture

### Feature Encoding
Classical financial features are encoded into quantum states using two circuits:

- **ZZFeatureMap** — 4 qubits, 2 reps, captures pairwise nonlinear correlations via ZZ entanglement
- **PauliFeatureMap** — custom Z and ZZ Pauli operators for richer feature space coverage

### Quantum Kernel
The core of the quantum advantage: a **Fidelity Quantum Kernel** computed via `FidelityQuantumKernel` from Qiskit Machine Learning. This maps financial feature vectors into an exponentially large quantum Hilbert space where regime boundaries become linearly separable — the quantum kernel trick.

### Variational Ansatz
A **TwoLocal** variational circuit with RY/RZ rotations and CNOT entanglement, trained via COBYLA optimization to maximize inter-regime distance in quantum feature space. Quantum analog of a variational autoencoder.

### Classifier
**PegasosQSVC** — a quantum SVM that scales significantly better than standard QSVM, making it viable on today's NISQ hardware.

### Real Hardware
All quantum computations run on real IBM quantum backends via `qiskit_ibm_runtime`. The system automatically selects the least busy operational backend with ≥5 qubits and batches circuit evaluations efficiently to minimize credit usage.

---

## 📊 Visualizations

The dashboard (`quantum_regime_dashboard.html`) contains 12 fully interactive Plotly dark-theme panels:

| # | Panel | Description |
|---|-------|-------------|
| 1 | **Master Regime Timeline** | SPY candlestick war map with regime-colored background, VIX overlay, transition markers |
| 2 | **Ensemble Probability Stream** | Stacked area chart of all 4 regime probabilities over time |
| 3 | **Regime Transition Matrix** | 4×4 annotated heatmap + Sankey flow diagram |
| 4 | **Quantum vs Classical Kernel** | Side-by-side kernel matrix comparison with difference panel |
| 5 | **Quantum Circuit Diagrams** | ZZFeatureMap and TwoLocal circuits as interactive network graphs |
| 6 | **Feature Radar Fingerprints** | Spider chart showing regime fingerprint across all features |
| 7 | **Regime Statistics Dashboard** | Return, volatility, Sharpe, drawdown per regime with error bars |
| 8 | **Duration Violin Plots** | Regime duration distributions + Kaplan-Meier survival curves |
| 9 | **Entropy Warning Signal** | Rolling regime uncertainty with danger zones and historical event annotations |
| 10 | **Circuit Expressibility Plot** | Variational ansatz expressibility vs Haar-random distribution |
| 11 | **Cross-Asset Correlation Map** | How SPY-TLT, SPY-GLD, SPY-HYG correlations shift across regimes |
| 12 | **Live Status Panel** | Bloomberg-terminal-style current regime dashboard with transition forecasts |

---

## 📦 Installation

### Prerequisites
- Python 3.10+
- IBM Quantum account (free at [quantum.ibm.com](https://quantum.ibm.com))
- Jupyter Lab or Jupyter Notebook

### Install Dependencies

```bash
pip install qiskit qiskit-ibm-runtime qiskit-machine-learning qiskit-aer \
            hmmlearn statsmodels yfinance plotly scikit-learn \
            pandas numpy scipy matplotlib pylatexenc tqdm
```

### IBM Quantum Setup

```python
from qiskit_ibm_runtime import QiskitRuntimeService

QiskitRuntimeService.save_account(
    channel='ibm_quantum',
    token='YOUR_TOKEN_HERE',
    overwrite=True
)
```

Get your token from [quantum.ibm.com](https://quantum.ibm.com) → Account → API Token.

---

## 🚀 Getting Started

```bash
git clone https://github.com/LakshCoder10/Quantum-Regime-Detection-System.git
cd Quantum-Regime-Detection-System
jupyter lab quantum_regime_detection.ipynb
```

Run cells in order. The notebook handles everything automatically:
- ✅ Pulls 5 years of live market data
- ✅ Engineers 21 financial features
- ✅ Falls back to AerSimulator if hardware queue is long
- ✅ Saves quantum kernel matrix to disk (no recomputation needed)
- ✅ Generates full interactive HTML dashboard

> **Tip:** On first run, set `USE_REAL_HARDWARE = False` to validate on the local AerSimulator. Flip to `True` when ready to submit to real IBM hardware.

---

## 📁 Repository Structure

```
Quantum-Regime-Detection-System/
│
├── quantum_regime_detection.ipynb   # Main notebook — run this
├── quantum_regime_dashboard.html    # Interactive dashboard output
├── quantum_kernel_matrix.npy        # Saved kernel matrix (generated on first run)
├── kernel_dates.npy                 # Corresponding date index
├── requirements.txt                 # All dependencies
└── README.md
```

---

## 🛠️ Tech Stack

| Category | Tools |
|----------|-------|
| **Quantum** | Qiskit, Qiskit Runtime, Qiskit Machine Learning, Qiskit Aer |
| **Quantum Models** | FidelityQuantumKernel, PegasosQSVC, TwoLocal, ZZFeatureMap |
| **Classical Models** | HMM (hmmlearn), Markov Switching (statsmodels), GMM (scikit-learn) |
| **Data** | yfinance, pandas, numpy |
| **Visualization** | Plotly (dark theme), matplotlib |
| **Optimization** | COBYLA, scipy |

---

## ⚠️ NISQ Hardware Limitations

This system runs on real NISQ (Noisy Intermediate-Scale Quantum) hardware. Known limitations:

- **Shot noise** — kernel values have statistical uncertainty; more shots = better estimates but higher credit cost
- **Decoherence** — qubit coherence times limit circuit depth; kept to 4 qubits and shallow circuits
- **Transpilation overhead** — circuits are recompiled for each backend's native gate set
- **Queue wait times** — real hardware jobs may queue for minutes to hours depending on demand

On a fault-tolerant quantum computer, these limitations disappear entirely — and the quantum kernel advantage becomes much more significant at scale.

---

## 🔮 What's Next

- [ ] Connect regime output directly to a quantum portfolio optimizer
- [ ] Live data feed for real-time regime inference
- [ ] Backtesting engine with P&L reporting per regime signal
- [ ] Extend to options pricing with regime-aware volatility surface
- [ ] Multi-asset regime detection across equities, crypto, and commodities

---

## 👤 Author

**LakshCoder10**

Built with 🧠 quantum computing, ⚛️ Qiskit, and way too much curiosity about markets.

---

## 📄 License

MIT License — use it, build on it, just keep the attribution.

---

<div align="center">

If this project helped you or blew your mind, drop a ⭐ — it means a lot.

**[⭐ Star this repo](https://github.com/LakshCoder10/Quantum-Regime-Detection-System)**

</div>
