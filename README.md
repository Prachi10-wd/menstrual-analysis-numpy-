# 🩸 Menstrual Cycle Data Analysis with NumPy

A numerical analysis project that examines one individual's daily health metrics across a 14-day menstrual cycle using core NumPy operations — no visualization libraries, just structured arrays and mathematical reasoning.

---

## 📋 Dataset Overview

The dataset is a **2D NumPy array of shape (14, 6)** — 14 rows (one per day) and 6 columns (one per feature).

| Column Index | Feature | Scale |
|---|---|---|
| 0 | Day of Cycle | 1 – 14 |
| 1 | Energy Level | 1 – 10 |
| 2 | Mood Score | 1 – 5 |
| 3 | Sleep Hours | Continuous |
| 4 | Craving Level | 1 – 10 |
| 5 | Productivity | 1 – 10 |

```python
data = np.array([
    [1,  3,   1.5, 8.5, 7, 4],
    [2,  4,   2.0, 8.0, 6, 5],
    ...
    [14, 8.5, 4.5, 6.5, 2, 8]
])
```

---

## 🔬 Cycle Phases (Row Slicing)

The 14 days are divided into three scientifically-grounded phases using array slicing:

| Phase | Days | Row Slice |
|---|---|---|
| Menstrual | Day 1 – 4 | `data[0:4, :]` |
| Follicular | Day 5 – 10 | `data[4:10, :]` |
| Ovulation | Day 11 – 14 | `data[10:14, :]` |

---

## ❓ Questions Explored

### 1. On which days does the individual have low energy?
A boolean mask is applied to the energy column to flag days where energy falls below 5.

---

### 2. Is productivity lower during the menstrual phase?
Mean productivity is computed separately for the menstrual phase and the remaining days, then compared.

---

### 3. Does more sleep improve energy levels?
A loop counts co-occurring patterns: days with sleep > 6 hours *and* energy > 5, versus days where both are low. The majority pattern answers the question.

---

### 4. When is mood most unstable?
Days where the mood score drops below 3.0 are printed as the instability window.

---

### 5. On which day is the individual happiest?
This is the most involved analysis. Energy, mood, and productivity are each **z-score normalized** (standardized), then averaged into a composite happiness score. The day with the highest score is identified using `np.argmax`.

Z-score normalization is used here (instead of min-max) so that each feature contributes equally regardless of its original scale — mood scored 1–5 gets the same weight as productivity scored 1–10.

---

## 🧰 NumPy Concepts Used

| Concept | Where Applied |
|---|---|
| 2D array creation | Dataset as `np.array` of shape `(14, 6)` |
| `.shape` / `.ndim` | Inspecting array structure |
| Row & column slicing | Isolating cycle phases and individual features |
| Boolean masking | Flagging low-energy days |
| `np.mean()` | Average productivity and phase comparison |
| `np.std()` | Standard deviation for normalization |
| `np.max()` / `np.argmax()` | Finding best happiness score and its day index |
| Z-score normalization | Making multi-scale features comparable |
| `zip()` with arrays | Iterating parallel columns together |

---

## 💡 Observations from the Data

- Energy and mood are at their **lowest during days 1–4** (menstrual phase) and rise steadily through the follicular and ovulation phases.
- **Productivity follows the same upward trend** — confirming the question about period-day productivity.
- **Sleep is highest in the early days** (8–9 hours) and decreases as the cycle progresses, while energy does the opposite — providing an interesting pattern worth examining further.
- The **happiest day** lands toward the end of the dataset (days 12–13), when energy, mood, and productivity all peak simultaneously.

---

## ⚙️ Requirements

```
Python 3.8+
NumPy
```

```bash
pip install numpy
```

---

## 🗂 Project Structure

```
menstrual-data-numpy/
│
├── analysis.py       # Full analysis script
└── README.md
```

---

## 🚀 What's Next

This project was built as a deliberate foundation before moving to **Pandas**. The same dataset and questions will be revisited using DataFrames — adding column labels, handling data more expressively, and exploring groupby operations by cycle phase.

> *Building depth first. Scaling next.*
