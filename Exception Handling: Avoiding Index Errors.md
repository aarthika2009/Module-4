# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm

1. Start the program.
2. Begin a `try` block to execute code that may raise an exception.
3. Read two integer inputs from the user and store them in `a` and `b`.
4. Divide `a` by `b` and print the result.
5. Add an `except ZeroDivisionError:` block to catch the error if `b` is `0`.
6. Inside the `except` block, print `"Exception caught : zero division error"`.
7. Stop the program.

## 🧾 Program

try:

    a=int(input())
    
    b=int(input())
    
    print(a/b)
    
except ZeroDivisionError:

    print("Exception caught : zero division error")
    
## Output
<img width="943" height="245" alt="Screenshot 2026-12-18 183339" src="https://github.com/user-attachments/assets/e6822511-9278-491c-b203-9986e7a92a53" />

## Result
Successfully wrote a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list
