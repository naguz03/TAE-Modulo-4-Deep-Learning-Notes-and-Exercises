# 4.2 Stochastic Gradient Descent

## Overview

This notebook introduces Stochastic Gradient Descent (SGD) as an extension of Gradient Descent for optimizing machine learning models. Starting from the least-squares loss function, the notebook derives the gradient, verifies it using finite differences, and compares full-batch Gradient Descent with Mini-batch Stochastic Gradient Descent.

The notebook also explores the effect of the learning rate and learning rate scheduling on the convergence of the optimization process.

## Topics Covered

- Sum of Squared Errors (SSE)
- Gradient Computation
- Finite Difference Approximation
- Gradient Descent
- Fixed Learning Rate
- Learning Rate Scheduling
- Mini-batch Stochastic Gradient Descent (SGD)
- Loss Surface Visualization
- Optimization Trajectory

## Requirements

- Python 3
- NumPy
- Matplotlib
- Jupyter Notebook

## Learning Outcomes

After completing this notebook, you will be able to:

- Implement the least-squares loss function.
- Compute and verify analytical gradients.
- Apply Gradient Descent with a fixed learning rate.
- Understand the principles of Mini-batch Stochastic Gradient Descent.
- Analyze the effect of different learning rates on convergence.
- Implement a simple learning rate scheduler.
- Visualize the optimization path on the loss surface.

## Purpose

The purpose of this notebook is to introduce Stochastic Gradient Descent and learning rate scheduling, providing a practical understanding of how mini-batch optimization improves the efficiency of training machine learning models.
