# UoL-COMP532-Reinforcement-Learning
Implementation and analysis of Multi-Armed Bandit algorithms (Epsilon-Greedy) for COMP532.

# Multi-Armed Bandit Analysis (Epsilon-Greedy)
This repository contains the implementation and experimental evaluation of **Multi-Armed Bandit (MAB)** algorithms, developed for the **COMP532 (Machine Learning)** module at the **University of Liverpool**.

## 📖 Introduction
The Multi-Armed Bandit problem is a classic example of the **exploration-exploitation trade-off** in Reinforcement Learning. This project focuses on the $\epsilon$-greedy algorithm to balance trying new actions versus choosing the best-known action.

## 🛠️ Implementation Details
- **Environment**: A 10-armed Gaussian testbed where each arm's mean reward is sampled from a normal distribution $N(0, 1)$.
- **Agent**: Implements action-value estimation using the sample-average method.
- **Algorithms**: 
  - Greedy ($\epsilon = 0$)
  - $\epsilon$-greedy ($\epsilon = 0.1$)
  - $\epsilon$-greedy ($\epsilon = 0.01$)

## 📊 Performance Metrics
The notebook evaluates the agents based on:
1. **Average Reward**: How the reward increases over 1000 steps.
2. **% Optimal Action**: The frequency with which the agent picks the actual best arm.



## 💻 Requirements
- Python 3.x
- NumPy
- Matplotlib

## 📊 Experimental Results

![Experimental Results](result.png)

The graph above demonstrates the exploration-exploitation trade-off. The agent with $\epsilon=0.1$ (higher exploration) finds the optimal action faster than the greedy agent.

## 📝 Usage
Clone the repo and run the Jupyter Notebook:
```bash
git clone [https://github.com/daren6666/UoL-COMP532-Reinforcement-Learning.git](https://github.com/daren6666/UoL-COMP532-Reinforcement-Learning.git)
cd UoL-COMP532-Reinforcement-Learning
jupyter notebook COMP532_Assignment1.ipynb
