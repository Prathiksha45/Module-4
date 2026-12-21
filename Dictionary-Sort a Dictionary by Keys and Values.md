# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
``` python
d = {'banana': 3, 'apple': 5, 'cherry': 2}

sorted_keys = dict(sorted(d.items()))
sorted_values = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original Dictionary:", d)
print("Dictionary sorted by keys:", sorted_keys)
print("Dictionary sorted by values:", sorted_values)
```

## Sample Output

<img width="1712" height="533" alt="Screenshot 2026-12-21 120040" src="https://github.com/user-attachments/assets/cd20ff57-efb1-4aa2-a529-291c4af27016" />

## Result
Thus, the Python program to sort a dictionary by keys and values in alphabetical order was executed successfully.
