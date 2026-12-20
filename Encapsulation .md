# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
class Rectangle:

    def __init__(self, length=5, breadth=3):
    
        self.__length = length
        
        self.__breadth = breadth
        
        print("Length:", self.__length)
        
        print("Breadth:", self.__breadth)


rect = Rectangle()


## Output
<img width="215" height="42" alt="image" src="https://github.com/user-attachments/assets/d4fe80f9-c0a9-4b3e-b066-45b1fb5c8474" />

## Result
Thus, encapsulation in Python was implemented by defining the Rectangle class with private member variables __length and __breadth, initializing and displaying them from within the __init__() constructor, and instantiating a Rectangle object to verify access inside the class.
If
