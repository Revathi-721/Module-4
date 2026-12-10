# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
~~~
count = 0

file = open("story.txt", "r")

for line in file:
    if line[0] != 'T':
        count += 1

file.close()

print("Number of lines not starting with 'T' =", count)
~~~
## Output
<img width="413" height="321" alt="Screenshot 2026-12-10 105446" src="https://github.com/user-attachments/assets/022f5cc4-6df7-4c56-9766-ebd748306c6b" />
<img width="705" height="217" alt="Screenshot 2026-12-10 105504" src="https://github.com/user-attachments/assets/429de6e9-376e-4edd-b52a-957d69e5e770" />

## Result
Thus the program executed successfully
