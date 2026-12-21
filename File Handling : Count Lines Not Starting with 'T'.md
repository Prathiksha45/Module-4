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
```python
lines = [
    "The sun is bright",
    "Hello world",
    "Today is Monday",
    "Python is easy"
]

count = 0

for line in lines:
    if not line.startswith('T'):
        count += 1

print("Number of lines not starting with T:", count)
```
## Output
<img width="1592" height="570" alt="Screenshot 2026-12-21 122427" src="https://github.com/user-attachments/assets/51129b5a-b411-4c80-b1ae-85ed3cd585ad" />

## Result
Thus, the Python program to count the number of lines not starting with 'T' in a text file was executed successfully.
