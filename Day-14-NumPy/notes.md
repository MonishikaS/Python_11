
# Lesson 1 – Introduction to NumPy and Arrays
**NCERT printed pages 95–97**

## 1.1 What is NumPy?

- NumPy stands for **Numerical Python**.
- It is a Python library used for data analysis and scientific computing.
- It provides a powerful multidimensional array object and functions to work with arrays.
- NumPy arrays help perform numerical calculations efficiently.
- NumPy can work with other Python packages and can be interfaced with languages such as C and C++.

### Installing NumPy

Open the terminal/command prompt and run:

```bash
pip install numpy
```

### Importing NumPy

```python
import numpy as np
```

Explanation:

- `import` loads a library into a Python program.
- `numpy` is the library name.
- `np` is a short alias (another name) used to access NumPy functions.
- The alias `np` is commonly used, although another valid alias can be chosen.

Example:

```python
import numpy as np

numbers = np.array([10, 20, 30])
print(numbers)
```

Output:

```text
[10 20 30]
```

## 1.2 What is an array?

An **array** is a data structure used to store multiple values under one variable name. Its elements are arranged in an order and can be accessed using their index positions.

### Important characteristics of an array

1. All elements of an array have the same data type.
2. Elements are stored in contiguous memory locations.
3. Each element can be accessed using an index.
4. NumPy arrays support operations on their elements.

### Example

```text
Numbers = [10, 9, 99, 71, 90]
```

| Element | 10 | 9 | 99 | 71 | 90 |
|---|---:|---:|---:|---:|---:|
| Index | 0 | 1 | 2 | 3 | 4 |

**Important:** Python and NumPy use zero-based indexing. The first element has index `0`, not `1`.

## 1.3 What is a NumPy array?

A NumPy array is an array object provided by the NumPy library. Its official name is **`ndarray`**, which means *N-dimensional array*.

NumPy arrays are useful for storing:
- Numerical data
- Vectors (one-dimensional data)
- Matrices (two-dimensional data)
- Data arranged in multiple dimensions

## 1.4 Difference between a Python list and a NumPy array

| Python List | NumPy Array |
|---|---|
| Can store elements of different data types. | Normally stores elements of the same data type. |
| Example: `[1, 3.4, "hello"]` | Example: `np.array([1.2, 5.4, 2.7])` |
| Elements are not necessarily stored contiguously. | Elements are stored in contiguous memory locations. |
| Does not directly perform element-wise numerical operations. | Supports element-wise numerical operations. |
| Generally uses more memory for numerical data. | Generally more memory-efficient for numerical data. |
| Part of core Python. | Provided by the NumPy library. |

### Demonstration: list versus array

```python
import numpy as np

# Python list
L = [10, 20, 30]
print(L * 2)

# NumPy array
A = np.array([10, 20, 30])
print(A * 2)
```

Output:

```text
[10, 20, 30, 10, 20, 30]
[20 40 60]
```

**Teaching point:** Multiplying a list by 2 repeats the list. Multiplying a NumPy array by 2 multiplies every element by 2.

## 1.5 Creating a NumPy array from a list

The `np.array()` function converts a Python list into a NumPy array.

Syntax:

```python
array_name = np.array(list_name)
```

Example:

```python
import numpy as np

array1 = np.array([10, 20, 30])
print(array1)
```

Output:

```text
[10 20 30]
```

### Creating a 1-D array

A **one-dimensional (1-D) array** contains elements in a single sequence (one axis).

```python
array1 = np.array([10, 20, 30, 40])
print(array1)
```

Output:

```text
[10 20 30 40]
```

### What happens if the list contains different data types?

```python
array2 = np.array([5, -7.4, 'a', 7.2])
print(array2)
```

Output will contain string values because NumPy converts the values to a common compatible data type:

```text
['5' '-7.4' 'a' '7.2']
```

This is called **type promotion**. In this example, numeric values are converted to strings.

### Creating a 2-D array

A **two-dimensional (2-D) array** contains rows and columns. It is created by passing nested lists to `np.array()`.

```python
array3 = np.array([
    [2.4, 3],
    [4.91, 7],
    [0, -1]
])

print(array3)
```

Output:

```text
[[ 2.4   3.  ]
 [ 4.91  7.  ]
 [ 0.   -1.  ]]
```

Here, the array has:
- 3 rows
- 2 columns
- 6 elements

Integers are converted to floats so that all elements have a common data type.

### Common mistake

Incorrect:

```python
a = np.array(1, 2, 3, 4)
```

