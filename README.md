# Assignment 3 Interactive Calculator 

---

#  1. Overview 

This project is a command-line calculator built in Python.  
It uses a REPL (Read-Eval-Print Loop) interface and an `Operations` class to perform:

- Addition  
- Subtraction  
- Multiplication  
- Division (with division-by-zero error handling)  

Unit tests are written with **pytest**, and GitHub Actions enforces **100% test coverage**. 


# 2. Setup 

   1. **Clone the repository**
   ```bash
   git clone <git@github.com:kaw393939/module3_is601.git>
   cd <module3_is601> 
   ``` 
   2. **Create a virtual environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate   
   ```

   3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

# 3. Running the Calculator(VSCODE)

   Run the REPL:
   ```bash
   python main.py 

   ```  
   Example usage: 
   ```sql 
   Enter an operation (add, subtract, multiply, divide) and two numbers, or 'exit' to quit: add 2 3
   Result: 5.0
   ```
   Type "exit" to quit. 

# 4. Running Tests 

   Run all tests. 
   ```bash 
   pytest 
   ```
   Run with coverage
   ```bash
   pytest --cov=app --cov-report=term-missing
   ```
Coverage must be 100% for GitHub Actions to pass.
