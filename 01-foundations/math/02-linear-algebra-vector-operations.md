# Linear Algebra: Vector Operations

## 1. Vector Addition

Adding two vectors element-wise produces a **3rd new vector**.

Given:

$$x_1 = \begin{bmatrix} 2 \\ 3 \end{bmatrix}, \quad x_2 = \begin{bmatrix} 3 \\ -2 \end{bmatrix}$$

$$x_3 = x_1 + x_2 = \begin{bmatrix} 2 \\ 3 \end{bmatrix} + \begin{bmatrix} 3 \\ -2 \end{bmatrix} = \begin{bmatrix} 2 + 3 \\ 3 - 2 \end{bmatrix} = \begin{bmatrix} 5 \\ 1 \end{bmatrix}$$

![Vector Addition Graph](diagrams/vector-addition-graph.svg)

---

## 2. Vector Subtraction

Subtracting two vectors produces a **new vector**.

> **Note:** The minus sign rotates the subtracted vector ($x_2$) by $180^\circ$ in the exact opposite direction ($-x_2$), and then adds it to $x_1$.

Given:

$$x_1 = \begin{bmatrix} 2 \\ 3 \end{bmatrix}, \quad x_2 = \begin{bmatrix} 3 \\ -2 \end{bmatrix}$$

$$x_3 = x_1 - x_2 = \begin{bmatrix} 2 \\ 3 \end{bmatrix} - \begin{bmatrix} 3 \\ -2 \end{bmatrix} = \begin{bmatrix} 2 - 3 \\ 3 + 2 \end{bmatrix} = \begin{bmatrix} -1 \\ 5 \end{bmatrix}$$

![Vector Subtraction Graph](diagrams/vector-subtraction-graph.svg)

---

## 3. Scalar Multiplication

Multiplying a vector $x$ by a scalar multiplier $c$ either **extends** or **shrinks** the vector, producing a new vector. The **sign** of $c$ controls the resultant vector's direction.

### 4 Possibilities

| Condition | Result |
| :--- | :--- |
| $c$ is $+$, $c \ge 1$ | **Expand** in the **same** direction |
| $c$ is $+$, $0 < c < 1$ | **Shrink** in the **same** direction |
| $c$ is $-$, $\|c\| \ge 1$ | **Expand** in the **opposite** direction |
| $c$ is $-$, $0 < \|c\| < 1$ | **Shrink** in the **opposite** direction |

### Example: $x_0 = (2, 3)$

- $x_1 = 3x_0 = (6, 9)$ *(expand in same direction)*
- $x_2 = 0.5x_0 = (1, 1.5)$ *(shrink in same direction)*
- $x_3 = -0.25x_0 = (-0.5, -0.75)$ *(shrink in opposite direction)*
- $x_4 = -2x_0 = (-4, -6)$ *(expand in opposite direction)*

![Scalar Multiplication Graph](diagrams/vector-scalar-multiplication-graph.svg)

---

## 4. Angle Between 2 Vectors

The angle between two vectors tells us about the **similarity** between them:

- When the angle $\theta$ between $(x_1, x_2)$ is **very small**, they tend to have **high similarity**.
- When the angle $\alpha$ between $(x_1, x_3)$ is **much larger**, they tend to have **very little similarity**—though they are **not dissimilar** unless pointing in the **opposite direction** ($180^\circ$).

*(We will explore this further in the **Cosine Similarity** topic.)*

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
