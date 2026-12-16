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
~~~
a = int(input("Enter the first number: "))
b = int(input("Enter the second number: "))
f = lambda a, b: a + b
result = f(a, b)
print("Sum =", result)

~~~
## Sample Output
<img width="1015" height="135" alt="image" src="https://github.com/user-attachments/assets/a844cbe9-9e55-40a3-b2c8-f0432b17c29d" />

## Result


 Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.
