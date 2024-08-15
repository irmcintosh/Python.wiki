# Password Generator Wiki

Welcome to the Password Generator wiki! This project is a Python-based application that generates secure passwords from user-provided phrases. It features options to add special characters and evaluates the strength of the generated password. Below, you will find detailed information on how to use the code, its functions, and how to create a standalone executable.

## Table of Contents
1. [Overview](#overview)
2. [Installation](#installation)
3. [Usage](#usage)
4. [Functions Explained](#functions-explained)
5. [Creating a Standalone Executable](#creating-a-standalone-executable)

## Overview

The Password Generator is a simple GUI application built with Tkinter. It allows users to input a phrase and converts this phrase into a password by replacing specific characters. Users can also add special characters to the beginning or end of the password, copy the password to the clipboard, and save it to a file. The application also evaluates and displays the strength of the generated password.

## Installation

1. **Clone the repository:**
    ```bash
    git clone https://github.com/irmcintosh/passwordGen.git
    cd passwordGen
    ```

2. **Install required packages:**
    If you don't have PyInstaller installed, you can install it via pip:
    ```bash
    pip install pyinstaller
    ```

## Usage

### Running the Script

To run the script directly, navigate to the directory containing `passwordGen.py` and execute:

```bash
python passwordGen.py
```

### User Interface

- **Enter Phrase**: Input a phrase that will be converted into a password.
- **Special Characters**: Options to add `*` or `-` at the beginning or end of the generated password.
- **Generate Password**: Generates the password based on the entered phrase and selected options.
- **Copy to Clipboard**: Copies the generated password to the clipboard.
- **Clear**: Clears the input fields and generated password.
- **Save to File**: Saves the generated password to a text file.

## Functions Explained

### `replace_letters(phrase)`

This function replaces specific characters in the input phrase with other characters to enhance security.

```python
def replace_letters(phrase):
    replacements = {
        'O': '0', 'I': '1', 'L': '1', '7': '1', '|': '1', '!': '1',
        'Z': '2', 'E': '3', 'h': '4', 'A': '4', 'y': '4',
        'S': '5', 'b': '6', 'G': '6', 'T': '7', 'K': '7',
        'B': '8', 'X': '8', 'g': '9', 'J': '9', 'P': '9',
        'N': '11', '||': '11', 'R': '12'
    }

    for key, value in replacements.items():
        phrase = re.sub(re.escape(key), value, phrase, flags=re.IGNORECASE)

    return phrase
```

### `calculate_strength(password)`

This function evaluates the strength of the generated password based on certain criteria (length, presence of uppercase letters, lowercase letters, digits, and special characters).

```python
def calculate_strength(password):
    length = len(password)
    has_upper = bool(re.search(r'[A-Z]', password))
    has_lower = bool(re.search(r'[a-z]', password))
    has_digit = bool(re.search(r'\d', password))
    has_special = bool(re.search(r'[\W_]', password))
    
    strength = length >= 8 and has_upper and has_lower and has_digit and has_special
    return "Strong" if strength else "Weak"
```

### `generate_password()`

This function generates the password by using the user input, applying character replacements, adding special characters, and displaying the password and its strength.

```python
def generate_password():
    phrase = phrase_entry.get()
    if not phrase:
        password_label.config(text="Please enter a phrase")
        strength_label.config(text="")
        return
    phrase = replace_letters(phrase)
    
    if add_star.get() == "beginning":
        phrase = '*' + phrase
    elif add_star.get() == "end":
        phrase = phrase + '*'
        
    if add_dash.get() == "beginning":
        phrase = '-' + phrase
    elif add_dash.get() == "end":
        phrase = phrase + '-'
    
    password_label.config(text=phrase)
    strength_label.config(text=f"Password Strength: {calculate_strength(phrase)}")
```

### `copy_to_clipboard()`, `clear_fields()`, `save_to_file()`

These functions handle copying the generated password to the clipboard, clearing the input fields, and saving the password to a file, respectively.

```python
def copy_to_clipboard():
    root.clipboard_clear()
    root.clipboard_append(password_label.cget("text"))

def clear_fields():
    phrase_entry.delete(0, tk.END)
    password_label.config(text="")
    strength_label.config(text="")

def save_to_file():
    password = password_label.cget("text")
    if password:
        file_path = filedialog.asksaveasfilename(defaultextension=".txt", filetypes=[("Text files", "*.txt")])
        if file_path:
            with open(file_path, "w") as file:
                file.write(password)
```

## Creating a Standalone Executable

To create a standalone executable for Windows, use PyInstaller:

1. **Navigate to the script directory:**
    ```bash
    cd C:\Users\Ian12724\Desktop\passwordGen
    ```

2. **Set the Path to PyInstaller (if not already in PATH):**
    ```bash
    set PATH=%PATH%;C:\Users\Ian12724\AppData\Roaming\Python\Python311\Scripts
    ```

3. **Run PyInstaller:**
    ```bash
    pyinstaller --onefile --windowed passwordGen.py
    ```

The standalone executable will be created in the `dist` directory.

### Notes:

- If your script relies on additional files (like images or configuration files), ensure these are included in the packaging process by editing the `.spec` file generated by PyInstaller.
- Always test the generated executable on a different machine to ensure it runs correctly and has all dependencies bundled.