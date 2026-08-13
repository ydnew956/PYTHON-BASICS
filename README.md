#  Python Basics Project

##  Project Overview

This project was completed during the Data Technician Bootcamp week 6, focusing on mastering Python programming fundamentals. The goal was to build logic, perform calculations, and create interactive scripts that engage users through input and output operations.

##  Skills Demonstrated

 ###  Core Programming Concepts

  -  **Variables** – Stored and manipulated data values for calculations and logic building.
  
  -  **print() Function** – Displayed messages, results, and feedback to users.
  
  -  **input() Function** – Collected user input to make programs interactive and dynamic.
  
  -   **Typecasting** – Converted data types (e.g., int(), float(), str()) to ensure accurate operations

  -    Applied slicing with **.loc[]** and **.iloc[]** to select rows and columns precisely.

###  Control Flow & Logic

  -  if Statements – Applied conditional logic to make decisions based on user input or data.
  
  -  for Loops – Iterated through sequences to perform repeated tasks efficiently.
  
  -  while Loops – Executed code blocks until specific conditions were met, enabling dynamic program flow.

###  Practical Applications

  - Built simple calculators and decision-making scripts using variables and if statements.
  
  - Created interactive programs that respond to user input and display results using print().
  
  - Used loops to automate repetitive tasks and perform data-driven operations.
  
  - Demonstrated logical thinking and structured problem-solving through Python syntax.

###  Outcomes

  - Developed a strong foundation in Python programming and logical reasoning.
  
  - learned how to combine variables, loops, and conditions to create functional programs.
  
  - Strengthened understanding of how Python interacts with users and processes data dynamically.

  -  Tools Used
  -  Python (Google Colab / Jupyter Notebook)
  -  Basic Python Libraries
  -  Notebook-based scripting and testing

###  How to Use
1. Download or clone the repository  
Use the Code button on GitHub to download the project as a ZIP file or clone it to your local machine.

1. Open the Python scripts  
Launch the .py files in your preferred environment such as Google Colab, Jupyter Notebook, VS Code, or IDLE.

3. Run the scripts  
Execute each script to see how variables, print(), input(), type casting, loops, and conditions work together.
Many scripts will prompt you for input — simply type your response and press Enter.

### Examples
~~~ python
#creates a stair pattern using numbers
for w in range(1, 6):
    for j in range(1, w + 1):# nested for loop
        print(j, end=" ")
    print()


~~~


```python
 #A simple calculator tool for a local community learning website.
while True:
    print("1 - Addition")
    print("2 - Subtraction")
    print("3 - Multiplication")
    print("4 - Division")
    print("5 - Exit")

    choice = input("Choose an option: ")

    if choice == "5":
        print("Exiting program.")
        break

    num1 = float(input("Enter first number: "))
    num2 = float(input("Enter second number: "))

    if choice == "1":
        print(f"Result: {num1 + num2}")
    elif choice == "2":
        print(f"Result: {num1 - num2}")
    elif choice == "3":
        print(f"Result: {num1 * num2}")
    elif choice == "4":
        print(f"Result: {num1 / num2}")
    else:
        print("Invalid option. Please try again.")
