# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
Add code here
```
class Details:
    def __init__(self, name, age, gender):
        self.name = name
        self.age = age
        self.gender = gender

    def show(self):
        print("Name:", self.name)
        print("Age:", self.age)
        print("Gender:", self.gender)


class Employee(Details):
    def __init__(self, name, age, gender, emp_id, salary):
        super().__init__(name, age, gender)
        self.emp_id = emp_id
        self.salary = salary

    def show(self):
        print("\nEmployee Details")
        super().show()
        print("Employee ID:", self.emp_id)
        print("Salary:", self.salary)


class Patient(Details):
    def __init__(self, name, age, gender, patient_id, disease):
        super().__init__(name, age, gender)
        self.patient_id = patient_id
        self.disease = disease

    def show(self):
        print("\nPatient Details")
        super().show()
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


print("Enter employee data")
emp = Employee(input("Name: "), input("Age: "), input("Gender: "),
               input("Employee ID: "), input("Salary: "))

print("\nEnter patient data")
pat = Patient(input("Name: "), input("Age: "), input("Gender: "),
              input("Patient ID: "), input("Disease: "))

emp.show()
pat.show()
```
## Sample Output
<img width="1675" height="997" alt="image" src="https://github.com/user-attachments/assets/dc5df0eb-23e6-4cd5-b997-08d8695501e9" />

