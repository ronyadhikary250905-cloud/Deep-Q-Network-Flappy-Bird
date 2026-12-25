# 🐦 Deep Q-Network (DQN) – Flappy Bird

An implementation of **Deep Q-Network (DQN)** using Python, PyTorch, and Gymnasium to train an AI agent to play Flappy Bird through reinforcement learning.

This project explores how an agent learns to make decisions through trial and error, using rewards, penalties, and past experiences to improve its gameplay over time.

## 🚀 Project Overview

The goal of this project is to train an AI agent to play Flappy Bird by learning an optimal action-selection strategy.

The agent observes the game environment, selects actions (flap or do nothing), receives rewards or penalties, and gradually improves its performance through experience.

The implementation uses Deep Q-Learning with a neural network to estimate Q-values for possible actions.

## 🧠 Reinforcement Learning Concepts

The project covers the following concepts:

- **Deep Q-Network (DQN):** Uses a neural network to approximate the Q-value function.
- **Experience Replay:** Stores previous experiences in a replay memory and samples random mini-batches for training.
- **Target Network:** Uses a separate network to calculate target Q-values and improve training stability.
- **Epsilon-Greedy Strategy:** Balances exploration and exploitation during training.
- **Bellman Equation:** Updates Q-value estimates using rewards and future discounted rewards.
- **Policy Network:** Predicts Q-values and selects actions.
- **Network Synchronization:** Periodically updates the target network using the policy network's weights.

## ⚙️ How It Works

The DQN agent follows an iterative learning process:

1. Observes the current state of the Flappy Bird environment.
2. Selects an action using the epsilon-greedy strategy.
3. Performs the action in the environment.
4. Receives a reward and observes the next state.
5. Stores the experience in replay memory.
6. Samples a random mini-batch of experiences.
7. Calculates target Q-values using the target network.
8. Updates the policy network by minimizing the loss.
9. Synchronizes the target network periodically.

This process continues across multiple episodes until the agent improves its gameplay.

## 🛠️ Technologies Used

- **Python** – Core programming language
- **PyTorch** – Neural network implementation and optimization
- **Gymnasium** – Reinforcement learning environment
- **Flappy Bird Gymnasium** – Flappy Bird simulation environment
- **Pygame** – Game rendering and keyboard interaction
- **NumPy** – Numerical operations
- **PyYAML** – Hyperparameter configuration

## 📂 Project Structure

```text
DQN/
│
├── runs/
│   ├── parameters.log
│   └── parameters.pt
│
├── dqn.py
├── experience_replay.py
├── agent.py
├── parameters.yaml
├── manual_control.py
├── requirements.txt
├── .gitignore
└── README.md
```

*Note: The project structure may vary depending on your local implementation. The `runs/` directory contains generated training logs and model checkpoints.*

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/ronyadhikary250905-cloud/Deep-Q-Network-Flappy-Bird.git
```

### 2. Navigate to the project directory

```bash
cd Deep-Q-Network-Flappy-Bird
```

### 3. Create a virtual environment (Optional)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

## 🎮 Running the Project

### Manual Gameplay

Run the manual control script to play Flappy Bird using your keyboard:

```bash
python manual_control.py
```

Press **SPACE** to make the bird flap.

### Training the DQN Agent

Start training by running:

```bash
python agent.py parameters --train
```

Replace `parameters` with the hyperparameter configuration name defined in `parameters.yaml`.

### Testing the Trained Agent

After training, run:

```bash
python agent.py parameters
```

The trained agent will play Flappy Bird using the saved model.

## 📊 Hyperparameter Configuration

The training configuration is managed through `parameters.yaml`.

Some important hyperparameters include:

| Hyperparameter | Description |
|---|---|
| Alpha (Learning Rate) | Controls the speed of network learning |
| Gamma (Discount Factor) | Determines the importance of future rewards |
| Epsilon Initial | Initial exploration probability |
| Epsilon Minimum | Minimum exploration probability |
| Epsilon Decay | Controls the reduction of exploration |
| Replay Memory Size | Maximum number of stored experiences |
| Mini-Batch Size | Number of experiences sampled for training |
| Network Sync Rate | Frequency of target network synchronization |
| Reward Threshold | Episode reward limit |

## 🎯 Learning Objectives

Through this project, I explored:

- Implementing Deep Q-Learning from scratch using PyTorch.
- Understanding how neural networks approximate Q-values.
- Applying experience replay and target networks.
- Implementing exploration vs. exploitation strategies.
- Training an AI agent in a custom Gymnasium environment.
- Understanding how reinforcement learning agents improve through interaction with an environment.

## 🔮 Future Improvements

- Experiment with different DQN hyperparameters.
- Compare DQN with Double DQN and other reinforcement learning algorithms.
- Improve training stability and convergence.
- Visualize episode rewards and training performance.
- Experiment with different neural network architectures.

## 👨‍💻 Author

**Rony Adhikary**

Undergraduate Computer Science Student | Brainware University

- GitHub: [@ronyadhikary250905-cloud](https://github.com/ronyadhikary250905-cloud)
- LinkedIn: [Rony Adhikary](https://linkedin.com/in/rony-adhikary-872598432)

---

⭐ If you find this project interesting, consider giving it a star!
