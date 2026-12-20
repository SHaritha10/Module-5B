# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np

# Get dimensions and elements for the 2D array from the user
rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns: "))

print("Enter the elements row-wise (space-separated):")
elements = [list(map(int, input().split())) for _ in range(rows)]

# Create the 2D NumPy array
arr = np.array(elements)

# Sort each column in ascending order (axis=0)
sorted_arr = np.sort(arr, axis=0)

# Display the original and sorted arrays
print("\nOriginal 2D Array:")
print(arr)

print("\nColumn-wise Sorted 2D Array (Ascending):")
print(sorted_arr)
```

## Output
```
Enter the number of rows: 3
Enter the number of columns: 3
Enter the elements row-wise (space-separated):
9 2 7
4 8 1
5 3 6

Original 2D Array:
[[9 2 7]
 [4 8 1]
 [5 3 6]]

Column-wise Sorted 2D Array (Ascending):
[[4 2 1]
 [5 3 6]
 [9 8 7]]
 ```
## Result
Thus, the NumPy program to sort the elements in each column of a given 2D array in ascending order was successfully written and executed using np.sort() with axis=0.
