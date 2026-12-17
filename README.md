
# Deep Q-Network (DQN) for CartPole-v1

## Overview

This project implements a Deep Q-Network (DQN) from scratch using PyTorch to solve the CartPole-v1 environment.

The agent learns to balance a pole on a moving cart by interacting with the environment and maximizing its expected cumulative reward.

## Key Features

- Deep Q-Learning implemented from scratch
- Experience Replay Buffer
- Epsilon-Greedy exploration strategy
- Online and Target Networks
- Bellman Target estimation
- Huber Loss (Smooth L1 Loss)
- Adam optimizer
- Gradient clipping
- Independent policy evaluation
- Training performance visualization

## Neural Network Architecture

Input (4) → Hidden Layer (128, ReLU) → Output (2)

The network receives four state variables and predicts Q-values for two possible actions: left and right.

## Hyperparameters

| Parameter | Value |
|---|---:|
| Learning Rate | 0.001 |
| Discount Factor (γ) | 0.99 |
| Batch Size | 64 |
| Replay Buffer Capacity | 50,000 |
| Initial Epsilon | 1.0 |
| Minimum Epsilon | 0.01 |
| Epsilon Decay | 0.995 |
| Target Network Update | 500 Steps |
| Maximum Training Episodes | 1,000 |
| Random Seed | 543 |

## Experimental Results

Results from a recorded training run:

| Metric | Value |
|---|---:|
| Episodes to Reach Solved Threshold | 787 |
| Final Moving Average Reward | 477.34 |
| Evaluation Episodes | 20 |
| Mean Evaluation Reward | 500 |
| Evaluation Standard Deviation | 0 |
| Evaluation Success Rate | 100% |

These results represent the recorded experimental run and may vary across different environments and random seeds.

## Visualization

The project generates five plots:

- Episode Reward and Moving Average
- Training Loss
- Epsilon Decay
- Episode Length
- Evaluation Results

## Installation

```bash
pip install "gymnasium[classic-control]" torch numpy matplotlib
```

## Usage

Run the Python script:

```bash
python dqn_cartpole.py
```

Alternatively, open the notebook in Jupyter and run all cells.

## Technologies

- Python
- PyTorch
- Gymnasium
- NumPy
- Matplotlib

## Project Context

Developed as an academic project for a Reinforcement Learning course.
