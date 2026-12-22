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
<img width="879" height="629" alt="image" src="https://github.com/user-attachments/assets/fb6ac80d-ed17-4bd5-a79d-fefb63e4633f" />

## Output
<img width="848" height="96" alt="image" src="https://github.com/user-attachments/assets/b5abb2dd-19ae-4045-ab42-6104297d0d37" />

## Result
Thus, the Python program to create an abstract class Shape and implement the abstract method calculate_area in Rectangle and Circle subclasses was executed successfully.
