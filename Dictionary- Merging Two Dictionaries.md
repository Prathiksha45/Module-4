## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```python
dict1 = {'a': 1, 'b': 2}
dict2 = {'c': 3, 'd': 4}

def merge():
    dict3 = {**dict1, **dict2}
    print("Merged Dictionary:", dict3)

merge()
```

## Output
<img width="1551" height="512" alt="Screenshot 2026-12-21 115831" src="https://github.com/user-attachments/assets/9f695f58-e93e-4dc3-9ef7-7e1de6c21dde" />

## Result
Thus, the Python program to merge two dictionaries using the unpacking operator was executed successfully.
