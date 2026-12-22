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

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

print("Enter elements row-wise:")
elements = []
for _ in range(rows):
    row = list(map(int, input().split()))
    elements.append(row)

arr = np.array(elements)
sorted_arr = np.sort(arr, axis=0)

print("\nOriginal 2D Array:")
print(arr)

print("\nColumn-wise Sorted 2D Array:")
print(sorted_arr)
```

## Output
```
Enter number of rows: 3
Enter number of columns: 3
Enter elements row-wise:
9 4 7
2 8 1
5 3 6

Original 2D Array:
[[9 4 7]
 [2 8 1]
 [5 3 6]]

Column-wise Sorted 2D Array:
[[2 3 1]
 [5 4 6]
 [9 8 7]]
 ```


## Result
The NumPy program successfully reads a 2D array from the user and sorts each column in ascending order using np.sort(arr, axis=0).
