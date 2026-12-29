# Linear Algebra: Vector Operations

## 1. Vector Addition

Adding two vectors element-wise produces a **3rd new vector**.

Given `x₁ = (2, 3)` and `x₂ = (3, -2)`:

![Vector Addition Matrix](diagrams/vector-addition-matrix.svg)

![Vector Addition Graph](diagrams/vector-addition-graph.svg)

### Python: Adding Two Vectors

```python
import numpy as np

x1 = np.array([2, 3])
x2 = np.array([3, -2])
print("x1 + x2 =", x1 + x2)  # [5 1]
```

---

## 2. Vector Subtraction

Subtracting two vectors produces a **new vector**.

> **Note:** The minus sign rotates the subtracted vector ($x_2$) by $180^\circ$ in the exact opposite direction ($-x_2$), and then adds it to $x_1$.

Given `x₁ = (2, 3)` and `x₂ = (3, -2)`:

![Vector Subtraction Matrix](diagrams/vector-subtraction-matrix.svg)

![Vector Subtraction Graph](diagrams/vector-subtraction-graph.svg)

### Python: Subtracting Two Vectors

```python
import numpy as np

x1 = np.array([2, 3])
x2 = np.array([3, -2])
print("x1 - x2 =", x1 - x2)  # [-1  5]
```

---

## 3. Scalar Multiplication

Multiplying a vector $x$ by a scalar multiplier $c$ either **extends** or **shrinks** the vector, producing a new vector. The **sign** of $c$ controls the resultant vector's direction.

### 4 Possibilities

| Condition | Result |
| :--- | :--- |
| $c$ is $+$, $c \ge 1$ | **Expand** in the **same** direction |
| $c$ is $+$, $0 < c < 1$ | **Shrink** in the **same** direction |
| $c$ is $-$, $\lvert c \rvert \ge 1$ | **Expand** in the **opposite** direction |
| $c$ is $-$, $0 < \lvert c \rvert < 1$ | **Shrink** in the **opposite** direction |

### Example: $x_0 = (2, 3)$

- $x_1 = 3x_0 = (6, 9)$ *(expand in same direction)*
- $x_2 = 0.5x_0 = (1, 1.5)$ *(shrink in same direction)*
- $x_3 = -0.25x_0 = (-0.5, -0.75)$ *(shrink in opposite direction)*
- $x_4 = -2x_0 = (-4, -6)$ *(expand in opposite direction)*

![Scalar Multiplication Graph](diagrams/vector-scalar-multiplication-graph.svg)

### Python: Scaling & Random Vectors

```python
import numpy as np

x0 = np.array([2, 3])
print("3 * x0     =", 3 * x0)       # [6 9]         (expand, same direction)
print("0.5 * x0   =", 0.5 * x0)     # [1.0 1.5]     (shrink, same direction)
print("-0.25 * x0 =", -0.25 * x0)   # [-0.5 -0.75]  (shrink, opposite)
print("-2 * x0    =", -2 * x0)      # [-4 -6]       (expand, opposite)

# Generate random vectors with np.random.randint
v1 = np.random.randint(-5, 6, size=3)                 # ints in [-5, 5]
v2 = np.random.randint(1, 10, size=3, dtype=np.int32) # ints in [1, 9]
print("Random v1:", v1, "shape:", v1.shape, "sum:", v1 + v2)
```

---

## 4. Angle Between 2 Vectors

The angle between two vectors tells us about the **similarity** between them:

- When the angle $\theta$ between $(x_1, x_2)$ is **very small**, they tend to have **high similarity**.
- When the angle $\alpha$ between $(x_1, x_3)$ is **much larger**, they tend to have **very little similarity**—though they are **not dissimilar** unless pointing in the **opposite direction** ($180^\circ$).

*(We will explore this further in the **Cosine Similarity** topic.)*

![Angle Between Vectors Graph](diagrams/vector-angle-graph.svg)

### Python: Angle Between Two Vectors

```python
import numpy as np

x1 = np.array([2, 3])
x2 = np.array([3, -2])

cos_theta = np.dot(x1, x2) / (np.linalg.norm(x1) * np.linalg.norm(x2))
angle_deg = np.degrees(np.arccos(np.clip(cos_theta, -1.0, 1.0)))
print(f"Angle between x1 and x2: {angle_deg:.2f}°")
```
