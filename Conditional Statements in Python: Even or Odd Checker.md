# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is even or odd using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   * If true, print `"EVEN"`.
   * Else, print `"ODD"`.
4. End the program.

## 🧾 Program
```python
# Program to check whether a number is even or odd

a = int(input("Enter a number: "))

if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")
```

## 📤 Output

**Test case 1**
```
Enter a number: 8
EVEN
```

**Test case 2**
```
Enter a number: 7
ODD
```

**Test case 3**
```
Enter a number: 0
EVEN
```

## ✅ Result
Thus, the Python program to check whether a given number is even or odd using `if...else` statements was written and executed successfully, and the output was verified.
