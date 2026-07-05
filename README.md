# 4.4 Adam

## Overview

This notebook introduces Adam (Adaptive Moment Estimation), one of the most widely used optimization algorithms in deep learning. It begins by motivating the need for adaptive optimization, reviews normalized gradients, and then develops the Adam algorithm by combining momentum, adaptive learning rates, and bias correction.

The notebook includes implementations from scratch and visualizations of the optimization process to illustrate how Adam improves convergence compared to standard gradient-based methods.

## Topics Covered

- Gradient Descent
- Normalized Gradients
- Adaptive Learning Rates
- Momentum
- Exponential Moving Averages
- Bias Correction
- Adam Optimizer
- Loss Surface Visualization
- Optimization Trajectory

## Requirements

- Python 3
- NumPy
- Matplotlib
- Jupyter Notebook

## Learning Outcomes

After completing this notebook, you will be able to:

- Understand the motivation for adaptive optimization methods.
- Implement normalized gradient updates.
- Compute exponential moving averages of gradients.
- Apply bias correction for first and second moments.
- Implement the Adam optimization algorithm from scratch.
- Compare Adam with previous optimization methods.

## Purpose

The purpose of this notebook is to introduce Adam as an adaptive optimization algorithm and demonstrate how momentum, adaptive learning rates, and bias correction combine to achieve faster and more stable convergence during neural network training.
