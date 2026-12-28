# Linear Algebra: Matrices Basics

## Scalar vs. Vector vs. Matrix

1. **Scalar:** A single number (magnitude of any range).
2. **Vector:** A 1D array of values with only **one row** (`1 × n`) or **one column** (`m × 1`).
3. **Matrix:** A 2D grid containing **multiple rows and columns** (`m` rows, `n` columns).

> **Important Intuition:** A vector is also a type of matrix that contains either one row (horizontal) or one column (vertical).

![Scalar, Vector, and Matrix](diagrams/scalar-vector-matrix.svg)

---

## Shape & General Notation

- `m` → Number of rows
- `n` → Number of columns
- Element `aᵢⱼ` → `i` is the row index, `j` is the column index (e.g., `a₂₃ → arr[2][3]`).

![Matrix Shape and Element Position](diagrams/matrix-shape-and-position.svg)

---

## Special Types of Matrices

1. **Null / Zero Matrix:** All elements in the matrix are zeros.
2. **Identity Matrix (`I`):** All diagonal values are `1` and all other values are `0`.
3. **Transpose Matrix (`Aᵀ`):** Formed by turning all rows into columns and vice versa.

![Special Matrices: Zero, Identity, and Transpose](diagrams/special-matrices.svg)

---

## Special Matrix Properties

| Property | Condition |
| :--- | :--- |
| **Symmetric** | `Aᵀ = A` (`aᵢⱼ = aⱼᵢ`) |
| **Skew-Symmetric** | `Aᵀ = -A` |
| **Singular** | `det(A) = 0` *(non-invertible)* |
| **Regular (Non-Singular)** | `det(A) ≠ 0` *(invertible)* |
| **Orthogonal** | `A · Aᵀ = Aᵀ · A = I` |

---

## Python (NumPy) Quick Reference

```python
import numpy as np

A = np.array([[1, 2, 3], [4, 5, 6]])
print(A.shape)   # (2, 3)
print(A.T)       # Transpose: shape (3, 2)

zeros = np.zeros((2, 2))
identity = np.eye(4)
```
