# 🚦 Traffic Signal Control using Reinforcement Learning

## 📌 Project Overview

This project implements a Reinforcement Learning (RL) approach to optimize traffic signal control at a simple intersection.
Instead of using fixed timers, an intelligent agent learns to dynamically switch traffic lights based on real-time traffic conditions to minimize congestion and waiting time.

---

## 🎯 Objectives

* Model a traffic intersection as an RL environment
* Implement and compare:

  * Q-Learning
  * SARSA
* Analyze performance using multiple evaluation metrics
* Visualize agent behavior and learning process

---

## 🧠 Environment Design

### 🔹 State

The state is represented as:
(N, S, E, W)

Where:

* N = number of cars in North lane
* S = number of cars in South lane
* E = number of cars in East lane
* W = number of cars in West lane

---

### 🔹 Actions

* 0 → North-South Green
* 1 → East-West Green

---

### 🔹 Reward Function

reward = - (total number of cars in all directions)

This encourages the agent to reduce congestion.

---

### 🔹 Environment Properties

* Stochastic environment (random car arrivals)
* Finite but large state space
* Realistic traffic simulation using probabilistic arrivals

---

## 🤖 Algorithms Implemented

### 1. Q-Learning

* Off-policy algorithm
* Learns optimal policy using max future reward

### 2. SARSA

* On-policy algorithm
* Learns safer and more stable policies

---

## ⚙️ Hyperparameters

* Learning rate (α): 0.1
* Discount factor (γ): 0.95
* Exploration rate (ε): starts at 1.0 with decay
* Episodes: 2000
* Max steps per episode: 200

---

## 📊 Results & Visualizations

### 📈 Learning Curves

* Raw reward per episode
* Smoothed curve using moving average

---

### 🔥 Q vs SARSA Comparison

* Performance comparison after smoothing
* Shows differences in convergence and stability

---

### 🌡️ Q-Value Heatmap

* Visualizes state-value distribution
* Separate heatmaps for each action

---

### 🧭 Policy Visualization

* Shows the agent’s decision (NS vs EW) for each state
* Demonstrates learned traffic control strategy

---

### 📉 Stability Plot

* Mean reward across multiple runs
* Variance (± standard deviation) to evaluate consistency

---

## 🧪 Experimentation & Refinement

Several experiments were conducted to improve performance:

* Adjusting epsilon decay
* Tuning learning rate and discount factor
* Observing impact on convergence and stability

---

## 📌 Key Insights

* Q-Learning achieves higher rewards but may be less stable
* SARSA provides more consistent and safer behavior
* The agent successfully learns to prioritize the busiest direction

---

## 🛠️ Technologies Used

* Python
* NumPy
* Matplotlib

---

## 🚀 How to Run

1. Install dependencies:

```bash
pip install numpy matplotlib
```

2. Run the project:

```bash
python main.py
```

3. View generated plots for analysis

---

## 👥 Team Contributions

Each team member was responsible for a key component of the project:

| Member   | Role                           |
| -------- | ------------------------------ |
| Eslam Wael  | Environment & Problem Analysis |
| Raneem Mohsen  | Q-Learning Implementation      |
| Shrouk Yasser  | SARSA & Controlled Comparison  |
| Mariam Salem  | Visualization & Diagnostics    |
| Shahd Ahmed  | Experimentation & Refinement   |

---

## 📚 Conclusion

This project demonstrates how Reinforcement Learning can be applied to real-world problems like traffic control.
The results highlight the trade-offs between different RL algorithms and the importance of proper evaluation and visualization.

---

## ⭐ Future Work

* Multi-intersection traffic control
* Deep Reinforcement Learning (DQN)
* Real-world traffic data integration

---

## 📎 License

This project is for educational purposes.
