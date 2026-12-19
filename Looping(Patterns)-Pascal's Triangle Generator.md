# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```
from math import factorial

rows = int(input("Enter the number of rows: "))

for n in range(rows):

    # spaces to shape the triangle
    
    print(" " * (rows - n - 1), end="")
    
    for k in range(n + 1):
    
        value = factorial(n) // (factorial(k) * factorial(n - k))
        
        print(value, end=" ")
        
    print()
    
    ```
    Sample Output

<img width="325" height="185" alt="image" src="https://github.com/user-attachments/assets/7d986bef-1c63-45b9-a4dd-662f5787f6fd" />


## Result
Thus, the Python program to generate Pascal's Triangle using numbers was written and executed successfully.
