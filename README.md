---

## 🐍 Python Basics Showcase

This section highlights a clean, professional Python script demonstrating core programming fundamentals.  
It’s designed to show recruiters that I understand Python syntax, structure, and foundational programming concepts used in automation, tooling, and cloud engineering.

### 🔧 What This Script Demonstrates
- Variables  
- Functions  
- Conditionals  
- Loops  
- Classes  
- User input  
- Clean formatting and professional commenting  

---

## 📦 `python_basics_showcase.py`

```python
###############################################################
# 🐍 Python Basics Showcase
# Author: Terrance
# Description:
# A clean, professional Python script demonstrating:
# - Variables
# - Functions
# - Conditionals
# - Loops
# - Classes
# - User input
###############################################################

# -------------------------------------------------------------
# 📌 Variables
# -------------------------------------------------------------
name = "Terrance"
age = 30
skills = ["AWS", "Terraform", "Python"]

print("\n=== VARIABLES ===")
print(f"Name: {name}")
print(f"Age: {age}")
print(f"Skills: {', '.join(skills)}")

# -------------------------------------------------------------
# 📌 Function Example
# -------------------------------------------------------------
def greet_user(username):
    return f"Hello, {username}! Welcome to my Python showcase."

print("\n=== FUNCTION ===")
print(greet_user(name))

# -------------------------------------------------------------
# 📌 Conditional Logic
# -------------------------------------------------------------
print("\n=== CONDITIONALS ===")
if age >= 18:
    print("You are an adult.")
else:
    print("You are a minor.")

# -------------------------------------------------------------
# 📌 Loop Example
# -------------------------------------------------------------
print("\n=== LOOP ===")
for skill in skills:
    print(f"- {skill}")

# -------------------------------------------------------------
# 📌 Class Example
# -------------------------------------------------------------
class Engineer:
    def __init__(self, name, specialty):
        self.name = name
        self.specialty = specialty

    def introduce(self):
        return f"My name is {self.name}, and I specialize in {self.specialty}."

print("\n=== CLASS ===")
eng = Engineer("Terrance", "Cloud Networking & IaC")
print(eng.introduce())

# -------------------------------------------------------------
# 📌 User Input Example
# -------------------------------------------------------------
print("\n=== USER INPUT ===")
favorite_language = input("What is your favorite programming language? ")
print(f"Nice! {favorite_language} is a great choice.\n")

