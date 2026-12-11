Marriage Eligibility Checker 📝

A simple Python program that checks marriage eligibility based on the user's age.

Features

- Takes age as user input.
- Checks eligibility for ages between 18 and 40.
- Validates incorrect age (0 or negative).
- Displays appropriate messages.

Code

age = int(input("Enter your age: "))

if age >= 18 and age <= 40:
    print("Eligible for marriage")
elif age <= 0:
    print("Enter your correct age")
else:
    print("Not eligible for marriage")

How to Run

1. Install Python.
2. Clone this repository.
3. Run the command:

python main.py

Example Output

Enter your age: 25
Eligible for marriage

Language

Python 🐍

Author

Beginner Python Practice Project.