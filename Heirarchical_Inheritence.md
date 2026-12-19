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
```
class Details:
    def __init__(self):
        self.name = ""
        self.age = 0

    def getName(self):
        self.name = input("Enter name: ")

    def getAge(self):
        self.age = int(input("Enter age: "))


class Employee(Details):
    def __init__(self):
        super().__init__()
        self.employee_id = ""
        self.department = ""

    def getEmployeeDetails(self):
        self.getName()
        self.getAge()
        self.employee_id = input("Enter employee ID: ")
        self.department = input("Enter department: ")

    def displayEmployeeDetails(self):
        print("\n--- Employee Details ---")
        print(f"Name: {self.name}")
        print(f"Age: {self.age}")
        print(f"Employee ID: {self.employee_id}")
        print(f"Department: {self.department}")


class Patient(Details):
    def __init__(self):
        super().__init__()
        self.patient_id = ""
        self.diagnosis = ""

    def getPatientDetails(self):
        self.getName()
        self.getAge()
        self.patient_id = input("Enter patient ID: ")
        self.diagnosis = input("Enter diagnosis: ")

    def displayPatientDetails(self):
        print("\n--- Patient Details ---")
        print(f"Name: {self.name}")
        print(f"Age: {self.age}")
        print(f"Patient ID: {self.patient_id}")
        print(f"Diagnosis: {self.diagnosis}")


emp = Employee()
emp.getEmployeeDetails()
emp.displayEmployeeDetails()

pat = Patient()
pat.getPatientDetails()
pat.displayPatientDetails()
```  
## Sample Output
```
Enter name: Karthik
Enter age: 29
Enter employee ID: EMP104
Enter department: Engineering

--- Employee Details ---
Name: Karthik
Age: 29
Employee ID: EMP104
Department: Engineering

Enter name: Meera
Enter age: 42
Enter patient ID: PAT209
Enter diagnosis: Seasonal Fever

--- Patient Details ---
Name: Meera
Age: 42
Patient ID: PAT209
Diagnosis: Seasonal Fever
```
Result
The Python program successfully demonstrated Hierarchical Inheritance using a base class Details (with name, age, getName(), and getAge()) and two derived classes, Employee and Patient, collecting and displaying details for both without duplicating common attributes or methods.