Correct:

```python
a = np.array([1, 2, 3, 4])
```

The list must be passed as one argument inside square brackets.

---

# Lesson 2 – Array Attributes and Other Ways of Creating Arrays
**NCERT printed pages 98–100**

## 2.1 Dimensions of an array

The number of dimensions is also called the **rank** of an array. NumPy refers to dimensions as axes.

- 1-D array: one axis.
- 2-D array: two axes.
- In a 2-D array, `axis=0` refers to the row axis (movement down the rows); `axis=1` refers to the column axis (movement across columns).

Example:

```python
A = np.array([10, 20, 30])
B = np.array([[1, 2, 3], [4, 5, 6]])
```

## 2.2 Important attributes of a NumPy array

An **attribute** gives information about an array. It is written after the array name with a dot.

### 1. `ndim` – Number of dimensions

Returns the number of dimensions of an array.

```python
A = np.array([10, 20, 30])
B = np.array([[1, 2, 3], [4, 5, 6]])

print(A.ndim)
print(B.ndim)
```

Output:

```text
1
2
```

### 2. `shape` – Number of rows and columns

Returns the size of the array in each dimension.

```python
A = np.array([10, 20, 30])
B = np.array([[1, 2, 3], [4, 5, 6]])

print(A.shape)
print(B.shape)
```

Output:

```text
(3,)
(2, 3)
```

Interpretation:
- `(3,)` means a 1-D array with 3 elements.
- `(2, 3)` means a 2-D array with 2 rows and 3 columns.

### 3. `size` – Total number of elements

Returns the total number of elements in the array.

```python
B = np.array([[1, 2, 3], [4, 5, 6]])
print(B.size)
```

Output:

```text
6
```

For a 2-D array, total elements = rows × columns.

### 4. `dtype` – Data type of elements

Returns the data type used to store the array elements.

```python
A = np.array([10, 20, 30])
B = np.array([1.5, 2.5, 3.5])

print(A.dtype)
print(B.dtype)
```

Common data types include:
- `int32`, `int64` – integers
- `float32`, `float64` – decimal numbers
- Unicode string types such as `<U...` – text

The exact integer type may depend on the computer and NumPy installation.

### 5. `itemsize` – Memory used by each element

Returns the size in **bytes** occupied by one array element.

```python
A = np.array([10, 20, 30], dtype=np.int32)
print(A.itemsize)
```

Output:

```text
4
```

Remember:
- 8 bits = 1 byte.
- 32 bits = 4 bytes.
- 64 bits = 8 bytes.

### Quick revision table

| Attribute | Meaning | Example result for `np.array([[1,2,3],[4,5,6]])` |
|---|---|---|
| `ndim` | Number of dimensions | `2` |
| `shape` | Size of each dimension | `(2, 3)` |
| `size` | Total elements | `6` |
| `dtype` | Data type | Integer type |
| `itemsize` | Bytes per element | Depends on dtype |

**Remember:** Attributes do not use parentheses. For example, `A.shape`, not `A.shape()`.

## 2.3 Other ways of creating NumPy arrays

### 1. Specifying data type using `dtype`

We can specify the data type while creating an array.

```python
A = np.array([[1, 2], [3, 4]], dtype=float)
print(A)
```

Output:

```text
[[1. 2.]
 [3. 4.]]
```

### 2. `np.zeros()` – Create an array filled with zeros

Syntax:

```python
np.zeros((rows, columns))
```

Example:

```python
A = np.zeros((3, 4))
print(A)
```

Output:

```text
[[0. 0. 0. 0.]
 [0. 0. 0. 0.]
 [0. 0. 0. 0.]]
```

By default, the elements are floats.

To create integer zeros:

```python
A = np.zeros((2, 3), dtype=int)
```

### 3. `np.ones()` – Create an array filled with ones

Syntax:

```python
np.ones((rows, columns))
```

Example:

```python
A = np.ones((3, 2))
print(A)
```

Output:

```text
[[1. 1.]
 [1. 1.]
 [1. 1.]]
```

To create integer ones:

```python
A = np.ones((2, 5), dtype=int)
```

### 4. `np.arange()` – Create an array containing a sequence

`np.arange()` works similarly to Python's `range()` function.

Syntax:

```python
np.arange(start, stop, step)
```

- `start`: first value (included).
- `stop`: ending boundary (excluded).
- `step`: difference between consecutive values.

Examples:

```python
A = np.arange(6)
print(A)

B = np.arange(-2, 24, 4)
print(B)
```

