# Matplotlib (Data Visualization & Plotting)

## Installation & Importing

- **Google Colab:** `!pip install matplotlib`

```python
import matplotlib.pyplot as plt
import numpy as np
```

## Basic Line Plot & Labels

```python
x = np.linspace(0, 10, 100)  # 100 evenly spaced values between 0 and 10
y = np.sin(x)
z = np.cos(x)

plt.plot(x, y)               # Plots the values (not yet displayed)
plt.xlabel("Angle")
plt.ylabel("Wave")
plt.title("Sine Wave")
plt.show()                   # Displays the plotted chart
```

## Parabola ($y = x^2$)

```python
x = np.linspace(-10, 10, 20)
y = x ** 2
plt.plot(x, y)
plt.show()
```

## Line Styles, Markers & Colors

`plt.plot()` draws a solid line by default.

| Call | Result |
| :--- | :--- |
| `plt.plot(x, y, '.')` | Dotted markers (`......`) |
| `plt.plot(x, y, '+')` | Plus markers (`++++++`) |
| `plt.plot(x, y, 'r')` | Red line |
| `plt.plot(x, y, 'g')` | Green line |
| `plt.plot(x, y, 'r.')` | Red dotted markers |
| `plt.plot(x, y, 'g+')` | Green plus markers |

## Plot Stacking

Display two or more charts on the same figure:

```python
x = np.linspace(0, 10, 100)
plt.plot(x, np.sin(x), "g-")
plt.plot(x, np.cos(x), "r.")
plt.show()
```

## Bar Plot

```python
fig = plt.figure()                  # Creates an empty canvas
ax = fig.add_axes([0, 0, 1, 1])     # Places plot at (0, 0) with width=1, height=1

languages = ["Eng", "Tam", "Jap"]
people = [100, 150, 10]

ax.bar(languages, people)
plt.xlabel("Languages")
plt.ylabel("People")
plt.show()
```

## `add_axes` vs. `add_subplot`

| Feature | `add_axes([l, b, w, h])` | `add_subplot(nrow, ncol, idx)` |
| :--- | :--- | :--- |
| **Position** | Exact coordinates | Grid-based |
| **Units** | Normalized figure coordinates | Grid cell number |
| **Overlapping** | Can overlap freely anywhere | Prevents overlaps automatically within grid |

## Pie Plot

```python
ax.pie(people, labels=languages, autopct="%1.1f%%")
plt.show()
```

## Scatter Plot

```python
x = [1, 3, 5, 7]
y = [2, 4, 6, 8]

fig = plt.figure()
ax = fig.add_subplot(1, 1, 1)
ax.scatter(x, y, color="r")
plt.show()
```
