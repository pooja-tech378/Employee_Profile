# Employee Information Management Program

## Overview

This Python program demonstrates fundamental string operations and data handling techniques. It creates employee information, performs string concatenation, uses formatted strings (f-strings), and extracts specific data from an employee code using string slicing.

## Features

* Create and combine first and last names
* Update address information using string concatenation
* Store and display employee age and experience
* Generate a formatted employee card
* Extract department, year code, and initials from an employee code
* Demonstrate Python string slicing techniques

## Technologies Used

* Python 3

## Code Functionality

### Employee Details

The program stores:

* First Name
* Last Name
* Address
* Age
* Experience
* Position
* Salary

### Employee Card Generation

A formatted employee card is generated using Python f-strings:

```python
employee_card = f'Employee: {full_name} | Age: {employee_age} | Position: {position} | Salary: ${salary}'
```

### Employee Code Analysis

The program extracts information from the employee code:

```python
employee_code = 'DEV-2026-JD-001'
```

| Extracted Value | Result |
| --------------- | ------ |
| Department      | DEV    |
| Year Code       | 2026   |
| Initials        | JD     |

## Sample Output

```text
John Doe is 28 years old
Experience: 5 years
Employee: John Doe | Age: 28 | Position: Data Analyst | Salary: $75000
DEV
2026
JD
```

## How to Run

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Navigate to the project folder:

```bash
cd <repository-folder>
```

3. Run the Python file:

```bash
python employee_info.py
```

## Learning Concepts Covered

* Variables
* String Concatenation
* Type Conversion using `str()`
* Formatted Strings (f-strings)
* String Slicing
* Printing Output
* Basic Data Management

## Author

Poojashree K

---

This project is created for learning Python fundamentals and practicing string manipulation techniques.