Output:

```text
[0 1 2 3 4 5]
[-2  2  6 10 14 18 22]
```

If only one argument is supplied, the sequence starts at 0 and uses step 1.

### Important comparison

| Function | Purpose |
|---|---|
| `np.array()` | Converts a list into an array |
| `np.zeros()` | Creates an array filled with zeros |
| `np.ones()` | Creates an array filled with ones |
| `np.arange()` | Creates an array containing a sequence |

---

# Lesson 3 – Indexing and Slicing
**NCERT printed pages 100–102**

## 3.1 Indexing

**Indexing** means accessing an individual element of an array using its position.

### Indexing in a 1-D array

```python
A = np.array([10, 20, 30, 40, 50])

print(A[0])
print(A[2])
print(A[4])
```

Output:

```text
10
30
50
```

Negative indexing:

```python
print(A[-1])  # Last element
print(A[-2])  # Second-last element
```

Output:

```text
50
40
```

### Indexing in a 2-D array

For a 2-D array, two indices are used:

```python
array_name[row_index, column_index]
```

- First index represents the row.
- Second index represents the column.
- Both indices start from 0.

Example:

```python
marks = np.array([
    [78, 67, 56],
    [76, 75, 47],
    [84, 59, 60],
    [67, 72, 54]
])

print(marks[0, 2])
print(marks[3, 1])
```

Output:

```text
56
72
```

Explanation:
- `marks[0, 2]`: first row, third column.
- `marks[3, 1]`: fourth row, second column.

If an index is outside the available range, NumPy raises an `IndexError`.

## 3.2 Slicing

**Slicing** means extracting a part of an array.

Syntax for a 1-D array:

```python
array_name[start : stop : step]
```

- `start` is included.
- `stop` is excluded.
- `step` tells how many positions to move each time.

Example:

```python
A = np.array([-2, 2, 6, 10, 14, 18, 22])

print(A[3:5])
```

Output:

```text
[10 14]
```

The elements at index 3 and index 4 are selected. Index 5 is excluded.

### More slicing examples

```python
A = np.array([10, 20, 30, 40, 50, 60])

print(A[:3])    # First three elements
print(A[2:])    # From index 2 to the end
print(A[::2])   # Every second element
print(A[::-1])  # Reverse the array
```

Output:

```text
[10 20 30]
[30 40 50 60]
[10 30 50]
[60 50 40 30 20 10]
```

## 3.3 Slicing in a 2-D array

For a 2-D array:

```python
array_name[row_start:row_stop, column_start:column_stop]
```

Example:

```python
A = np.array([
    [-7, 0, 10, 20],
    [-5, 1, 40, 200],
    [-1, 1, 4, 30]
])
```

### Access all elements in the third column

```python
print(A[0:3, 2])
```

Output:

```text
[10 40  4]
```

### Access the second and third rows, first and second columns

```python
print(A[1:3, 0:2])
```

Output:

```text
[[-5  1]
 [-1  1]]
```

### Use `:` to select all rows or columns

```python
print(A[:, 2])
```

Output:

```text
[10 40  4]
```

Explanation:
- `:` before the comma means all rows.
- `2` after the comma means column index 2.

### Slicing cheat sheet

| Expression | Meaning |
|---|---|
| `A[0]` | First element (1-D) or first row (2-D) |
| `A[-1]` | Last element (1-D) |
| `A[1:4]` | Index 1 to 3 |
| `A[:3]` | From beginning up to index 2 |
| `A[2:]` | From index 2 to the end |
| `A[::-1]` | Reverse a 1-D array |
| `A[:, 1]` | All rows, second column |
| `A[1, :]` | Second row, all columns |
| `A[1:3, 0:2]` | Rows 1–2 and columns 0–1 |

---

# Lesson 4 – Operations on Arrays
**NCERT printed pages 102–104**

## 4.1 Arithmetic operations

NumPy supports arithmetic operations on arrays. When two arrays have the same shape, operations are performed on corresponding elements. This is called **element-wise operation**.

Consider:

```python
A = np.array([[3, 6], [4, 2]])
B = np.array([[10, 20], [15, 12]])
```

### 1. Addition (`+`)

```python
print(A + B)
```

Output:

```text
[[13 26]
 [19 14]]
```

### 2. Subtraction (`-`)

```python
print(A - B)
```

Output:

```text
[[-7 -14]
 [-11 -10]]
```

### 3. Element-wise multiplication (`*`)

```python
print(A * B)
```

Output:

