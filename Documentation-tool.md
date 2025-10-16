# What is Documentation?

Documentation is the process of creating written explanations and guides for software code that help developers understand, use, and maintain applications. In software development, documentation serves several critical purposes:

## Purpose of Documentation

- Help users (end users or API consumers) understand how to use the software.
- Help developers understand how the code is organized and how to extend or maintain it.
- Preserve institutional knowledge (design decisions, constraints, known issues).
- Onboarding: speeds newcomers up.
- Quality & trust: good docs reduce support load and increase adoption.

## Types of Documentation

1. API Reference — auto-generated from code (functions, classes, endpoints).
2. User Guide / Tutorials — narrative step-by-step usage.
3. How-To / Recipes — short tasks (e.g., "How to add auth").
4. Architecture / Design Docs — high-level decisions, diagrams.
5. Release Notes / Changelogs — what changed and why.
6. Developer Docs / Contributing — coding conventions, tests, CI.

## Which Tool — Sphinx?

Sphinx is the de-facto standard for building developer and user documentation, including API references, in Python projects. It converts plain text source files (reStructuredText or Markdown) into multiple formats like HTML, PDF, EPUB, and man pages. Sphinx is widely used and extensible through a large ecosystem of extensions. [Visit the official Sphinx Quickstart Guide](https://www.sphinx-doc.org/en/master/usage/quickstart.html).

## What Sphinx Does

- Parses documentation source files (reStructuredText and Markdown via extensions) and converts them to multiple output formats (HTML, PDF, EPUB, man).
- Pulls documentation from docstrings and auto-generates API pages using extensions like autodoc or autoapi.
- Supports theming, cross-referencing, indexing, search, and numerous extensions (math, code highlighting, OpenAPI inclusion).

## Key Sphinx Features

- Autodoc — includes docstrings to build API reference automatically. [Learn more about Autodoc](https://www.sphinx-doc.org/en/master/usage/extensions/autodoc.html).
- Napoleon — parses Google and NumPy style docstrings (popular docstring styles). [Learn more about Napoleon](https://www.sphinx-doc.org/en/master/usage/extensions/napoleon.html).
- AutoAPI — static parsing generator (no import of your package required) — great for CI and packages that are tricky to import during doc build. [Learn more about AutoAPI](https://sphinx-autoapi.readthedocs.io/en/latest/).
- OpenAPI integration — `sphinxcontrib-openapi` (and ReDoc embedding) to render REST/OpenAPI specs inside Sphinx docs — useful for documenting FastAPI endpoints. [Learn more about OpenAPI integration](https://sphinxcontrib-openapi.readthedocs.io/en/latest/).
- Themes & Hosting — provides many beautiful themes and easy deployment to Read the Docs or static hosting platforms. [Learn more about Read the Docs](https://docs.readthedocs.io/en/stable/intro/getting-started-with-sphinx.html).

## Why Choose Sphinx?

### 1. Official & Trusted Tool

- Developed and maintained by the Python community.
- Used by major projects like Python Docs, NumPy, SciPy, Pandas, and Django.
- Regularly updated to support new Python releases and documentation standards.
- Backed by extensive community support and proven best practices. [Learn more about Sphinx](https://en.wikipedia.org/wiki/Sphinx_(documentation_generator)).

### 2. Powerful & Extensible

- Offers a rich ecosystem of extensions like autodoc, napoleon, autoapi, and openapi.
- Fully customizable with themes, templates, and plugins.
- Integrates easily with FastAPI, Django REST Framework, and other frameworks.
- Supports diagrams, math equations, and syntax highlighting. [Learn more about Sphinx extensions](https://www.sphinx-doc.org/en/master/usage/extensions/index.html).

### 3. Multi-Format Output

- Generates documentation in HTML, PDF, EPUB, and more from the same source files.
- Ideal for web hosting, printed manuals, or downloadable guides.
- Offers high-quality rendering with built-in themes and customization options. [Learn more about Sphinx build](https://www.sphinx-doc.org/en/master/man/sphinx-build.html).

### 4. Modern Documentation Style

- Supports Google and NumPy style docstrings for consistency and readability.
- Automatically includes Python type hints in your documentation.
- Ensures clean, structured, and professional-looking output. [Learn more about Napoleon](https://www.sphinx-doc.org/en/master/usage/extensions/napoleon.html).

### 5. Easy Maintenance & Integration

- Keeps documentation close to the source code using docstrings.
- Automatically updates when code changes (especially with autodoc or autoapi).
- Works seamlessly with Read the Docs, GitHub Pages, or custom CI/CD pipelines.
- Reduces documentation drift and improves long-term maintainability. [Learn more about Read the Docs integration](https://docs.readthedocs.io/en/stable/intro/getting-started-with-sphinx.html).

## Installation Process — FastAPI with Sphinx Documentation

### Method 1: Add to Project Dependencies

1. **Create and activate a virtual environment** (recommended)

   ```bash
   python -m venv venv
   source venv/bin/activate        # macOS/Linux
   venv\Scripts\activate           # Windows
   ```

2. **Install FastAPI and Sphinx as project dependencies**

   ```bash
   pip install fastapi uvicorn sphinx
   ```

3. **Add Sphinx extensions commonly used for documentation**

   ```bash
   pip install sphinx-rtd-theme sphinx-autodoc-typehints sphinx-autoapi sphinxcontrib-openapi sphinxcontrib-redoc
   ```

4. **Verify installation**

   ```bash
   sphinx-build --version
   ```

   If you see the version number, Sphinx is installed successfully.

### Method 2: Global Installation

1. **Install Sphinx globally**

   ```bash
   pip install -U sphinx
   ```

2. **Verify global installation**

   ```bash
   sphinx-build --version
   ```

3. **(Optional)** Add the Python Scripts directory to your system PATH if needed:

   - **Windows:** Add `%APPDATA%\Python\PythonXX\Scripts` to PATH
   - **macOS/Linux:** Add `~/.local/bin` to PATH

   *(Replace `XX` with your Python version number, e.g., Python311.)*

### Method 3: Using a Requirements File

If your FastAPI project has a `requirements.txt` file, you can add Sphinx and related tools there:

```txt
fastapi
uvicorn
sphinx
sphinx-rtd-theme
sphinx-autodoc-typehints
sphinx-autoapi
sphinxcontrib-openapi
sphinxcontrib-redoc
```

Then install all dependencies at once:

```bash
pip install -r requirements.txt
```

### Setting Up the Documentation Folder

1. **Create a `docs` directory** inside your FastAPI project:

   ```bash
   mkdir docs
   cd docs
   ```

2. **Initialize Sphinx (auto-generates config and index files)**

   ```bash
   sphinx-quickstart
   ```

   - Choose “separate source and build directories”: **Yes**
   - Project name: your FastAPI project name
   - Author name: your name/team name
   - Project release: your version number

3. **Apply a theme (optional, but recommended)**

   In `docs/conf.py`, find the line:

   ```python
   html_theme = 'alabaster'
   ```

   Replace it with:

   ```python
   html_theme = 'sphinx_rtd_theme'
   ```

### Installing a Local Documentation Server

Once documentation is generated, you can preview it locally:

#### Option 1: Using Python’s Built-in Server (Recommended)

```bash
cd docs/_build/html
python -m http.server 8080
```

Then open your browser and go to [http://localhost:8080/](http://localhost:8080/)

#### Option 2: Using Node.js (if installed)

```bash
cd docs/_build/html
npx http-server -p 8080
```

#### Option 3: Using Live Reload with `sphinx-autobuild`

Install live reload server:

```bash
pip install sphinx-autobuild
```

Run it to auto-refresh on file changes:

```bash
sphinx-autobuild docs/source docs/_build/html
```

Now open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) to view your live documentation.

### Next Steps

- Add your Python docstrings following Google or NumPy style.
- Generate API docs automatically using autodoc or autoapi.
- Include your FastAPI OpenAPI schema with `sphinxcontrib-openapi` or `sphinxcontrib-redoc`.
- Deploy docs easily using Read the Docs or GitHub Pages.

## Documentation Process — Python + Sphinx

### Step 1: Write Documentation Comments

In Python, documentation comments are written using triple quotes (`"""`) inside functions, classes, or modules — not triple slashes (`///` like in Dart). These are called **docstrings**, and they are what Sphinx reads to auto-generate documentation.

Use either the Google-style or NumPy-style docstrings (both supported by the `sphinx.ext.napoleon` extension).

**Example: Python route with a Google-style docstring:**

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users/{user_id}")
def get_user(user_id: int):
    """
    Retrieve a user by their unique ID.

    Args:
        user_id (int): The ID of the user to retrieve.

    Returns:
        dict: A dictionary containing user information such as ID, name, and email.

    Example:
        >>> get_user(1)
        {'id': 1, 'name': 'Alice', 'email': 'alice@example.com'}
    """
    return {"id": user_id, "name": "Alice", "email": "alice@example.com"}
```

**Tip:** Every function, class, and endpoint should have a short one-line summary at the top, followed by detailed sections for parameters, returns, and examples.

### Step 2: Document Different Code Elements

#### For Classes

Document what the class does, its purpose, and key attributes.

```python
class User:
    """
    Represents a user in the system.

    Attributes:
        id (int): Unique identifier for the user.
        name (str): Full name of the user.
        email (str): User's email address.
    """

    def __init__(self, id: int, name: str, email: str):
        self.id = id
        self.name = name
        self.email = email
```

#### For Methods

Explain what the method does, its inputs, and return values.

```python
class Calculator:
    """
    A simple calculator class to perform arithmetic operations.
    """

    def add(self, a: int, b: int) -> int:
        """
        Adds two numbers together.

        Args:
            a (int): The first number.
            b (int): The second number.

        Returns:
            int: The sum of the two numbers.
        """
        return a + b
```

#### For Properties

Describe computed or read-only attributes.

```python
class Circle:
    """
    Represents a circle with a given radius.
    """

    def __init__(self, radius: float):
        self.radius = radius

    @property
    def area(self) -> float:
        """
        Calculates the area of the circle.

        Returns:
            float: The area computed using πr².
        """
        from math import pi
        return pi * self.radius ** 2
```

#### For Constants

Add short docstrings or inline comments explaining what each constant represents.

```python
# The base URL for the API service.
BASE_URL = "https://api.example.com"

# The default timeout (in seconds) for HTTP requests.
DEFAULT_TIMEOUT = 10
```

### Step 3: Use Documentation Tags

#### Parameters and Return Values

Use the **Args** and **Returns** sections (Google style) or **Parameters** / **Returns** (NumPy style) to clearly explain inputs and outputs.

```python
def multiply(a: int, b: int) -> int:
    """
    Multiplies two numbers.

    Args:
        a (int): First number.
        b (int): Second number.

    Returns:
        int: Product of `a` and `b`.
    """
    return a * b
```

#### Code Examples

Include short code snippets under an **Example** or **Examples** section to help others understand how to use your function or class.

```python
def greet(name: str) -> str:
    """
    Generates a greeting message for the user.

    Args:
        name (str): The name of the user.

    Returns:
        str: A personalized greeting message.

    Example:
        >>> greet("Yasmine")
        'Hello, Yasmine! Welcome back.'
    """
    return f"Hello, {name}! Welcome back."
```

## HTML File Generation — Python FastAPI + Sphinx

### Generate Documentation

1. **Navigate to your project root directory**

   ```bash
   cd /path/to/your/project
   ```

2. **Run Sphinx build command**

   - **Basic HTML generation**

     ```bash
     # From your docs folder
     make html
     ```

   - **Alternative (direct sphinx-build)**

     ```bash
     sphinx-build -b html docs/source docs/_build/html
     ```

3. **Wait for generation to complete**

   You'll see output like:

   ```
   Running Sphinx v6.2.0
   loading pickled environment... done
   building [mo]: targets for 0 po files that are out of date
   building [html]: targets for 10 source files that are out of date
   updating environment: 10 added, 0 changed, 0 removed
   reading sources... [100%] user_guide
   looking for now-outdated files... none found
   generating indices... genindex
   writing output... [100%] index
   build succeeded.
   ```

   The documentation will now be generated into:

   ```
   docs/_build/html/
   ```

### Understanding Generated Files

After generation, the folder structure looks like this:

```
your_project/
├── docs/
│   └── _build/
│       └── html/
│           ├── index.html              # Main documentation homepage
│           ├── search.html             # Search page
│           ├── objects.inv             # Sphinx cross-reference index
│           ├── _static/                # CSS, JavaScript, images
│           │   ├── basic.css           # Documentation styling
│           │   ├── jquery.js           # Interactive scripts
│           │   └── ...
│           ├── _sources/               # Raw .rst sources (optional)
│           ├── your_package/           # Auto-generated API docs
│           │   ├── user_class.html     # Class documentation
│           │   ├── user_class/
│           │   │   ├── get_user.html   # Method documentation
│           │   │   └── update_user.html # Method documentation
│           │   └── ...
│           └── 404.html                # Default error page
```

### Key HTML Files Explained

- **index.html:** The main entry point showing:
  - Project overview
  - Navigation menu
  - List of all modules/packages
  - Search functionality
- **Library/Package Pages:**
  - Contains descriptions of each module/package
  - Lists all classes, functions, constants, and variables
- **Class Pages:**
  - Detailed documentation for each class
  - Includes:
    - Class description and examples
    - Constructor details
    - Properties and types
    - Methods with parameters, return values, and docstring examples
    - Inheritance information
- **Method/Function Pages:**
  - Detailed method documentation, including examples, parameters, and return types

### Tip: Preview Documentation Locally

Open the HTML homepage in your browser:

```bash
# From docs/_build/html
python -m http.server 8080
```

Then visit: [http://localhost:8080/](http://localhost:8080/)

You can now navigate your full Sphinx-generated documentation like a real website.

## Localhost Webpage Display — Python + Sphinx

### Step 1: Start a Local Server

#### Option 1: Using Python (Recommended)

```bash
# Navigate to the generated HTML documentation
cd docs/_build/html

# Start the Python server
python -m http.server 8080
```

Output example:

```
Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
```

#### Option 2: Using Node.js (if installed)

```bash
# Navigate to the generated HTML documentation
cd docs/_build/html

# Start Node.js server
npx http-server -p 8080
```

Output example:

```
Starting up http-server, serving ./
Available on:
  http://127.0.0.1:8080
```

### Step 2: Open in Web Browser

1. Open your preferred web browser.
2. Navigate to: [http://localhost:8080/](http://localhost:8080/)

You should see your documentation homepage generated by Sphinx.

### What You’ll See in the Browser

**Homepage Features:**

- **Project Title:** Displayed at the top (from `conf.py` project name)
- **Module / Package List:** All documented Python modules in your project
- **Search Bar:** Real-time search across your documentation
- **Navigation Sidebar:** Expandable sections for easy browsing

### Navigation Structure Example

```
📁 Modules / Packages
  └── 📁 my_fastapi_app
      ├── 🏛️ Classes
      │   ├── User
      │   ├── AuthService
      │   └── Calculator
      ├── 🔧 Functions
      │   ├── get_user
      │   ├── multiply
      │   └── greet
      └── 📊 Constants
          └── BASE_URL
          └── DEFAULT_TIMEOUT
```

### Tip: Live Reload While Editing

For a smoother workflow, install `sphinx-autobuild` to automatically refresh your browser when doc files change:

```bash
pip install sphinx-autobuild

# Run from your project root
sphinx-autobuild docs/source docs/_build/html
```

Then open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) to see live updates as you edit your docstrings or `.rst` files.

## Configure Sphinx (`conf.py`)

After running `sphinx-quickstart`, you’ll have a `docs/source/conf.py`. Open it and make these edits:

```python
# -- Path setup --------------------------------------------------------------

import os
import sys
sys.path.insert(0, os.path.abspath('../../'))  # Add project root to sys.path

# -- Project information -----------------------------------------------------

project = 'My FastAPI Project'
author = 'Your Name'
release = '1.0'

# -- General configuration ---------------------------------------------------

extensions = [
    'sphinx.ext.autodoc',           # Automatically generate docs from docstrings
    'sphinx.ext.napoleon',          # Supports Google / NumPy docstrings
    'sphinx_autodoc_typehints',     # Show type hints in documentation
    'sphinx_autoapi.extension',     # AutoAPI: generates docs from code
    'sphinxcontrib.openapi',        # Include OpenAPI / FastAPI specs
    'sphinxcontrib.redoc',          # Redoc rendering of OpenAPI
]

templates_path = ['_templates']
exclude_patterns = []

# -- HTML output -------------------------------------------------------------

html_theme = 'sphinx_rtd_theme'
html_static_path = ['_static']

# AutoAPI configuration (optional)
autoapi_type = 'python'
autoapi_dirs = ['../../my_fastapi_app']  # Path to your package
autoapi_options = ['members', 'undoc-members', 'show-inheritance']
```

**Tip:** Make sure `sys.path` points to your project root, so autodoc can import your Python modules.

## Generate API Documentation Automatically

Sphinx can create `.rst` files for all your modules and classes automatically using `sphinx-apidoc`:

```bash
# From your project root
sphinx-apidoc -o docs/source/ my_fastapi_app
```

- `-o docs/source/` → output directory for `.rst` files
- `my_fastapi_app` → your Python package/module

This will create `.rst` files for each module, including classes, functions, and constants.

## Include FastAPI OpenAPI Specs (Optional)

You can include your FastAPI endpoints in Sphinx using Redoc or OpenAPI integration.

1. **Generate OpenAPI JSON from FastAPI**

   ```bash
   # Run FastAPI app
   uvicorn my_fastapi_app.main:app --reload
   ```

   Then visit `http://127.0.0.1:8000/openapi.json` and save it as `docs/source/openapi.json`.

2. **Add it to your Sphinx `.rst` file**

   ```rst
   OpenAPI Documentation
   ====================

   .. redoc:: openapi.json
      :title: My FastAPI API
   ```

This will render your API documentation inside Sphinx with interactive Redoc UI.

## Build HTML Documentation

Now that `conf.py` is configured and your `.rst` files are ready:

```bash
# From the docs folder
make html
```

- Check the output in `docs/_build/html/`
- Open in browser:

  ```bash
  cd docs/_build/html
  python -m http.server 8080
  ```

## Troubleshooting Localhost Display

### Problem: Page won't load

- Check server is running.
- Verify correct port (8080).
- Make sure you are in `docs/_build/html`.

### Problem: Documentation looks broken

- Ensure all files were generated properly.
- Check that CSS/JS files are loading.
- Refresh browser cache (Ctrl+F5).

### Problem: Search not working

- Verify `objects.inv` exists in documentation directory.
- Make sure browser JavaScript is enabled.
- Check browser console for JS errors.

## Why Sphinx / Why Not Sphinx

### Why Sphinx?

- Python-native and widely used (Python, NumPy, Django, FastAPI).
- Supports Google & NumPy docstrings, type hints, and autodoc.
- Generates multiple formats: HTML, PDF, EPUB.
- Extensible with themes, autoapi, OpenAPI, and Redoc.
- Keeps documentation close to code; reduces drift.

### Why Not Sphinx?

- Steeper learning curve for beginners.
- Requires Python knowledge and docstring discipline.
- Manual styling customization can be tricky.
- Large projects may require additional setup for extensions.
