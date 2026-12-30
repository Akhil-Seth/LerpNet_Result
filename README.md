# LerpNet

**A lightweight framework for training, exporting, and deploying small neural networks on microcontrollers and resource-constrained edge devices.**

LerpNet is a research prototype for small feed-forward neural networks, with a focus on regression tasks and simple local inference on embedded hardware such as the ESP32. It trains a compact MLP, exports the learned architecture and parameters to a portable JSON representation, and reconstructs the network with a lightweight C++ inference implementation.

> **Status:** Research prototype / early-stage framework. The current implementation is intended for small regression networks and demonstration purposes.

---

## Overview

Deploying neural networks on microcontrollers usually requires a training framework, a conversion step, quantization, and a runtime library. LerpNet explores a simpler workflow for small regression models:

1. Train a compact MLP in Python.
2. Export the architecture, weights, and biases.
3. Transfer the exported model to an ESP32.
4. Reconstruct and run the network locally using a lightweight C++ implementation.

LerpNet is evaluated on:

- A **sine-wave regression dataset** to test nonlinear periodic mapping.
- An **India AQI dataset** to test a practical air-quality regression task.

The framework is compared with Linear Regression, Random Forest, KNN, SVR, XGBoost, and TensorFlow Lite under comparable experimental conditions.

---

## Why LerpNet?

- **No general-purpose ML runtime required on the device.**
- **Portable JSON model representation.**
- **Direct local inference on ESP32.**
- **Offline operation without cloud dependence.**
- **Simple deployment path for small regression networks.**
- **Lightweight C++ inference implementation.**

LerpNet is not intended to replace full TinyML runtimes for complex models such as LSTMs, GRUs, TCNs, or autoencoders. It targets small feed-forward regression networks where deployment simplicity matters.

---