```text
[[30 120]
 [60 24]]
```

### 4. Matrix multiplication (`@`)

```python
print(A @ B)
```

Output:

```text
[[120 132]
 [ 70 104]]
```

**Important difference:**
- `A * B` multiplies corresponding elements.
- `A @ B` performs matrix multiplication.

### 5. Exponentiation (`**`)

```python
print(A ** 3)
```

Output:

```text
[[27 216]
 [64   8]]
```

Every element is raised to the power 3.

### 6. Division (`/`)

```python
print(B / A)
```

Output:

```text
[[3.33333333 3.33333333]
 [3.75       6.        ]]
```

### 7. Modulo (`%`)

Returns the remainder after division.

```python
print(B % A)
```

Output:

```text
[[1 2]
 [3 0]]
```

### Important condition

For the basic element-wise operations described here, the two arrays should have the same shape.

## 4.2 Transpose

**Transpose** changes rows into columns and columns into rows.

It is represented by `.transpose()` or `.T`.

Example:

```python
A = np.array([
    [10, -7, 0, 20],
    [-5, 1, 200, 40],
    [30, 1, -1, 4]
])

print(A.transpose())
```

Output:

```text
[[ 10  -5  30]
 [ -7   1   1]
 [  0 200  -1]
 [ 20  40   4]]
```

Original shape: `(3, 4)`

Transposed shape: `(4, 3)`

The transpose operation returns the transposed array; in this example, the original array is not changed.

## 4.3 Sorting

Sorting means arranging elements in order.

NumPy sorts in **ascending order by default**.

### Sorting a 1-D array

```python
A = np.array([1, 0, 2, -3, 6, 8, 4, 7])

A.sort()
print(A)
```

Output:

```text
[-3  0  1  2  4  6  7  8]
```

### Sorting a 2-D array row-wise

```python
A = np.array([
    [10, -7, 0, 20],
    [-5, 1, 200, 40],
    [30, 1, -1, 4]
])

A.sort()
print(A)
```

Output:

```text
[[-7  0 10 20]
 [-5  1 40 200]
 [-1  1  4 30]]
```

By default, each row is sorted independently.

### Sorting column-wise using `axis=0`

```python
A = np.array([
    [10, -7, 0, 20],
    [-5, 1, 200, 40],
    [30, 1, -1, 4]
])

A.sort(axis=0)
print(A)
```

Output:

```text
[[-5 -7 -1  4]
 [10  1  0 20]
 [30  1 200 40]]
```

### Axis reminder

| Code | What happens |
|---|---|
| `A.sort()` or `A.sort(axis=1)` | Sort each row |
| `A.sort(axis=0)` | Sort each column |

---

# Lesson 5 – Concatenating and Reshaping Arrays
**NCERT printed pages 104–106**

## 5.1 Concatenating arrays

**Concatenation** means joining two or more arrays.

NumPy uses `np.concatenate()`.

### Concatenating 1-D arrays

```python
A = np.array([10, 20, 30])
B = np.array([40, 50, 60])

C = np.concatenate((A, B))
print(C)
```

Output:

```text
[10 20 30 40 50 60]
```

### Concatenating 2-D arrays

Consider:

```python
A = np.array([[10, 20], [-30, 40]])
B = np.zeros((2, 3), dtype=int)
```

`A.shape` is `(2, 2)` and `B.shape` is `(2, 3)`.

#### Joining column-wise using `axis=1`

```python
C = np.concatenate((A, B), axis=1)
print(C)
```

Output:

```text
[[ 10  20   0   0   0]
 [-30  40   0   0   0]]
```

The arrays are joined side by side.

#### Joining row-wise using `axis=0`

```python
C = np.concatenate((A, B), axis=0)
```

This produces an error because the number of columns does not match.

### Condition for concatenation

All dimensions must match except the dimension along which the arrays are joined.

| Axis | Joining direction |
|---|---|
| `axis=0` | Row-wise (one array below another) |
| `axis=1` | Column-wise (one array beside another) |

## 5.2 Reshaping arrays

**Reshaping** means changing the arrangement or shape of an array without changing its total number of elements.

NumPy uses `reshape()`.

Syntax:

```python
array_name.reshape(rows, columns)
```

Example:

```python
A = np.arange(10, 22)
print(A)
```

Output:

```text
[10 11 12 13 14 15 16 17 18 19 20 21]
```

There are 12 elements.

### Convert into 3 rows and 4 columns

```python
B = A.reshape(3, 4)
print(B)
```

Output:

