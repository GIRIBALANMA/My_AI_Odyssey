# Linear Algebra: Vector Operations

## 1. Vector Addition

Adding two vectors element-wise produces a **3rd new vector**.

Given `x₁ = (2, 3)` and `x₂ = (3, -2)`:

![Vector Addition Matrix](diagrams/vector-addition-matrix.svg)

![Vector Addition Graph](diagrams/vector-addition-graph.svg)

---

## 2. Vector Subtraction

Subtracting two vectors produces a **new vector**.

> **Note:** The minus sign rotates the subtracted vector ($x_2$) by $180^\circ$ in the exact opposite direction ($-x_2$), and then adds it to $x_1$.

Given `x₁ = (2, 3)` and `x₂ = (3, -2)`:

![Vector Subtraction Matrix](diagrams/vector-subtraction-matrix.svg)

![Vector Subtraction Graph](diagrams/vector-subtraction-graph.svg)

---

## 3. Scalar Multiplication

Multiplying a vector $x$ by a scalar multiplier $c$ either **extends** or **shrinks** the vector, producing a new vector. The **sign** of $c$ controls the resultant vector's direction.

### 4 Possibilities

| Condition                             | Result                                   |
| :------------------------------------ | :--------------------------------------- |
| $c$ is $+$, $c \ge 1$                 | **Expand** in the **same** direction     |
| $c$ is $+$, $0 < c < 1$               | **Shrink** in the **same** direction     |
| $c$ is $-$, $\lvert c \rvert \ge 1$   | **Expand** in the **opposite** direction |
| $c$ is $-$, $0 < \lvert c \rvert < 1$ | **Shrink** in the **opposite** direction |

### Example: $x_0 = (2, 3)$

- $x_1 = 3x_0 = (6, 9)$ _(expand in same direction)_
- $x_2 = 0.5x_0 = (1, 1.5)$ _(shrink in same direction)_
- $x_3 = -0.25x_0 = (-0.5, -0.75)$ _(shrink in opposite direction)_
- $x_4 = -2x_0 = (-4, -6)$ _(expand in opposite direction)_

![Scalar Multiplication Graph](diagrams/vector-scalar-multiplication-graph.svg)

---

## 4. Angle Between 2 Vectors

The angle between two vectors tells us about the **similarity** between them:

- When the angle $\theta$ between $(x_1, x_2)$ is **very small**, they tend to have **high similarity**.
- When the angle $\alpha$ between $(x_1, x_3)$ is **much larger**, they tend to have **very little similarity**—though they are **not dissimilar** unless pointing in the **opposite direction** ($180^\circ$).

_(We will explore this further in the **Cosine Similarity** topic.)_

![Angle Between Vectors Graph](diagrams/vector-angle-graph.svg)

---

## Python (NumPy) Quick Reference

```python
import numpy as np

x1 = np.array([2, 3])
x2 = np.array([3, -2])

add_result = x1 + x2  # array([5, 1])
sub_result = x1 - x2  # array([-1, 5])

# Scalar multiplication
x0 = np.array([2, 3])
scaled = 3 * x0       # array([6, 9])
shrunk = -0.25 * x0   # array([-0.5, -0.75])
```
