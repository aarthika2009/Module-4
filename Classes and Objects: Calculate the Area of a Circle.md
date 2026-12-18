# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm

1. Start the program and import the `math` module to access the value of $\pi$ (`math.pi`).
2. Define a class named `ar`.
3. Define the `__init__(self, r)` constructor to accept the radius `r` and assign it to `self.r`.
4. Define a method `area(self)` inside the class to calculate the area using `math.pi * self.r**2` and print the result formatted to two decimal places.
5. Read the radius as an integer from the user and store it in `r`.
6. Create an object `c1` of the class `ar`, passing `r` as the argument.
7. Call `c1.area()` to display the area of the circle.
8. Stop the program.

## 🧾 Program

import math

class ar():

    def __init__(self,r):
    
        self.r=r
        
    def area(self):
    
        print(f'Area of circle: {math.pi*r**2:.2f}')
        
r=int(input())

c1=ar(r)

c1.area()

## Output
<img width="607" height="185" alt="Screenshot 2026-12-18 181857" src="https://github.com/user-attachments/assets/b267c2d6-c1f8-4fa5-870f-7f75cac2e3b2" />

## Result
Successfully wrote a Python program to check the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.
