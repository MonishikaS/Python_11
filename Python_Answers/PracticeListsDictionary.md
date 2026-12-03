# Class 11 – Python Programming Practice
## Lists and Dictionaries (14 Questions)

**Difficulty:** Easy to Medium  
**Topics Covered:**
- Lists
- Dictionaries
- `for` loop
- `while` loop
- `if`, `elif`, `else`
- List operations
- Dictionary operations

---

# SECTION A – LISTS (7 QUESTIONS)

### Q1. Sum of List Elements (Easy)

Write a Python program to create a list of 10 numbers entered by the user and calculate the sum of all elements using a `for` loop.

**Example:**
```python
Input: [10, 20, 30, 40, 50]
Output: Sum = 150
```

### Q2. Count Even and Odd Numbers (Easy)

Write a Python program to create a list of 10 integers entered by the user. Count and display how many numbers are even and how many are odd using a `for` loop and `if-else`.

**Example:**
```python
Input: [2, 5, 8, 11, 14]

Output:
Even numbers = 3
Odd numbers = 2
```

### Q3. Find the Largest Element (Easy)

Write a Python program to input 5 numbers into a list and find the largest number without using the built-in `max()` function.

Use a `for` loop.

**Example:**
```python
Input: [12, 45, 23, 67, 34]
Output: Largest number = 67
```

### Q4. Search an Element in a List (Easy–Medium)

Write a Python program to input 8 numbers into a list. Ask the user to enter a number to search.

Use a `while` loop to check whether the number exists in the list.

Display:
- "Element Found" if the number exists.
- "Element Not Found" otherwise.

**Example:**
```python
List = [10, 20, 30, 40, 50]
Search = 30

Output: Element Found
```

### Q5. Display Positive, Negative and Zero Elements (Medium)

Write a Python program to input 10 integers into a list and display all positive, negative and zero elements separately using a `for` loop and `if-elif-else`.

**Example:**
```python
Input: [-2, 5, 0, -8, 9, 3]

Output:
Positive numbers: [5, 9, 3]
Negative numbers: [-2, -8]
Zeros: 1
```

### Q6. Reverse a List Using While Loop (Medium)

Write a Python program to input 5 elements into a list and display them in reverse order without using the `reverse()` function or slicing.

Use a `while` loop.

**Example:**
```python
Input: [10, 20, 30, 40, 50]
Output: [50, 40, 30, 20, 10]
```

### Q7. Remove Duplicate Elements (Medium)

Write a Python program to input 10 numbers into a list and create a new list containing only unique elements.

Use a `for` loop and `if` condition. Do not use `set()`.

**Example:**
```python
Input: [10, 20, 10, 30, 20, 40]
Output: [10, 20, 30, 40]
```

---

# SECTION B – DICTIONARIES (7 QUESTIONS)

### Q8. Create and Display a Dictionary (Easy)

Write a Python program to create a dictionary containing the names of 5 students as keys and their marks as values.

Display all the keys and values using a `for` loop.

**Example:**
```python
Output:
Rahul : 85
Aman : 90
Priya : 78
Neha : 92
Riya : 88
```

### Q9. Find the Total Marks (Easy)

Write a Python program to create a dictionary containing 5 subjects and their marks.

Calculate and display the total marks obtained using a `for` loop.

**Example:**
```python
marks = {
    "English": 80,
    "Maths": 90,
    "Python": 95,
    "Physics": 85,
    "Chemistry": 75
}

Output: Total Marks = 425
```

### Q10. Count Students Who Passed (Easy–Medium)

Write a Python program to create a dictionary containing student names and their marks.

Count the number of students who passed. A student passes if their marks are 40 or above.

Use a `for` loop and `if-else`.

**Example:**
```python
students = {
    "Aman": 75,
    "Riya": 35,
    "Rahul": 60,
    "Neha": 25,
    "Priya": 80
}

Output:
Passed = 3
Failed = 2
```

### Q11. Search for a Key in a Dictionary (Easy–Medium)

Write a Python program to create a dictionary containing 5 students and their marks.

Ask the user to enter a student's name and check whether that name exists in the dictionary.

Use a `while` loop and `if-else`.

**Example:**
```python
Input: Rahul
Output: Student Found
```

### Q12. Find the Student with Highest Marks (Medium)

Write a Python program to create a dictionary containing 5 student names and their marks.

Find and display the name of the student who scored the highest marks.

Do not use the built-in `max()` function.

**Example:**
```python
students = {
    "Aman": 78,
    "Riya": 92,
    "Rahul": 85,
    "Neha": 88,
    "Priya": 95
}

Output:
Topper = Priya
Highest Marks = 95
```

### Q13. Count Vowels in a Word (Medium)

Write a Python program to input a word from the user and create a dictionary that stores each vowel and its frequency in the word.

Use a `for` loop and `if` condition.

**Example:**
```python
Input: education

Output:
{
    'a': 1,
    'e': 1,
    'i': 1,
    'o': 1,
    'u': 1
}
```

### Q14. Update Dictionary Values (Medium)

Write a Python program to create a dictionary containing 5 products and their prices.

Ask the user to enter a product name and a new price.

