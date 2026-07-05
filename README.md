# 4.3 Momentum

## Overview

This notebook introduces Momentum as an extension of Stochastic Gradient Descent (SGD) to improve optimization performance. Starting from the least-squares loss function and its gradient, the notebook implements both the classical Momentum algorithm and Nesterov Accelerated Gradient (NAG), illustrating how accumulated gradients accelerate convergence and reduce oscillations during training.

The optimization process is visualized over the loss surface to compare the behavior of different optimization strategies.

## Topics Covered

- Loss Surface Visualization
- Gradient Computation
- Stochastic Gradient Descent (SGD)
- Momentum Optimization
- Nesterov Accelerated Gradient (NAG)
- Optimization Trajectory
- Convergence Analysis

## Requirements

- Python 3
- NumPy
- Matplotlib
- Jupyter Notebook

## Learning Outcomes

After completing this notebook, you will be able to:

- Understand the limitations of standard SGD.
- Implement the Momentum optimization algorithm.
- Implement Nesterov Accelerated Gradient (NAG).
- Compare the optimization trajectories of SGD, Momentum, and Nesterov.
- Analyze how momentum improves convergence and reduces oscillations.

## Purpose

The purpose of this notebook is to introduce momentum-based optimization methods and demonstrate how accumulated gradient information leads to faster and more stable convergence than standard Stochastic Gradient Descent.