```text
[[10 11 12 13]
 [14 15 16 17]
 [18 19 20 21]]
```

### Convert into 2 rows and 6 columns

```python
C = A.reshape(2, 6)
print(C)
```

Output:

```text
[[10 11 12 13 14 15]
 [16 17 18 19 20 21]]
```

### Important rule

The total number of elements must remain the same.

For example, an array with 12 elements can be reshaped to `(3, 4)`, `(2, 6)`, `(4, 3)` or `(1, 12)`, but not `(3, 5)`.

---

# Lesson 6 – Splitting Arrays
**NCERT printed pages 106–107**

## 6.1 What is splitting?

**Splitting** means dividing one array into two or more smaller arrays (sub-arrays).

NumPy uses:

```python
np.split(array, indices_or_sections, axis=0)
```

The default axis is `0`.

There are two common ways:
1. Specify the index positions where the array should be split.
2. Specify the number of equal parts.

## 6.2 Splitting a 1-D array

```python
A = np.array([10, 20, 30, 40, 50, 60])

first, second = np.split(A, 2)

print(first)
print(second)
```

Output:

```text
[10 20 30]
[40 50 60]
```

Here, the array is divided into two equal parts.

## 6.3 Splitting at specified index positions

```python
A = np.array([10, 20, 30, 40, 50, 60, 70])

first, second, third = np.split(A, [2, 5])

print(first)
print(second)
print(third)
```

Output:

```text
[10 20]
[30 40 50]
[60 70]
```

Explanation:
- First part contains elements before index 2.
- Second part contains elements from index 2 up to index 4.
- Third part contains the remaining elements.

## 6.4 Splitting a 2-D array row-wise

```python
A = np.array([
    [10, 20],
    [30, 40],
    [50, 60],
    [70, 80]
])

top, bottom = np.split(A, 2, axis=0)

print(top)
print(bottom)
```

`axis=0` splits along the row direction.

## 6.5 Splitting a 2-D array column-wise

```python
A = np.array([
    [10, 20, 30, 40],
    [50, 60, 70, 80]
])

left, right = np.split(A, 2, axis=1)

print(left)
print(right)
```

Output:

```text
[[10 20]
 [50 60]]

[[30 40]
 [70 80]]
```

`axis=1` splits along the column direction.

### Splitting revision

| Code | Meaning |
|---|---|
| `np.split(A, 2)` | Split into 2 equal parts along axis 0 |
| `np.split(A, [2, 5])` | Split at index positions 2 and 5 |
| `np.split(A, 2, axis=0)` | Split row-wise |
| `np.split(A, 2, axis=1)` | Split column-wise |

**Note:** Equal splitting requires the selected axis length to be divisible by the number of sections.

---

# Lesson 7 – Statistical Operations on Arrays
**NCERT printed pages 107–109**

NumPy provides functions to calculate statistical values from arrays. These are useful for analysing data.

Consider:

```python
arrayA = np.array([1, 0, 2, -3, 6, 8, 4, 7])
arrayB = np.array([[3, 6], [4, 2]])
```

## 7.1 `max()` – Maximum value

Returns the largest element.

```python
print(arrayA.max())
print(arrayB.max())
```

Output:

```text
8
6
```

For a 2-D array:

```python
print(arrayB.max(axis=0))
print(arrayB.max(axis=1))
```

Output:

```text
[4 6]
[6 4]
```

## 7.2 `min()` – Minimum value

Returns the smallest element.

```python
print(arrayA.min())
print(arrayB.min())
```

Output:

```text
-3
2
```

## 7.3 `sum()` – Sum of elements

Returns the total of the elements.

```python
print(arrayA.sum())
print(arrayB.sum())
```

Output:

```text
25
15
```

For a 2-D array:

```python
print(arrayB.sum(axis=0))
print(arrayB.sum(axis=1))
```

Output:

```text
[7 8]
[9 6]
```

## 7.4 `mean()` – Average

Mean is calculated as:

```text
Mean = Sum of all values / Number of values
```

Example:

```python
print(arrayA.mean())
print(arrayB.mean())
```

Output:

```text
3.125
3.75
```

## 7.5 `std()` – Standard deviation

Standard deviation measures how spread out the values are around their mean.

```python
print(arrayA.std())
print(arrayB.std())
```

The result is a decimal value.

## 7.6 Understanding `axis` in statistical operations

For a 2-D array:

```python
A = np.array([
    [3, 6],
    [4, 2]
])
```

