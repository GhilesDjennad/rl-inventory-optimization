# RL Inventory Optimization

This project addresses an inventory planning problem with **Reinforcement Learning (Q-learning)**.
The goal is to learn a purchasing policy for a store that minimises the **total yearly cost** (ordering, storage and shortages) over a 12-month horizon with random demand.

The learned policy is then compared with the **exact optimal policy**, computed by dynamic programming: its expected yearly cost is **within 1.5% of the optimum**.

---

## Problem Description

A store manager must plan product orders for the next 12 months.
At the beginning of each month, the agent observes the inventory and decides how many lots to buy. Demand is then drawn at random.

| Lot | Size | Cost |
|-----|------|------|
| Lot 1 | 10 units | 50 |
| Lot 2 | 50 units | 200 |
| Lot 3 | 100 units | 300 |

- **Storage cost:** 2 per unit left in stock at the end of the month
- **Maximum stock:** 200 units
- **Demand:** normal distribution, standard deviation 5, with a different mean each month (45, 50, 80, 100, **200**, 80, 30, 30, 50, 80, 100, 60)
- **Shortage penalty:** 1,000 per unit of unmet demand (modelling choice, see below)

---

## Environment Model

The problem is modelled as a finite-horizon **Markov Decision Process (MDP)**.

| Component | Description |
|-----------|-------------|
| **State** | `(month, stock)`: current month and current inventory level |
| **Action** | Combination of lots to buy, as long as the stock stays at most 200 units |
| **Reward** | Negative of the monthly cost (ordering + storage + shortage penalty) |
| **Transition** | Stock after ordering, minus the random demand |
| **Horizon** | 12 months, no discount (the objective is the total cost of the year) |

### Removing dominated actions

The 72 combinations of lots only give 21 different quantities (0 to 200 units, in steps of 10).
For each quantity, only the cheapest combination is kept: for example, `(0, 0, 1)` buys 100 units for 300, while `(5, 1, 0)` buys the same 100 units for 450.

### A structural difficulty in month 5

The month 5 demand has a mean of 200, equal to the maximum stock.
It exceeds 200 in about **46%** of the years, and 10-unit lots often prevent reaching exactly 200 units.
Some shortages are therefore unavoidable: even the optimal policy has a shortage in month 5 in about **75%** of the years.
The environment satisfies as much demand as possible and applies the shortage penalty to the rest.

---

## Reinforcement Learning Approach

The agent uses **tabular Q-learning** with an ε-greedy strategy, over **200,000 simulated years**.

| Choice | Value | Reason |
|--------|-------|--------|
| Discount factor | `gamma = 1` | The objective is the total cost of the year, every month counts the same |
| Learning rate | `max(0.01, 1 / n^0.7)`, with `n` the number of updates of the (state, action) pair | Demand is random: a decreasing rate averages out the noise of each update |
| Exploration | ε from 1 to 0.01, decay 0.99995 per episode | The agent keeps exploring during the first 92,000 episodes |
| Update target | Best value among the actions already tried in the next state | An untried action has no estimate yet: counting it as 0 would mean that the rest of the year costs nothing |

When the agent reaches a state it has never visited, it uses a simple **fallback policy**: buy the cheapest quantity that covers the average demand of the month.

---

## Verification Against the Optimal Policy

Q-learning is model-free: the agent only learns from simulated years.
But the demand distribution is known here, so the optimal policy can be computed exactly by **backward induction** (dynamic programming), from month 12 back to month 1.
The same method also computes the **exact** expected yearly cost of any policy, without simulation noise.

| Policy | Expected yearly cost | Gap to the optimum |
|--------|---------------------:|-------------------:|
| Optimal policy (dynamic programming) | 8,894 | – |
| **Learned policy (Q-learning)** | **9,028** | **+1.5%** |
| Fallback policy alone | 14,473 | +62.7% |

About 1,991 of each yearly cost is the month 5 penalty that no policy can avoid.

---

## Results

- The learned policy is within **1.5%** of the optimal expected yearly cost.
- Over 10,000 simulated years, its average yearly cost is about 9,100, and shortages happen almost only in month 5, in about 76% of the years, as with the optimal policy.
- The training curve (in the notebook) shows the exploration phase, then a stable level once ε reaches its minimum.

---

## How to Run

```bash
git clone https://github.com/GhilesDjennad/rl-inventory-optimization.git
cd rl-inventory-optimization
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebook/inventory_rl.ipynb
```

Run all the cells in order. Training takes about one minute.

---

## Project Structure

```text
rl-inventory-optimization/
├── notebook/
│   └── inventory_rl.ipynb    problem, environment, Q-learning, evaluation and benchmark
├── requirements.txt
└── README.md
```

---

## Limitations

- Tabular Q-learning needs many simulated years: about 2,400 states and up to 21 actions per state require 200,000 episodes. A larger problem would need function approximation instead of a table.
- The shortage penalty (1,000 per unit) is a modelling choice: a different value would give a different policy.
- The dynamic programming benchmark is only possible because the demand distribution is known exactly. Q-learning does not need it, which is what makes it useful when the model is unknown.

---

## Technologies Used

- Python
- NumPy
- Matplotlib
- Jupyter
- Reinforcement Learning (Q-learning)
- Dynamic programming

---

## Author

**Ghiles Djennad**
