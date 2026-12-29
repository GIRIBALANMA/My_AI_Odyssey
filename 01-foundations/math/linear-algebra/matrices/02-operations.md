# Linear Algebra: Matrix Operations, Determinants & Inverse

## 1. Addition, Subtraction & Scalar Multiplication

- **Addition (`A + B`):** Shapes must be identical (`A.shape == B.shape`). Performed **element-wise**, keeping the same shape.
- **Subtraction (`A - B`):** Shapes must be identical (`A.shape == B.shape`). Performed **element-wise**.
- **Scalar Multiplication (`k · A`):** Multiplies scalar `k` by **every element** of the matrix, keeping the same shape.

![Matrix Addition, Subtraction, and Scalar Multiplication](diagrams/matrix-add-sub-scalar.svg)

### Python: Element-Wise Addition, Subtraction & Scaling

```python
import numpy as np

A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

print("A + B:\n", A + B)
print("A - B:\n", A - B)
print("5 * A:\n", 5 * A)
```

---

## 2. Matrix Multiplication (2 Matrices)

**Rule:** The number of **columns in the first matrix** must equal the number of **rows in the second matrix**.

If `A` has shape `(m × n)` and `B` has shape `(p × q)`:
- Valid if and only if `n = p`.
- Output shape is `(m × q)`.

![Matrix Multiplication Shape Rule](diagrams/matrix-multiplication-shape.svg)

### Worked Examples (`2×2` Formula, `1×3 · 3×1`, `2×2 · 2×2`, `3×3 · 3×3`)

![Matrix Multiplication Worked Examples](diagrams/matrix-multiplication-examples.svg)

### Python: Dot-Product Matrix Multiplication (`@`)

Use `@` to multiply rows of the first matrix by columns of the second:

```python
import numpy as np

A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])
print("A @ B (2x2):\n", A @ B)

v_row = np.array([[1, 2, 3]])
v_col = np.array([[4], [5], [6]])
print("(1x3) @ (3x1):", v_row @ v_col)  # [[32]]
```

### Python: Random Matrix Multiplication with `np.random.randint`

Generate two shape-compatible random matrices and verify the output shape:

```python
import numpy as np

M1 = np.random.randint(1, 10, size=(2, 3))                  # shape (2, 3)
M2 = np.random.randint(-5, 6, size=(3, 4), dtype=np.int32)  # shape (3, 4)
product = M1 @ M2                                           # shape (2, 4)

print("M1:", M1.shape, "M2:", M2.shape, "-> product:", product.shape)
```

---

## 3. Matrix Multiplication (`A @ B`) vs. Element-Wise (`A * B`)

| Feature | Matrix Multiplication (`A @ B`) | Element-Wise (`A * B`, Hadamard) |
| :--- | :--- | :--- |
| **How it works** | Row-by-column dot products | Multiplies matching positions directly |
| **Shape rule** | Inner dimensions must match (`m×n` and `n×q`) | Shapes must be identical (`A.shape == B.shape`) |
| **Python operator** | `A @ B` or `np.matmul(A, B)` | `A * B` or `np.multiply(A, B)` |

![Matrix Multiplication vs Element-Wise Multiplication](diagrams/matrix-matmul-vs-elementwise.svg)

### Python: Comparing `A @ B` vs. `A * B`

```python
import numpy as np

A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

print("Matrix Multiplication (A @ B):\n", A @ B)  # [[19, 22], [43, 50]]
print("Element-Wise (A * B):\n", A * B)           # [[ 5, 12], [21, 32]]
```

---

## 4. Determinant, Adjoint & Inverse

- **Determinant (`det(A)`):** Defined only for **square matrices** (`m × m` or `n × n`). For `1×1`, `det([a]) = a`.
  - **Zero-Determinant Tricks:** `det(A) = 0` if any row/column is all zeros, any two rows/columns are identical, or one row/column is a scalar multiple of another (`R₂ = 3R₃`, `C₂ = 2C₃`).
- **Adjoint (`adj(A)`):** Transpose of the cofactor matrix (`Cᵀ`) using the checkerboard sign pattern.
- **Inverse (`A⁻¹`):** `A⁻¹ = adj(A) / det(A)` (exists only when `det(A) ≠ 0`). Equivalently, `adj(A) = |A| · A⁻¹`.

![Determinant, Adjoint, and Inverse Diagrams](diagrams/matrix-determinant-inverse.svg)

### Python: Determinant & Inverse Verification

Compute the determinant and inverse, then verify `A @ A⁻¹` equals the identity matrix `I`:

```python
import numpy as np

A = np.array([[1, 2], [3, 4]])

det_A = np.linalg.det(A)
inv_A = np.linalg.inv(A)

print(f"det(A) = {det_A:.1f}")
print("A⁻¹:\n", inv_A)
print("A @ A⁻¹ == I:", np.allclose(A @ inv_A, np.eye(2)))
```
