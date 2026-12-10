# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
~~~
from math import pi

class cse:
    def mech(self, r):
        area = pi * r * r
        print("Area of Circle =", area)

r = float(input("Enter the radius: "))

obj = cse()
obj.mech(r)
~~~
## Output
<img width="526" height="207" alt="Screenshot 2026-12-10 103734" src="https://github.com/user-attachments/assets/84f5d8a4-5e8c-44f8-ad20-b058dbcc7e5c" />

## Result
Thus the program executed successfully
