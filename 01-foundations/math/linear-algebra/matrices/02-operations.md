# Linear Algebra: Matrix Operations, Determinants & Inverse

## 1. Addition, Subtraction & Scalar Multiplication

- **Addition (`A + B`):** Shapes must be identical (`A.shape == B.shape`). Performed **element-wise**, keeping the same shape.
- **Subtraction (`A - B`):** Shapes must be identical (`A.shape == B.shape`). Performed **element-wise**.
- **Scalar Multiplication (`k · A`):** Multiplies scalar `k` by **every element** of the matrix, keeping the same shape.

![Matrix Addition, Subtraction, and Scalar Multiplication](diagrams/matrix-add-sub-scalar.svg)

---

## 2. Matrix Multiplication (2 Matrices)

**Rule:** The number of **columns in the first matrix** must equal the number of **rows in the second matrix**.

If `A` has shape `(m × n)` and `B` has shape `(p × q)`:
- Valid if and only if `n = p`.
- Output shape is `(m × q)`.

![Matrix Multiplication Shape Rule](diagrams/matrix-multiplication-shape.svg)

### Worked Examples (`2×2` Formula, `1×3 · 3×1`, `2×2 · 2×2`, `3×3 · 3×3`)

![Matrix Multiplication Worked Examples](diagrams/matrix-multiplication-examples.svg)

---

## 3. Determinant, Adjoint & Inverse

- **Determinant (`det(A)`):** Defined only for **square matrices** (`m × m` or `n × n`). For `1×1`, `det([a]) = a`.
  - **Zero-Determinant Tricks:** `det(A) = 0` if any row/column is all zeros, any two rows/columns are identical, or one row/column is a scalar multiple of another (`R₂ = 3R₃`, `C₂ = 2C₃`).
- **Adjoint (`adj(A)`):** Transpose of the cofactor matrix (`Cᵀ`) using the checkerboard sign pattern.
- **Inverse (`A⁻¹`):** `A⁻¹ = adj(A) / det(A)` (exists only when `det(A) ≠ 0`). Equivalently, `adj(A) = |A| · A⁻¹`.

![Determinant, Adjoint, and Inverse Diagrams](diagrams/matrix-determinant-inverse.svg)

---

## Python (NumPy) Quick Reference

```python
import numpy as np

A = np.array([[1, 2], [3, 4]])
B = np.array([[5, 6], [7, 8]])

add = A + B
sub = A - B
scaled = 5 * A
matmul = A @ B          # Matrix multiplication
det_A = np.linalg.det(A)
inv_A = np.linalg.inv(A)
```
