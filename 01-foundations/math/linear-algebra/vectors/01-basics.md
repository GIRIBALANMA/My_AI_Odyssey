# Linear Algebra: Vectors

## What is a Vector?

- **In Maths & Physics:** A vector is a quantity that has both **magnitude** (length) and **direction**.
- **In Computing & AI:** A vector is an ordered list of numbers (**1D array**) representing features or meaning.

### Vector Representation

Given two 2D vectors:

$$x = (2, 2) = (x_1, x_2) \implies 2\hat{i} + 2\hat{j}$$

$$y = (-3, 2) = (y_1, y_2) \implies -3\hat{i} + 2\hat{j}$$

![2D Vector Graph of x=(2,2) and y=(-3,2)](diagrams/vectors-graph.svg)

---

## Magnitude of a Vector

The magnitude (Euclidean length) of a 2D vector $(x_1, x_2)$ is:

$$\|x\| = \sqrt{x_1^2 + x_2^2}$$

**Examples:**

- For $x = (2, 2)$:

$$\|x\| = \sqrt{2^2 + 2^2} = \sqrt{8}$$

- For $y = (-3, 2)$:

$$\|y\| = \sqrt{(-3)^2 + 2^2} = \sqrt{13}$$

---

## Direction (Angle) of a Vector

Let $\theta$ be the angle of a vector with the horizontal axis:

$$\tan \theta = \frac{\text{opp}}{\text{adj}}$$

**Example for $x = (2, 2)$:**

$$\tan \theta = \frac{2}{2} = 1$$

$$\theta = \tan^{-1}(1) = 45^\circ$$

---

## Python (NumPy) Quick Reference

```python
import numpy as np

x = np.array([2, 2])
y = np.array([-3, 2])

mag_x = np.linalg.norm(x)  # sqrt(8) ≈ 2.828
mag_y = np.linalg.norm(y)  # sqrt(13) ≈ 3.606

angle_deg = np.degrees(np.arctan2(x[1], x[0]))  # 45.0°
```
