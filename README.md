# Cryptocurrency Scams Analysis Dashboard

> Comprehensive Analysis of Scam vs Legit Transactions

[![Dataset](https://img.shields.io/badge/Dataset-Mendeley-blue)](https://data.mendeley.com/datasets/ffd5crf8mx/1)
[![Transactions](https://img.shields.io/badge/Transactions-1,245-green)]()

## 📊 Overview

This project presents a comprehensive analysis of cryptocurrency transactions to identify patterns distinguishing scam transactions from legitimate ones. The dashboard provides detailed insights into transaction characteristics, feature distributions, and actionable recommendations for fraud detection systems.

### Key Highlights

- **Balanced Dataset**: Near-perfect class balance (49.96% scam vs 50.04% legitimate)
- **Robust Analysis**: Multi-dimensional feature analysis across 9 transaction attributes
- **Actionable Insights**: Clear recommendations for implementing fraud detection models
- **Transparent Reporting**: Complete statistical breakdown for reproducibility

## 📈 Executive Summary

This dashboard analyzes **1,245 cryptocurrency transactions**, comprising **622 scam transactions (49.96%)** and **623 legitimate transactions (50.04%)**. The dataset demonstrates near-perfect balance, enabling robust comparative analysis. 

Overall transaction metrics reveal:
- Average transaction value: **490.04** (median: 489.67)
- Average fees: **0.02508**
- Average wallet age: **186.9 days**
- Average wallet balance: **4,902.85**

Notably, the Action field matches the Is_Scam label with **100% consistency**, suggesting ground-truth alignment. Feature-level analysis reveals modest mean differences between scam and legitimate transactions, with weak linear correlations across all features. This indicates that effective scam detection requires sophisticated multi-feature pattern recognition rather than simple threshold-based approaches.

## 🎯 Key Statistics

| Metric | Value |
|--------|-------|
| **Total Transactions** | 1,245 |
| **Scam Transactions** | 622 (49.96%) |
| **Legit Transactions** | 623 (50.04%) |
| **Avg Transaction Value** | 490.04 |
| **Median Transaction Value** | 489.67 |
| **Avg Fees** | 0.02508 |
| **Avg Wallet Age (days)** | 186.9 |
| **Avg Wallet Balance** | 4,902.85 |
| **Action–Label Match** | 100% |
| **Reward +1 Rate** | 49.88% |
| **Reward -1 Rate** | 50.12% |

## 📋 Dataset Description

### Data Source

**Mendeley Data Repository**
- **Link**: [Cryptocurrency Scams Dataset](https://data.mendeley.com/datasets/ffd5crf8mx/1)
- **Dataset**: Cryptocurrency_Scam_Dataset_for_DQN_Models.csv

### Features

The dataset contains the following features:

1. **Transaction_Value** - Value of the cryptocurrency transaction
2. **Transaction_Fees** - Fees associated with the transaction
3. **Number_of_Inputs** - Number of input addresses in the transaction
4. **Number_of_Outputs** - Number of output addresses in the transaction
5. **Gas_Price** - Gas price for the transaction
6. **Wallet_Age_Days** - Age of the wallet in days
7. **Wallet_Balance** - Current balance in the wallet
8. **Transaction_Velocity** - Velocity of transaction activity
9. **Exchange_Rate** - Exchange rate at the time of transaction
10. **Is_Scam** - Binary label (0 = Legit, 1 = Scam)
11. **Action** - Action taken (matches Is_Scam label)
12. **Reward** - Reward signal (+1 or -1)
13. **Predicted_Action** - Model prediction (if applicable)

### Reference Ranges

| Feature | Min | Median | Max |
|---------|-----|--------|-----|
| Transaction Value | 0.24 | 489.67 | 999.57 |
| Transaction Fees | 0.001007 | 0.025286 | 0.049928 |
| Number of Inputs | 1 | 5 | 9 |
| Number of Outputs | 1 | 5 | 9 |
| Gas Price | 1.13 | 251.24 | 498.71 |
| Wallet Age Days | 0 | 190 | 365 |
| Wallet Balance | 0.15 | 4,808.59 | 9,993.00 |
| Transaction Velocity | 0.02 | 4.92 | 9.99 |
| Exchange Rate | 1,020.38 | 30,821.74 | 59,998.98 |

## 📊 Comparative Analysis: Scam vs Legit

| Metric | Legit (Is_Scam=0) | Scam (Is_Scam=1) | Delta (Scam − Legit) |
|--------|-------------------|------------------|---------------------|
| **Count** | 623 | 622 | -1 |
| **Avg Transaction Value** | 493.04 | 487.04 | -6.00 |
| **Avg Fees** | 0.02542 | 0.02474 | -0.00067 |
| **Avg Inputs** | 4.86 | 5.01 | +0.16 |
| **Avg Outputs** | 4.72 | 5.03 | +0.31 |
| **Avg Gas Price** | 250.59 | 251.19 | +0.60 |
| **Avg Wallet Age (days)** | 185.2 | 188.5 | +3.27 |
| **Avg Wallet Balance** | 4,855.28 | 4,950.50 | +95.22 |
| **Avg Velocity** | 4.86 | 5.00 | +0.13 |
| **Avg Exchange Rate** | 30,446.00 | 30,194.55 | -251.45 |

### Key Observations

- **Minimal Mean Differences**: The differences between scam and legitimate transactions are modest across most features, making single-feature detection challenging
- **Weak Linear Correlations**: Single features show weak linear correlation with the scam label, necessitating multi-feature modeling approaches
- **100% Action-Label Consistency**: The Action field perfectly matches the Is_Scam label, indicating high data quality

## 💡 Key Insights

1. **Balanced Dataset**: Scam rate is approximately 50% (49.96%), indicating a balanced dataset ideal for machine learning model training

2. **Feature Characteristics**: Mean differences between scam and legitimate transactions are modest across most features, suggesting:
   - Simple threshold-based detection is insufficient
   - Complex pattern recognition is required
   - Multi-feature models are essential

3. **Correlation Analysis**: Linear correlations are weak; multi-feature modeling is required for accurate detection

4. **Data Quality**: Action matches label at 100%, suggesting Action is aligned with ground truth rather than a prediction

5. **Reward Distribution**: Reward is nearly evenly distributed and not strongly class-dependent

## 🎯 Recommendations

### For Model Development

1. **Use Multi-Feature Models**: Implement sophisticated machine learning approaches such as:
   - Gradient Boosting (XGBoost, LightGBM, CatBoost)
   - Random Forest
   - Deep Learning (Neural Networks)
   - Ensemble methods

2. **Rigorous Validation**: 
   - Use cross-validation techniques
   - Maintain class balance in train/test splits
   - Monitor precision/recall metrics
   - Calibrate decision thresholds for operational needs

### For Real-World Implementation

1. **Feature Engineering**: Add behavioral and temporal features:
   - Bursty activity patterns
   - Counterparty network analysis
   - Transaction clustering
   - Time-series features

2. **Continuous Monitoring**: 
   - Implement real-time monitoring systems
   - Set up alerts for suspicious patterns
   - Regular model retraining with new data

3. **Data Quality Assurance**: 
   - Treat "Action=Label" consistency as a data quality signal
   - Verify labeling pipeline before training
   - Implement data validation checks

## 📁 Project Structure

```
.
├── README.md
├── Cryptocurrency_Scam_Dataset_for_DQN_Models (1).csv
└── Crypto Scam Analysis Dashboard.pdf
```


## Author

**Sheeza Nazeer**

##  Acknowledgments

- **Data Source**: [Mendeley Data - Cryptocurrency Scams Dataset](https://data.mendeley.com/datasets/ffd5crf8mx/1)
- Special thanks to the research community for making datasets publicly available

## 📚 References

- Dataset: [Cryptocurrency Scam Dataset for DQN Models](https://data.mendeley.com/datasets/ffd5crf8mx/1)
- Mendeley Data Repository

---

 If you found this project helpful, please consider giving it a star on GitHub!

**Created by: Sheeza Nazeer | Dashboard for transparent reporting & risk insights**

