
# Lesson 3 – Indexing and Slicing
## Practice Questions – Predict the Output

---

# Section A – Indexing (10 Questions)

## Easy Level

### Question 1

Predict the output:

```python
import numpy as np

A = np.array([12, 24, 36, 48, 60])

print(A[0])
print(A[3])
```

### Question 2

Predict the output:

```python
import numpy as np

A = np.array([5, 10, 15, 20, 25])

print(A[-1])
print(A[-3])
```

### Question 3

Predict the output:

```python
import numpy as np

A = np.array([100, 200, 300, 400, 500])

print(A[2])
print(A[-2])
print(A[-5])
```

### Question 4

Predict the output:

```python
import numpy as np

A = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
])

print(A[0, 1])
print(A[2, 2])
```

---

## Medium Level

### Question 5

Predict the output:

```python
import numpy as np

A = np.array([
    [11, 22, 33],
    [44, 55, 66],
    [77, 88, 99]
])

print(A[1, 0])
print(A[-1, -2])
print(A[0, -1])
```

### Question 6

Predict the output:

```python
import numpy as np

A = np.array([
    [2, 4, 6, 8],
    [10, 12, 14, 16],
    [18, 20, 22, 24]
])

print(A[1])
print(A[-1])
print(A[2, 3])
```

### Question 7

Predict the output:

```python
import numpy as np

A = np.array([15, 25, 35, 45, 55])

print(A[1] + A[-1])
print(A[3] - A[0])
print(A[2] * A[-2])
```

---

## Hard Level

### Question 8

Predict the output or identify the error:

```python
import numpy as np

A = np.array([10, 20, 30, 40])

print(A[-4])
print(A[4])
print(A[2])
```

### Question 9

Predict the output:

```python
import numpy as np

A = np.array([
    [5, 10, 15, 20],
    [25, 30, 35, 40],
    [45, 50, 55, 60]
])

print(A[-2, -3])
print(A[-3, -1])
print(A[1, 2] + A[2, 0])
print(A[-1, -1] - A[0, 0])
```

### Question 10

Predict the output:

```python
import numpy as np

A = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
])

A[0, 2] = 100
A[-1, -2] = 200

print(A)
print(A[0, -1] + A[-1, 1])
```

---

# Section B – Slicing (10 Questions)

## Easy Level

### Question 1

Predict the output:

```python
import numpy as np

A = np.array([10, 20, 30, 40, 50, 60])

print(A[1:4])
print(A[0:2])
```

### Question 2

Predict the output:

```python
import numpy as np

A = np.array([5, 10, 15, 20, 25, 30])

print(A[:4])
print(A[3:])
```

### Question 3

Predict the output:

```python
import numpy as np

A = np.array([2, 4, 6, 8, 10, 12, 14])

print(A[::2])
print(A[1::2])
```

### Question 4

Predict the output:

```python
import numpy as np

A = np.array([100, 200, 300, 400, 500])

print(A[::-1])
print(A[-3:])
print(A[:-2])
```

---

## Medium Level

### Question 5

Predict the output:

```python
import numpy as np

A = np.array([10, 20, 30, 40, 50, 60, 70, 80])

print(A[1:7:2])
print(A[2:8:3])
print(A[-5:-1])
```

### Question 6

Predict the output:

```python
import numpy as np

A = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
])

print(A[:, 1])
print(A[1, :])
print(A[0:2, 1:3])
```

### Question 7

Predict the output:

```python
import numpy as np

A = np.array([
    [1, 2, 3, 4],
    [5, 6, 7, 8],
    [9, 10, 11, 12],
    [13, 14, 15, 16]
])

print(A[1:3, 0:2])
print(A[:, 2:])
print(A[:2, :3])
```

---

## Hard Level

### Question 8

Predict the output:

```python
import numpy as np

A = np.array([10, 20, 30, 40, 50, 60, 70, 80])

print(A[6:1:-2])
print(A[-1:-6:-2])
print(A[2:6:-1])
print(A[::3])
```

### Question 9

Predict the output:

```python
import numpy as np

A = np.array([
    [10, 20, 30, 40],
    [50, 60, 70, 80],
    [90, 100, 110, 120],
    [130, 140, 150, 160]
])

print(A[::2, 1::2])
print(A[::-1, :])
print(A[:, ::-1])
```

### Question 10

Predict the output:

```python
import numpy as np

A = np.array([
    [1, 2, 3, 4],
    [5, 6, 7, 8],
    [9, 10, 11, 12],
    [13, 14, 15, 16]
])

print(A[-3:-1, -3:])
print(A[::-1, ::-1])
print(A[3:0:-1, 0:4:2])
```

---

# Important Rules to Remember

1. Positive indexing starts from 0.
2. Negative indexing starts from -1.
3. In slicing, the start index is included.
4. In slicing, the stop index is excluded.
5. The default step value is 1.
6. A negative step moves in the backward direction.
7. In a 2-D array, the first index represents the row.
8. In a 2-D array, the second index represents the column.
9. An out-of-range individual index raises an IndexError.
10. Slicing can return an empty array without raising an error.
