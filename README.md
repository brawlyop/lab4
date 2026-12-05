
# NumPy Array Analyzer — FPL19

A beginner-friendly Python program that uses NumPy to analyze an array of integers.

## Features

- Creates a NumPy array from user input.
- Finds the maximum and minimum values.
- Calculates the mean up to two decimal places.
- Displays elements at odd indices (1, 3, 5, ...).
- Adds 5 to every element using NumPy.

## Requirements

- Python 3
- NumPy

Install NumPy:

```bash
python -m pip install numpy
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/brawlyop/numpy-array.git
```

2. Open the folder:

```bash
cd numpy-array
```

3. Run the program:

```bash
python main.py
```

4. Enter the number of elements, then enter the integers separated by spaces.

## Sample Input and Output

### Example 1

**Input**
```text
5
10 20 30 40 50
```

**Output**
```text
Maximum: 50
Minimum: 10
Mean: 30.00
Elements at odd indices: [20 40]
Array after adding 5: [15 25 35 45 55]
```

### Example 2

**Input**
```text
6
-10 0 5 -5 15 20
```

**Output**
```text
Maximum: 20
Minimum: -10
Mean: 4.17
Elements at odd indices: [ 0 -5 20]
Array after adding 5: [-5  5 10  0 20 25]
```

### Example 3

**Input**
```text
4
2 4 6 8
```

**Output**
```text
Maximum: 8
Minimum: 2
Mean: 5.00
Elements at odd indices: [4 8]
Array after adding 5: [ 7  9 11 13]
```

## Concepts Used

- `np.array()` — creates a NumPy array.
- `np.max()` — finds the maximum value.
- `np.min()` — finds the minimum value.
- `np.mean()` — calculates the average.
- `arr[1::2]` — selects elements at odd indices.
- `arr + 5` — adds 5 to every element.

## Author

Tanishk Yadav

# FPL20 - Pandas Filtering and Sorting

A beginner-friendly Python program that uses Pandas to store, filter, and sort student records based on marks and attendance.

## Objective

Read student records and store them in a Pandas DataFrame. Display only students who satisfy both eligibility conditions.

## Eligibility Criteria

A student is eligible when:

- Marks are at least 60.
- Attendance is at least 75%.

## Features

- Reads student details from user input.
- Creates a Pandas DataFrame.
- Filters eligible students.
- Sorts students by marks in descending order.
- Sorts names alphabetically when marks are equal.
- Displays the total number of eligible students.
- Displays `No Eligible Students` when nobody qualifies.

## Requirements

- Python 3
- Pandas

Install Pandas:

```bash
python -m pip install pandas
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/brawlyop/pandas-filtering-sorting.git
```

2. Open the project folder:

```bash
cd pandas-filtering-sorting
```

3. Run the program:

```bash
python main.py
```

## Sample Input and Output

### Example 1: Eligible Students

**Input**
```text
4
Aman 85 90
Riya 55 80
Karan 70 75
Neha 90 85
```

**Output**
```text
 Name  Marks  Attendance
 Neha     90          85
 Aman     85          90
Karan     70          75
Total Eligible Students: 3
```

### Example 2: No Eligible Students

**Input**
```text
3
Aman 55 90
Riya 80 60
Karan 45 70
```

**Output**
```text
No Eligible Students
Total Eligible Students: 0
```

### Example 3: Tied Marks

**Input**
```text
4
Riya 80 90
Aman 80 85
Karan 75 80
Neha 80 75
```

**Output**
```text
 Name  Marks  Attendance
 Aman     80          85
 Neha     80          75
 Riya     80          90
Karan     75          80
Total Eligible Students: 4
```

## Pandas Concepts Used

| Function / Concept | Purpose |
|---|---|
| `pd.DataFrame()` | Creates a DataFrame |
| Boolean filtering | Selects eligible students |
| `sort_values()` | Sorts student records |
| `ascending=[False, True]` | Sorts marks descending and names ascending |
| `eligible.empty` | Checks whether the result is empty |
| `len()` | Counts eligible students |

## Author

Tanishk Yadav

