# Artificial Neural Networks (ANN) Basics

**Deep Learning (DL)** is a subfield of machine learning that uses **Artificial Neural Networks (ANN)** to learn representations and patterns directly from data.

## ANN Architecture

```mermaid
flowchart LR
    subgraph Input["Input Layer"]
        I1((x1))
        I2((x2))
        I3((x3))
    end

    subgraph H1["Hidden Layer 1"]
        H11(( ))
        H12(( ))
        H13(( ))
        H14(( ))
    end

    subgraph H2["Hidden Layer 2"]
        H21(( ))
        H22(( ))
        H23(( ))
        H24(( ))
    end

    subgraph Output["Output Layer"]
        O1((y))
    end

    I1 & I2 & I3 --> H11 & H12 & H13 & H14
    H11 & H12 & H13 & H14 --> H21 & H22 & H23 & H24
    H21 & H22 & H23 & H24 --> O1
```

## Neuron Computation

Each neuron computes a **weighted sum of inputs plus bias**:

$$z = \sum_{i=1}^{n} w_i x_i + b$$

Where:
- $x_i$ = input features
- $w_i$ = corresponding weights
- $b$ = bias term

---

## Python Implementation (Single Neuron Forward Pass)

```python
import numpy as np

# Inputs, weights, and bias
x = np.array([1.5, 2.0, -0.5])
w = np.array([0.8, -0.4, 1.2])
b = 0.5

# Weighted sum + bias
z = np.dot(w, x) + b

# Activation functions
relu = max(0.0, z)
sigmoid = 1 / (1 + np.exp(-z))

print(f"z = {z:.3f}, ReLU = {relu:.3f}, Sigmoid = {sigmoid:.3f}")
```
