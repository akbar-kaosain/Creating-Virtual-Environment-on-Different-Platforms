# Creating-Virtual-Environment-on-Different-Platforms
# Python Virtual Environment Setup with VS Code

A simple and practical one-page guide to creating, using, and managing Python virtual environments on macOS, Windows, and Linux using VS Code.

---

## What is a Virtual Environment?

A virtual environment is a separate Python space for each project.

It helps you:
- keep dependencies isolated
- avoid version conflicts
- keep your system Python clean

---

## Project Structure

```
myproject/
├── .venv/        # Virtual environment (auto-generated)
├── hello.py      # Your Python code
```

Do not write code inside `.venv`. It is only for environment files.

---

# macOS / Linux

## 1. Create environment

```bash
python3 -m venv .venv
```

## 2. Activate

```bash
source .venv/bin/activate
```

You should see:

```
(.venv) username@machine myproject %
```

## 3. Create a Python file

Create a file named `hello.py` and add:

```python
print("Hello World")
```

## 4. Run code

```bash
python hello.py
```

## 5. Deactivate

```bash
deactivate
```

---

# Windows (PowerShell)

## 1. Create environment

```powershell
python -m venv .venv
```

## 2. Activate

```powershell
.venv\Scripts\Activate.ps1
```

You should see:

```
(.venv) PS C:\Users\YourName\myproject>
```

## If activation is blocked

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then activate again.

## 3. Run code

```powershell
python hello.py
```

## 4. Deactivate

```powershell
deactivate
```

---

# VS Code Setup

1. Open your project folder  
2. Open terminal  
3. Look at bottom-right corner  
4. Click Python version  
5. Select `.venv`

It may look like:

```
.venv (Python 3.x)
```

---

## Run Code in VS Code (Run Button)

After creating your virtual environment, you must connect VS Code to it.

### Step 1: Select the correct Python interpreter

1. Look at the bottom-right corner of VS Code  
2. Click the Python version  
3. Select the interpreter that includes `.venv`

It will look like:

```
.venv (Python 3.x)
```

or:

```
/path/to/your/project/.venv/bin/python
```

On Windows:

```
.\.venv\Scripts\python.exe
```

---

### Step 2: Run your Python file

Open your file (for example `hello.py`) and click the ▶️ Run button.

VS Code will run something like:

```
/path/to/project/.venv/bin/python hello.py
```

---

### Important Notes

- The terminal may not show `(.venv)`
- This is normal when using the Run button
- What matters is the Python path includes `.venv`

---

### How to confirm it is working

If you see:

```
/.../.venv/bin/python hello.py
Hello World
```

Then your virtual environment is being used correctly.

---

### When to use terminal instead

Use terminal when:
- installing packages
- debugging issues
- running multiple commands

---

### Common mistake

If VS Code runs:

```
/usr/bin/python hello.py
```

or

```
python hello.py
```

(without `.venv`)

Then VS Code is using the wrong Python.

Fix: re-select interpreter from bottom-right.

---

# Daily Workflow

## First time (only once)

```bash
python3 -m venv .venv
```

## Every time you work

macOS / Linux:

```bash
source .venv/bin/activate
python hello.py
```

Windows:

```powershell
.venv\Scripts\Activate.ps1
python hello.py
```

## When done

```bash
deactivate
```

---

# Installing Packages

```bash
pip install numpy
```

Example:

```python
import numpy as np

numbers = np.array([1, 2, 3])
print(np.mean(numbers))
```

---

# Save Dependencies

```bash
pip freeze > requirements.txt
```

Install later:

```bash
pip install -r requirements.txt
```

---

# Common Mistakes

- writing code inside `.venv`
- forgetting to activate environment
- recreating `.venv` every time
- using global Python by mistake

---

# Quick Fix

If environment breaks:

macOS / Linux:

```bash
rm -rf .venv
python3 -m venv .venv
```

Windows:

```powershell
Remove-Item -Recurse -Force .venv
python -m venv .venv
```

---

# Key Takeaways

- `.venv` is project-specific  
- always activate before working  
- select `.venv` in VS Code  
- do not recreate environment repeatedly  

---

# Final Note

Using virtual environments is a basic habit in professional Python development.

Once you understand this workflow, managing projects becomes much easier.
