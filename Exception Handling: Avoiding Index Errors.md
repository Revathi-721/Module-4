# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
~~~
list1 = [10, 20, 30, 40]

try:
    print(list1[5])  # Accessing an out-of-range index
except IndexError:
    print("You're out of list range")
~~~
## Output
<img width="542" height="202" alt="Screenshot 2026-12-10 104646" src="https://github.com/user-attachments/assets/a4467931-4284-4b1a-91f5-10794a7d4d24" />

## Result
Thus the program executed successfully
