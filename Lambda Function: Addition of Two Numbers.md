# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
~~~
n = int(input("Enter the number of rows: "))
for i in range(n):
    for j in range(n - i - 1):
        print(" ", end=" ")

    for k in range(i + 1):
        num = 1
        for x in range(k):
            num = num * (i - x) // (x + 1)

        print(num, end="   ")

    print()


~~~
## Output
<img width="1026" height="457" alt="image" src="https://github.com/user-attachments/assets/00ab57c6-b16d-4aa8-a47e-47a523fd7287" />

## Result


Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.
