# JP Morgan Quantitative Research Virtual Experience

[![JP Morgan](https://img.shields.io/badge/JP%20Morgan-Quantitative%20Research-blue)](https://www.theforage.com/)
[![Python](https://img.shields.io/badge/Python-3.9+-green)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

> Solutions to the JP Morgan Chase & Co. Quantitative Research Virtual Experience Program on Forage

---

## 📋 Program Overview

This repository contains my solutions to the **JP Morgan Quantitative Research Virtual Experience** program. The program simulates real-world quantitative research tasks performed by quants at JP Morgan, covering commodities pricing, derivatives valuation, and credit risk modeling.

**Skills Demonstrated:**
- Time series analysis and forecasting
- Derivatives pricing and valuation
- Credit risk modeling (PD, LGD, EAD)
- Feature engineering and discretization
- Python programming with pandas, numpy, scikit-learn

---

## 🎯 Tasks Overview

| Task | Topic | Key Deliverable |
|------|-------|-----------------|
| [Task 1](#task-1-natural-gas-price-analysis) | Natural Gas Price Analysis | Price estimation model with seasonality |
| [Task 2](#task-2-storage-contract-pricing) | Commodity Storage Contracts | Contract valuation function |
| [Task 3](#task-3-credit-risk-pd-model) | Credit Risk PD Model | Probability of default prediction |
| [Task 4](#task-4-fico-score-bucketing) | FICO Score Bucketing | Optimal discretization for ML models |

---

## 📊 Task 1: Natural Gas Price Analysis

### Problem Statement
A commodity desk needs to estimate natural gas prices for any given date to help price storage contracts and analyze trading opportunities. Build a model that captures price patterns and enables interpolation/extrapolation.

### Approach
- Analyzed historical natural gas price data to identify patterns
- Identified strong **seasonality** (winter peaks, summer troughs)
- Built a regression model combining **linear trend** with **Fourier series** for seasonal components
- Created a price estimation function for any arbitrary date

### Key Results
| Metric | Value |
|--------|-------|
| Model | Linear Trend + Fourier Seasonality |
| Seasonality Period | 12 months |
| Key Insight | Winter prices ~40% higher than summer |

### Solution
📓 [T1_natural_gas_price_analysis.ipynb](Solutions/T1_natural_gas_price_analysis.ipynb)

---

## 💰 Task 2: Storage Contract Pricing

### Problem Statement
A trading desk wants to value natural gas storage contracts. The contract allows buying gas at one date, storing it, and selling at a later date. Need to build a pricing function that accounts for storage costs, injection/withdrawal constraints, and price differentials.

### Approach
- Used the price model from Task 1 for buy/sell price estimation
- Modeled storage costs (fixed + variable based on volume and duration)
- Accounted for injection/withdrawal rate constraints
- Built a contract valuation function: `price_contract(injection_dates, withdrawal_dates, volumes, prices, storage_cost, injection_rate, withdrawal_rate)`

### Key Formula
```
Contract Value = Σ(Sell Price × Volume) - Σ(Buy Price × Volume) - Storage Costs
```

### Key Results
| Metric | Value |
|--------|-------|
| Optimal Strategy | Buy summer, sell winter |
| Price Spread | ~$2-3/MMBtu seasonal difference |
| Storage Cost Impact | Significant on profitability |

### Solution
📓 [T2_storage_contract_pricing.ipynb](Solutions/T2_storage_contract_pricing.ipynb)

---

## 🏦 Task 3: Credit Risk PD Model

### Problem Statement
Build a probability of default (PD) model to predict which borrowers are likely to default on their loans. Use the PD estimates to calculate expected loss for the loan portfolio, enabling proper loss provisioning.

### Approach
- Analyzed 10,000 loan records with borrower characteristics
- Engineered features: debt-to-income ratio, payment-to-income ratio
- Compared multiple classifiers (Logistic Regression, Decision Tree, Random Forest, Gradient Boosting)
- Selected **Logistic Regression** for interpretability and regulatory compliance
- Implemented Expected Loss calculation: `EL = PD × LGD × EAD`

### Key Formula
$$\text{Expected Loss} = \text{Probability of Default} \times \text{Loss Given Default} \times \text{Exposure at Default}$$

### Key Results
| Metric | Value |
|--------|-------|
| Model | Logistic Regression |
| AUC-ROC | 1.00 |
| Error Rate | 0.37% |
| Portfolio Default Rate | 18.51% |
| Expected Loss | $7.42M (17.84% of exposure) |
| Recovery Rate | 10% |

### Features Used
- `credit_lines_outstanding`
- `debt_to_income`
- `payment_to_income`
- `years_employed`
- `fico_score`

### Solution
📓 [T3_credit_risk_model.ipynb](Solutions/T3_credit_risk_model.ipynb)

---

## 📈 Task 4: FICO Score Bucketing

### Problem Statement
A colleague's ML model requires categorical inputs, but FICO scores are continuous (300-850). Find the optimal way to discretize FICO scores into buckets that maximize predictive power for default classification.

### Approach
- Compared three bucketing strategies:
  1. **Equal-Width**: Fixed interval bins
  2. **Equal-Frequency**: Quantile-based bins
  3. **IV-Optimized**: Recursive splitting to maximize Information Value
- Used **Weight of Evidence (WoE)** and **Information Value (IV)** as optimization metrics
- Ensured **monotonicity** (higher FICO = lower default rate)
- Built reusable `FICOBucketer` class with scikit-learn style API

### Key Formulas
$$\text{WoE}_i = \ln\left(\frac{\text{Distribution of Goods}_i}{\text{Distribution of Bads}_i}\right)$$

$$\text{IV} = \sum_i (\text{Dist Goods}_i - \text{Dist Bads}_i) \times \text{WoE}_i$$

### Key Results
| Metric | Value |
|--------|-------|
| Best Strategy | IV-Optimized |
| Information Value | 0.72 (Very Strong) |
| Number of Buckets | 5 |
| Monotonicity | ✅ Perfect |
| IV Improvement | +10% vs naive methods |

### Optimal Bucket Boundaries
| Bucket | FICO Range | Default Rate |
|--------|------------|--------------|
| 1 | 407-552 | 53.7% |
| 2 | 552-612 | 27.5% |
| 3 | 612-673 | 14.1% |
| 4 | 673-719 | 7.8% |
| 5 | 719-851 | 3.1% |

### Solution
📓 [T4_fico_bucketing.ipynb](Solutions/T4_fico_bucketing.ipynb)

---

## 🛠️ Technologies Used

| Category | Tools |
|----------|-------|
| **Language** | Python 3.9+ |
| **Data Analysis** | pandas, numpy |
| **Visualization** | matplotlib, seaborn |
| **Machine Learning** | scikit-learn |
| **Statistics** | scipy |

---

## 📁 Repository Structure

```
QuantResearcherJPMC/
├── README.md
├── Solutions/
│   ├── T1_natural_gas_price_analysis.ipynb
│   ├── T2_storage_contract_pricing.ipynb
│   ├── T3_credit_risk_model.ipynb
│   └── T4_fico_bucketing.ipynb
└── docs/
    └── QuantResearchCertificate.pdf
```

---

## 🏆 Certificate

Successfully completed the JP Morgan Quantitative Research Virtual Experience Program.

📜 [View Certificate](docs/QuantResearchCertificate.pdf)

---

## 🚀 Getting Started

### Prerequisites
```bash
python >= 3.9
pip install pandas numpy matplotlib scikit-learn scipy
```

### Running the Notebooks
```bash
# Clone the repository
git clone https://github.com/shadaabahmed/jpmc-quant-virtual-experience.git
cd jpmc-quant-virtual-experience

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook
```

---

## 📚 Key Learnings

### Quantitative Finance Concepts
- Commodity price modeling with seasonality
- Derivatives contract valuation
- Basel framework for credit risk (PD, LGD, EAD)
- Information Value for credit scoring
- Weight of Evidence encoding

### Technical Skills
- Time series decomposition
- Feature engineering for credit risk
- Model selection and validation
- Production-ready code design

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [JP Morgan Chase & Co.](https://www.jpmorganchase.com/) for the virtual experience program
- [Forage](https://www.theforage.com/) for hosting the program

---

*Completed as part of my quantitative finance learning journey.*
