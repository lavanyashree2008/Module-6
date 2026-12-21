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
```
class Rectangle:
    def __init__(self, length, breadth):
        self.__length = length
        self.__breadth = breadth
        print(f"Inside constructor -> Length: {self.__length}, Breadth: {self.__breadth}")

    def get_area(self):
        return self.__length * self.__breadth


rect = Rectangle(10, 5)
print("Area:", rect.get_area())

# Direct access raises AttributeError due to name mangling:
# print(rect.__length)
```
## Output
```
Inside constructor -> Length: 10, Breadth: 5
Area: 50
```
## Result
Encapsulation was successfully implemented in Python using the Rectangle class with private member variables __length and __breadth, initialized in __init__(), accessed safely via class methods, and protected from direct external access.
