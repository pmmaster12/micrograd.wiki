# Overview

This project is a from-scratch implementation of the core ideas behind automatic differentiation.

It focuses on:

- Computational graphs
- Automatic differentiation
- Backpropagation
- The chain rule
- Gradient calculation

The implementation represents values as nodes in a computational graph. Each node stores its value, tracks how it was computed, and can calculate gradients by propagating them backward through the graph.

The goal is to understand how gradients are computed internally before using high-level deep learning frameworks.