## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program to merge the dictionary2 with dictionary1

## 🧠 Algorithm
1. Start the program and import the `ast` module.
2. Read the first dictionary as a string from the user and convert it into a Python dictionary using `ast.literal_eval()`, storing it in `dict1`.
3. Read the second dictionary as a string from the user and convert it into a Python dictionary using `ast.literal_eval()`, storing it in `dict2`.
4. Merge `dict1` into `dict2` using the `update()` method (`dict2.update(dict1)`).
5. Print the merged dictionary `dict2`.
6. Stop the program.

## 🧾 Program

import ast

dict1=ast.literal_eval(input())

dict2=ast.literal_eval(input())

dict2.update(dict1)

print(dict2)

## Output
<img width="1007" height="220" alt="Screenshot 2026-12-18 182452" src="https://github.com/user-attachments/assets/b53cdc4f-8ada-4080-828f-a15410d153c6" /> <img width="590" height="210" alt="Screenshot 2026-12-18 182505" src="https://github.com/user-attachments/assets/cb959f79-bc7e-45ed-b78f-4b0146f4095b" />

## Result
Successfully wrote a Python program to merge the dictionary2 with dictionary1