- If the product exists, update its price.
- Otherwise, display "Product Not Found".

Use a `while` loop and `if-else`.

**Example:**
```python
products = {
    "Pen": 10,
    "Book": 50,
    "Pencil": 5
}

Input:
Product = Book
New Price = 60

Output:
{'Pen': 10, 'Book': 60, 'Pencil': 5}
```

---

# SECTION C – ANSWERS / SOLUTIONS

## LIST PROGRAMS – ANSWERS

### Answer 1. Sum of List Elements

```python
L = []

for i in range(5):
    n = int(input("Enter a number: "))
    L.append(n)

total = 0

for x in L:
    total = total + x

print("List:", L)
print("Sum =", total)
```

### Answer 2. Count Even and Odd Numbers

```python
L = []

for i in range(10):
    n = int(input("Enter a number: "))
    L.append(n)

even = 0
odd = 0

for x in L:
    if x % 2 == 0:
        even += 1
    else:
        odd += 1

print("Even numbers =", even)
print("Odd numbers =", odd)
```

### Answer 3. Find the Largest Element

```python
L = []

for i in range(5):
    n = int(input("Enter a number: "))
    L.append(n)

largest = L[0]

for x in L:
    if x > largest:
        largest = x

print("Largest number =", largest)
```

### Answer 4. Search an Element in a List

```python
L = [10, 20, 30, 40, 50]

n = int(input("Enter number to search: "))

i = 0
found = False

while i < len(L):
    if L[i] == n:
        found = True
        break
    i += 1

if found:
    print("Element Found")
else:
    print("Element Not Found")
```

### Answer 5. Positive, Negative and Zero Elements

```python
L = [-2, 5, 0, -8, 9, 3]

positive = []
negative = []
zeros = 0

for x in L:
    if x > 0:
        positive.append(x)
    elif x < 0:
        negative.append(x)
    else:
        zeros += 1

print("Positive numbers:", positive)
print("Negative numbers:", negative)
print("Zeros:", zeros)
```

### Answer 6. Reverse a List Using While Loop

```python
L = [10, 20, 30, 40, 50]

i = len(L) - 1

while i >= 0:
    print(L[i], end=" ")
    i -= 1
```

### Answer 7. Remove Duplicate Elements

```python
L = [10, 20, 10, 30, 20, 40]

new_list = []

for x in L:
    if x not in new_list:
        new_list.append(x)

print("Original List:", L)
print("Unique List:", new_list)
```

---

## DICTIONARY PROGRAMS – ANSWERS

### Answer 8. Create and Display a Dictionary

```python
students = {
    "Rahul": 85,
    "Aman": 90,
    "Priya": 78,
    "Neha": 92,
    "Riya": 88
}

for name in students:
    print(name, ":", students[name])
```

### Answer 9. Find the Total Marks

```python
marks = {
    "English": 80,
    "Maths": 90,
    "Python": 95,
    "Physics": 85,
    "Chemistry": 75
}

total = 0

for subject in marks:
    total += marks[subject]

print("Total Marks =", total)
```

### Answer 10. Count Students Who Passed

```python
students = {
    "Aman": 75,
    "Riya": 35,
    "Rahul": 60,
    "Neha": 25,
    "Priya": 80
}

passed = 0
failed = 0

for name in students:
    if students[name] >= 40:
        passed += 1
    else:
        failed += 1

print("Passed =", passed)
print("Failed =", failed)
```

### Answer 11. Search for a Key in a Dictionary

```python
students = {
    "Aman": 75,
    "Riya": 85,
    "Rahul": 90,
    "Neha": 70,
    "Priya": 95
}

name = input("Enter student name: ")

keys = list(students.keys())

i = 0
found = False

while i < len(keys):
    if keys[i] == name:
        found = True
        break
    i += 1

if found:
    print("Student Found")
else:
    print("Student Not Found")
```

### Answer 12. Find Student with Highest Marks

```python
students = {
    "Aman": 78,
    "Riya": 92,
    "Rahul": 85,
    "Neha": 88,
    "Priya": 95
}

topper = ""
highest = 0

for name in students:
    if students[name] > highest:
        highest = students[name]
        topper = name

print("Topper =", topper)
print("Highest Marks =", highest)
```

### Answer 13. Count Vowels in a Word

```python
word = input("Enter a word: ")

vowels = {
    "a": 0,
    "e": 0,
    "i": 0,
    "o": 0,
    "u": 0
}

for ch in word.lower():
    if ch in vowels:
        vowels[ch] += 1

for v in vowels:
    if vowels[v] > 0:
        print(v, ":", vowels[v])
```

### Answer 14. Update Dictionary Values

```python
products = {
    "Pen": 10,
    "Book": 50,
    "Pencil": 5,
    "Eraser": 8,
    "Scale": 15
}

name = input("Enter product name: ")

keys = list(products.keys())

i = 0
found = False

while i < len(keys):
    if keys[i] == name:
        found = True
        break
    i += 1

if found:
    price = int(input("Enter new price: "))
    products[name] = price
    print("Updated Dictionary:", products)
else:
    print("Product Not Found")
```

---

