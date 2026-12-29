# NumPy (Numerical Python)

## Installation & Importing

- **Terminal:** `pip install numpy`
- **Google Colab:** `!pip install numpy` *(Colab already has Python libraries pre-installed; just import and use them.)*

```python
import numpy as np
```

## Python List vs. NumPy Array

| Feature | Python List | NumPy Array |
| :--- | :--- | :--- |
| **Data Type** | Heterogeneous | Homogeneous |
| **Speed** | Slower for math | Much faster |
| **Under the Hood** | Runs via Python | Runs compiled C code |
| **Memory** | High overhead | Compact (raw contiguous data) |
| **Flexibility** | Easy and fast to grow | Fixed size at creation; resizing needs copying |

## Creating Arrays (`ndarray`)

`ndarray` stands for **N-Dimensional Array**.

```python
list1 = [1, 2, 3, 4, 5]
np_arr = np.array([1, 2, 3, 4, 5])

print(list1)    # [1, 2, 3, 4, 5]
type(list1)     # <class 'list'>

print(np_arr)   # [1 2 3 4 5]
type(np_arr)    # <class 'numpy.ndarray'>
```

### 1D & 2D Arrays

```python
# 1D Array
arr_1d = np.array([1, 2, 3, 4])
# Output: [1 2 3 4]

# 2D Array
arr_2d = np.array([[1, 2, 3, 4], [5, 6, 7, 8]])
# Output:
# [[1 2 3 4]
#  [5 6 7 8]]
```

## Data Types (`dtype`)

A NumPy array is homogeneous—all elements share the same data type. `dtype` defines the data type.

```python
np.array([1, 2, 3, 4], dtype="int")    # [1 2 3 4]
np.array([1, 2, 3, 4], dtype="float")  # [1. 2. 3. 4.]
np.array([1, 2, 3, 4], dtype="str")    # ['1' '2' '3' '4']
```

## Initial Placeholders

Default values assigned at array creation time:

```python
# Zeros: 4 rows, 5 columns
arr = np.zeros((4, 5))
# [[0. 0. 0. 0. 0.]
#  [0. 0. 0. 0. 0.]
#  [0. 0. 0. 0. 0.]
#  [0. 0. 0. 0. 0.]]

# Ones: 3 rows, 2 columns
arr = np.ones((3, 2))
# [[1. 1.]
#  [1. 1.]
#  [1. 1.]]

# Specific value: 3x3 filled with 7
arr = np.full((3, 3), 7)
# [[7 7 7]
#  [7 7 7]
#  [7 7 7]]

# Identity matrix: diagonals = 1, rows = columns (m = n)
arr = np.eye(4)
# [[1. 0. 0. 0.]
#  [0. 1. 0. 0.]
#  [0. 0. 1. 0.]
#  [0. 0. 0. 1.]]
```

## Random & Spaced Values

```python
# Random floats between 0 and 1 (3 rows, 4 columns)
np.random.random((3, 4))

# Random integers: np.random.randint(low, high=None, size=None, dtype=int)
# Note: 'high' is exclusive [low, high)
np.random.randint(10)                             # Single int in [0, 10)
np.random.randint(2, 7)                           # Single int in [2, 7) -> 2..6
np.random.randint(1, 100, size=5)                 # 1D array of 5 ints
np.random.randint(2, 7, size=(3, 3))              # 2D (3x3) matrix
np.random.randint(0, 2, size=(2, 3, 4))           # 3D array (2 blocks, 3 rows, 4 cols)
np.random.randint(0, 256, size=(2, 2), dtype=np.uint8)  # Specify integer dtype

# Evenly spaced N values: np.linspace(start, end, num_values)
np.linspace(10, 30, 5)
# Output: [10. 15. 20. 25. 30.]

# N-step range (Note: np.arange is used for step-based ranges)
np.arange(10, 35, 5)
# Output: [10 15 20 25 30]
```

## Converting a Python List to a NumPy Array

```python
lst = [10, 20, 30, 40]
np_array = np.asarray(lst)
print(np_array)  # [10 20 30 40]
```

## Inspecting NumPy Arrays

| Attribute | Description |
| :--- | :--- |
| `arr.shape` | Dimensions of the array `(rows, cols)` — e.g., `(2, 4)` for 2 rows, 4 columns |
| `arr.ndim` | Number of dimensions (`1`, `2`, `3`, ...) |
| `arr.size` | Total number of elements in the array |
| `arr.dtype` | Data type of the elements in the array |

```python
a1 = np.array([10, 20, 30, 40])
a2 = np.random.randint(1, 10, size=(2, 4))
a3 = np.zeros((2, 3, 4))

print(a1.shape)  # (4,)       -> 1D with 4 elements
print(a2.shape)  # (2, 4)    -> 2 rows, 4 columns
print(a3.shape)  # (2, 3, 4) -> 2 blocks, 3 rows, 4 columns
print(a2.ndim, a2.size, a2.dtype)  # 2  8  int64
```

## Math Operations

Adding two Python lists (`list1 + list2`) concatenates them, whereas adding two NumPy arrays (`arr1 + arr2`) performs element-wise addition:

```python
# Element-wise operations
# [[1 2 3]    [[1 1 1]    [[2 3  4]
#  [4 5 6]  +  [1 1 1]  =  [5 6  7]
#  [7 8 9]]    [1 1 1]]    [8 9 10]]

np.add(a, b)
np.subtract(a, b)
np.multiply(a, b)
np.divide(a, b)
```

## Array Manipulation

### Transpose
Interchanges rows into columns:

```python
arr = np.array([[1, 2, 3], [4, 5, 6]])
arr.shape            # (2, 3)

np.transpose(arr)    # shape -> (3, 2)
# [[1 4]
#  [2 5]
#  [3 6]]
```

### Reshape
Changes the dimensions of an array without changing its data:

```python
# Given arr with shape (3, 3)
arr.reshape(9, 1)     # 9 rows, 1 column
arr.reshape(1, 9)     # 1 row, 9 columns
arr.reshape(3, 3, 1)  # 3D: 3 rows, 3 columns, 1 depth
```

> **Tip:** Use `-1` as a parameter so NumPy automatically calculates that dimension.
