# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
from abc import ABC, abstractmethod

import math


class Shape(ABC):

    @abstractmethod
    
    def calculate_area(self):
    
        pass


class Rectangle(Shape):

    def __init__(self, length=5, breadth=3):
    
        self.length = length
        
        self.breadth = breadth

    def calculate_area(self):
    
        return self.length * self.breadth


class Circle(Shape):

    def __init__(self, radius=4):
    
        self.radius = radius

    def calculate_area(self):
    
        return math.pi * (self.radius ** 2)


rect = Rectangle()

circle = Circle()

print("Area of Rectangle:", rect.calculate_area())

print(f"Area of Circle: {circle.calculate_area():.2f}")


## Output
<img width="273" height="47" alt="image" src="https://github.com/user-attachments/assets/a102e5f8-0c6e-4a4b-bb23-53c6ed06f271" />

## Result
Thus, the abstract base class Shape with the abstract method calculate_area() was created using Python's abc module, implemented in the Rectangle and Circle subclasses with default values, and verified by instantiating both classes and printing their calculated areas.
If
