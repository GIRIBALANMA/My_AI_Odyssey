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

### Python: Inspecting Shape & Creating Random Matrices

Use `.shape` to check `(rows, cols)` and `np.random.randint` to generate integer matrices of any shape:

```python
import numpy as np

A = np.array([[1, 2, 3], [4, 5, 6]])
print("Shape:", A.shape)  # (2, 3)

R1 = np.random.randint(10, size=(3, 3))                   # ints in [0, 10)
R2 = np.random.randint(-5, 6, size=(2, 3), dtype=np.int32) # ints in [-5, 5]
print("R1 shape:", R1.shape, "R2 shape:", R2.shape)
```

---

## Special Types of Matrices

1. **Null / Zero Matrix:** All elements in the matrix are zeros.
2. **Identity Matrix (`I`):** All diagonal values are `1` and all other values are `0`.
3. **Transpose Matrix (`Aᵀ`):** Formed by turning all rows into columns and vice versa.

![Special Matrices: Zero, Identity, and Transpose](diagrams/special-matrices.svg)

### Python: Zero, Identity & Transpose Matrices

```python
import numpy as np

zeros = np.zeros((2, 2))
identity = np.eye(4)

A = np.array([[1, 2, 3], [4, 5, 6]])
print("Transpose:\n", A.T)       # shape (3, 2)
```

---

## Special Matrix Properties

| Property | Condition |
| :--- | :--- |
| **Symmetric** | `Aᵀ = A` (`aᵢⱼ = aⱼᵢ`) |
| **Skew-Symmetric** | `Aᵀ = -A` |
| **Singular** | `det(A) = 0` *(non-invertible)* |
| **Regular (Non-Singular)** | `det(A) ≠ 0` *(invertible)* |
| **Orthogonal** | `A · Aᵀ = Aᵀ · A = I` |

### Python: Checking Matrix Properties

```python
import numpy as np

sym = np.array([[1, 2], [2, 1]])
print("Symmetric:", np.allclose(sym, sym.T))

skew = np.array([[0, 2], [-2, 0]])
print("Skew-Symmetric:", np.allclose(skew, -skew.T))

zeros = np.zeros((2, 2))
print("Singular (det == 0):", np.isclose(np.linalg.det(zeros), 0))

identity = np.eye(4)
print("Orthogonal:", np.allclose(identity @ identity.T, np.eye(4)))
```
