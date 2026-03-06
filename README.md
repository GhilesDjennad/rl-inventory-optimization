# RL Inventory Optimization

This project addresses an inventory planning problem using **Reinforcement Learning (Q-learning)**.  
The objective is to determine an optimal purchasing policy for a store in order to minimize the **total operational cost** (ordering, storage, and shortages) over a 12-month horizon with stochastic demand.

---

## Problem Description

A store manager must plan product orders for the next 12 months.

At the beginning of each month, the agent observes the **current state of the inventory system** and decides how many units to purchase. The demand is stochastic, meaning it varies randomly from one simulation to another.

Costs arise from three main sources:

- **Ordering cost** – cost associated with purchasing product lots
- **Holding cost** – cost of storing unsold inventory
- **Shortage cost** – penalty applied when demand cannot be fully satisfied

The goal is to learn a policy that **minimizes the total yearly cost**.

---

## Environment Model

The problem is modeled as a **Markov Decision Process (MDP)**.

| Component | Description |
|----------|-------------|
| **State** | `(month, stock)` – current month and current inventory level |
| **Action** | Number of lots purchased (10, 50, or 100 units) |
| **Reward** | Negative of the total monthly cost |
| **Transition** | Inventory updated after ordering and demand realization |
| **Algorithm** | Q-learning with ε-greedy exploration |

The environment simulates demand, updates the inventory level, and computes the resulting cost.

---

## Reinforcement Learning Approach

The agent learns an optimal policy using **Q-learning**, a model-free reinforcement learning algorithm.

During training:

1. The agent observes the current state `(month, stock)`
2. It selects an action using an **ε-greedy strategy**
3. The environment generates the demand
4. Costs are computed
5. The **Q-table is updated** using the Bellman equation

Over thousands of simulated episodes (years), the agent gradually improves its ordering strategy.

---

## Training Curve

The training curve shows how the **total yearly cost evolves during training**.

- The **raw episode cost** is initially very volatile due to exploration.
- The **moving average** steadily decreases as the agent learns better policies.
- After several thousand episodes, the curve stabilizes, indicating **policy convergence**.

This behaviour clearly illustrates the three main phases of reinforcement learning:

**Exploration → Learning → Convergence**

---

## Results

After training, the learned policy significantly reduces the average yearly cost compared to early training episodes.

The evaluation shows that the agent is able to:

- balance ordering and storage costs
- anticipate high-demand periods
- reduce the frequency and impact of shortages

Despite structural constraints in the problem (limited stock capacity and stochastic demand), the reinforcement learning agent successfully learns an efficient inventory management strategy.

---

## Technologies Used

- Python
- NumPy
- Matplotlib
- Reinforcement Learning (Q-learning)

---

## Author

**Ghiles DJENNAD**