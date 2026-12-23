<div align="center">

# 🛒 Market Basket Analysis with Apriori

**"Customers who bought Onion also bought Eggs." Finding hidden buying patterns with association rule mining.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![mlxtend](https://img.shields.io/badge/mlxtend-Apriori%20%7C%20FP--Growth-2E8B57)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gauribarve3/apriori-market-basket-analysis/blob/main/apriori.ipynb)

</div>

---

## ✨ Highlights

- **Apriori algorithm** to find itemsets that appear together in shopping baskets
- **Association rules** ranked by **support, confidence and lift**
- **Two thresholds compared:** 11 itemsets at support ≥ 0.6 vs many more at support ≥ 0.4
- **Visual rule map:** support vs confidence, coloured by lift
- **FP-Growth** check: a faster algorithm that finds exactly the same itemsets

<p align="center">
  <img src="images/rules_support_confidence_lift.png" width="48%" alt="Rules: support vs confidence vs lift">
  <img src="images/frequent_itemsets.png" width="40%" alt="Frequent itemsets">
</p>

## 🔄 Pipeline

```
Shopping baskets ──► One-hot encoding ──► Apriori (frequent itemsets) ──► Association rules ──► Rank by lift
 (lists of items)    (TransactionEncoder)    (min support)                  (min confidence)
```

## 📈 Results

**Strongest rules at support ≥ 0.6** (rules are filtered by confidence ≥ 0.7):

| If a basket has... | ...it also has | Support | Confidence | Lift |
|---|---|:-:|:-:|:-:|
| Onion | Eggs | 0.6 | **1.00** | **1.25** |
| Onion | Eggs, Kidney Beans | 0.6 | 1.00 | 1.25 |
| Kidney Beans, Onion | Eggs | 0.6 | 1.00 | 1.25 |
| Eggs | Onion | 0.6 | 0.75 | 1.25 |
| Eggs | Kidney Beans | 0.8 | 1.00 | 1.00 |

With a lower threshold (support ≥ 0.4) the top rules reach **lift 2.5**, e.g. *Eggs + Yogurt → Nutmeg*.

> 💡 Kidney Beans is in **every** basket, so any rule ending in Kidney Beans has lift 1.0: it is always true, but it tells you nothing. That is exactly why lift matters.

## 🧠 Key ideas

| Metric | Meaning | Formula |
|---|---|---|
| **Support** | How often the itemset appears | count(A ∪ B) / total baskets |
| **Confidence** | How often the rule is right | support(A ∪ B) / support(A) |
| **Lift** | How much A boosts B | confidence(A → B) / support(B) |

Lift > 1: buying A makes B more likely · Lift = 1: no effect · Lift < 1: less likely.

## 🛠️ Fix made to the original lab

The original version filtered rules with `metric="support"`, which only repeats the itemset step. It now uses **confidence** (the standard choice) and sorts by **lift**.

## 🚀 Run it

```bash
git clone https://github.com/gauribarve3/apriori-market-basket-analysis.git
cd apriori-market-basket-analysis
pip install -r requirements.txt
jupyter notebook apriori.ipynb
```

## 🛠️ Tech stack

`Python` · `mlxtend` (`TransactionEncoder`, `apriori`, `fpgrowth`, `association_rules`) · `pandas` · `Matplotlib`

## 📚 What I learned

- How Apriori prunes the search: if an itemset is rare, every bigger set containing it is rare too
- Reading support, confidence and lift together instead of trusting one number
- Real-world uses: product recommendations, store layout, "frequently bought together"

---

<sub>Part of my Machine Learning lab work.</sub>