| Expression | Meaning | Output |
|---|---|---|
| `A.sum()` | Sum of all elements | `15` |
| `A.sum(axis=0)` | Sum down each column | `[7 8]` |
| `A.sum(axis=1)` | Sum across each row | `[9 6]` |
| `A.max(axis=0)` | Maximum in each column | `[4 6]` |
| `A.max(axis=1)` | Maximum in each row | `[6 4]` |
| `A.mean(axis=0)` | Mean of each column | `[3.5 4.]` |
| `A.mean(axis=1)` | Mean of each row | `[4.5 3.]` |

**Easy memory trick:**
- `axis=0`: work down the rows, producing one result for each column.
- `axis=1`: work across the columns, producing one result for each row.

The same axis idea applies to `sum()`, `mean()`, `max()`, `min()` and `std()`.

---

# Lesson 8 – Loading and Saving Arrays
**NCERT printed pages 109–112**

Data is often stored in text files or CSV files. NumPy provides functions to read this data into arrays and save arrays back to files.

## 8.1 What is a CSV file?

CSV stands for **Comma Separated Values**.

- It is a text-file format.
- Values are usually separated by commas.
- Each row represents a record.
- Each column represents a field or variable.

Example file `data.txt`:

```text
RollNo,Marks1,Marks2,Marks3
1,36,18,57
2,22,23,45
3,43,51,37
4,41,40,60
5,13,18,27
```

Each row should have the same number of values for a regular rectangular numerical array.

## 8.2 `np.loadtxt()` – Loading data from a file

`loadtxt()` is used to load data from a text file into a NumPy array.

Syntax:

```python
np.loadtxt(filename, skiprows=1, delimiter=',', dtype=int)
```

Example:

```python
studentdata = np.loadtxt(
    "data.txt",
    skiprows=1,
    delimiter=",",
    dtype=int
)

print(studentdata)
```

Explanation of parameters:

| Parameter | Purpose |
|---|---|
| `filename` | Name/path of the file |
| `skiprows=1` | Skips the first row (often the header) |
| `delimiter=','` | Indicates that values are separated by commas |
| `dtype=int` | Loads values as integers |
| `unpack=True` | Returns the transposed data so columns can be assigned separately |

### Loading columns separately using `unpack=True`

```python
rollno, mks1, mks2, mks3 = np.loadtxt(
    "data.txt",
    skiprows=1,
    delimiter=",",
    unpack=True,
    dtype=int
)

print(rollno)
print(mks1)
print(mks2)
print(mks3)
```

When `unpack=True`, the columns can be assigned to separate arrays.

## 8.3 `np.genfromtxt()` – Loading data with missing values

`genfromtxt()` is useful when the data file contains missing or non-numeric values.

Example file `dataMissing.txt`:

```text
RollNo,Marks1,Marks2,Marks3
1,36,18,57
2,ab,23,45
3,43,51,
4,41,40,60
5,13,18,27
```

Load the data:

```python
dataarray = np.genfromtxt(
    "dataMissing.txt",
    skip_header=1,
    delimiter=","
)

print(dataarray)
```

By default, missing or non-numeric entries in numeric columns are represented as `nan` (not a number).

### Replacing missing values

Use `filling_values` to specify a replacement value.

```python
dataarray = np.genfromtxt(
    "dataMissing.txt",
    skip_header=1,
    delimiter=",",
    filling_values=-999,
    dtype=int
)

print(dataarray)
```

Here, missing or non-numeric values are replaced with `-999`.

### Difference between `loadtxt()` and `genfromtxt()`

| `loadtxt()` | `genfromtxt()` |
|---|---|
| Used for regular, consistently formatted data. | Can handle missing values and some non-numeric entries. |
| Suitable when the data is clean. | Useful when the data contains gaps or invalid entries. |
| Common parameters include `skiprows`, `delimiter`, `dtype`, `unpack`. | Common parameters include `skip_header`, `delimiter`, `dtype`, `filling_values`. |

## 8.4 `np.savetxt()` – Saving an array to a file

`savetxt()` saves a NumPy array to a text file.

Syntax:

```python
np.savetxt(filename, array_name, delimiter=',', fmt='%i')
```

Example:

```python
np.savetxt(
    "student_output.txt",
    studentdata,
    delimiter=",",
    fmt="%i"
)
```

Explanation:
- First argument: output file name/path.
- Second argument: array to save.
- `delimiter=','`: values are separated by commas.
- `fmt='%i'`: saves values in integer format.

The `fmt` parameter controls the format used to write values. For example, `%i` is used for integers.

---
