# Naming Convention

### General
- Names should be meaningful.
- Preferably one word.
- Use lowercase letters, underscores, or capitalization. 
### Variable
Variable names should be written in lowercase letters with underscores for multiple words. In a certain function, the variables should be declared at the start. For boolean variables, the name should start with ‘is/has’.
- Examples:
  ```python
  student_name = "John Doe"
  final_exam_score = 85
  is_logged_in = True
  has_completed = False
  ```
### Constant
Constants should be declared at the beginning of a function, before any variables are initialized. The names should be in uppercase letters with underscores for multiple words.
- Examples:
  ```python
  MAX_SIZE = 100
  PI_VALUE = 3.14159
  ```
### Class 
For class names, use Pascal casing. For multiple words, the first letter of every word will be a capital letter, and there will be no underscore between the words. 
- Examples:
  ```python
  class UserRecords:
      pass

  class FlightController:
      pass
  ```
### Package/Module
Package and module names should be all lowercase letters. Using underscores is discouraged.

- Examples:
  ```python
  import datahandler
  import utilities
  ```
### Method/Function
Method and function names should be lowercase letters and with underscores for multiple words. But all names should start with ‘fun_’ to differentiate between variable names and function names. 
For boolean functions, the name should start with ‘is/has’.

- Examples:
  ```python
  def fun_get_name():
      pass

  def fun_read_file():
      pass

  def fun_is_valid():
      return True

  def fun_has_items():
      return False
  ```

### Exception
Exception classes’ names will be all lowercase with underscores for multiple words, but to differentiate from normal classes, a suffix ‘Error’ should be added.
- Examples:
  ```python
  class file_not_found_error(Exception):
      pass

  class invalid_input_error(Exception):
      pass
  ```
***
# Code Layout

### Indentation
For a continuation line, a hanging indent should be used. While using a hanging indent, there should be no arguments on the first line, and further indentation (extra 4 spaces) should be used to distinguish a continuation line.

- Example:
  ```python
  def long_function_name(
          var_one, var_two, var_three,    #8 spaces here
          var_four):                      #8 spaces here
      print(var_one)                      #4 spaces here
  ```

### Blank Lines
Before and after every function or class, use two blank lines. An extra blank line may be used to separate a group of codes. 

- Example:
  ```python
  number_1 = 5
  number_2 = 10

  def fun_sum(number_1, number_2):
      return number_1 + number_2
  ```

### Whitespace
Avoid unnecessary white spaces inside parentheses, brackets, and braces. Whitespace should be used before and after operators.

- Example:
  ```python
  x = (5 + 10)    # Correct
  x = ( 5+10 )  # Incorrect
  ```

### Word Limit for Line
Keep each line under **79 characters**.

### Import Lines
Imports are always put at the top of the file, just after any module comments and docstrings, and before module globals and constants. Imports should usually be on separate lines.

- Example:
  ```python
  import os
  import sys
  ```

### URL
- URLs used in code (e.g., API endpoints or links) should be stored in constants.
- Use UPPERCASE with descriptive names.
- Avoid hardcoding URLs directly in functions.

---
- Example:
  ```python
  API_ENDPOINT = "https://api.example.com/v1"
  DOCS_URL = "https://docs.example.com"
  ```

### Error Handling
- Always handle errors using try-except blocks.
- Avoid using bare except - specify the exact exception type.
- Log or print meaningful error messages.

---
- Example:
  ```python
  try:
     result = fun_read_file("data.txt")
  except FileNotFoundError:
     print("Error: File not found !!")
  except ValueError as e:
     print(f"Error: {e}")
  ```

### Comment
- Use ‘#’ for single-line comments.
- For multi-line explanations, use docstrings (""" """).
- Comments should be clear, concise, and relevant to the code logic.
---
- Example: 
    ```python
          # Calculate total score after bonus
          total_score = base_score + bonus

          def fun_calculate_average(numbers):
              """
              Calculate the average of a list of numbers.
              Returns the mean value.
              """
            pass
    ```


### Code Readability
- Follow consistent indentation and spacing.
- Use meaningful names for all identifiers.
- Keep functions small and focused on one task.
- Add docstrings for all classes and functions.
- Avoid deeply nested code; use early returns instead.


### HTML Formatting
- Use lowercase for HTML tags and attribute names.
- Maintain proper indentation (2 or 4 spaces).
- Use double quotes for attribute values.
- Keep line length under 120 characters for HTML files.
- Add comments for major sections in HTML.
---
- Example:
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>User Records</title>
  </head>
  <body>
    <!-- User Details Section -->
    <div class="user-container">
      <h1>User Information</h1>
    </div>
  </body>
</html>
```
---

Reference: [PEP 8 Style Guide](https://peps.python.org/pep-0008/)