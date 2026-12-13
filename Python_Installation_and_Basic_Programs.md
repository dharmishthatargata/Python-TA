# Python Installation, IDE Setup and Basic Programs


In this practical, we will learn how to:

1.  Install Python on Windows, Linux or macOS.
2.  Install and configure Jupyter Notebook and Visual Studio Code (VS
    Code).
3.  Write, save and run a simple Python program.
4.  Display basic system information using Python.

------------------------------------------------------------------------

# 1. Install Python and Verify the Installation


## A. Installing Python on Windows

1.  Open a web browser.
2.  Visit the official website: https://www.python.org/downloads/
3.  Click **Download Python**.
4.  Open the downloaded installer.
5.  **Important:** Select the checkbox **Add Python to PATH**.
6.  Click **Install Now**.
7.  Wait until the installation is completed.

### Verify Python installation

1.  Open Command Prompt.
2.  Type the following command:

``` bash
python --version
```

3.  Press Enter.

Example output:

``` text
Python 3.x.x
```

The version number may be different depending on the installed version.

If the `python` command does not work, try:

``` bash
py --version
```


## B. Installing Python on macOS

1.  Visit https://www.python.org/downloads/
2.  Download the macOS installer.
3.  Open the downloaded `.pkg` file.
4.  Follow the installation instructions.

Open Terminal and verify:

``` bash
python3 --version
```

## C. Installing Python on Linux

Many Linux distributions already include Python 3. If it is not
installed, open the Terminal and use the command for your distribution.

**Ubuntu / Debian:**

``` bash
sudo apt update
sudo apt install python3
```

Verify the installation:

``` bash
python3 --version
```


## Useful commands

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `python --version`                  Checks the installed Python version
                                      on many Windows systems

  `py --version`                      Checks Python version using the
                                      Windows Python launcher

  `python3 --version`                 Checks Python version on Linux and
                                      macOS

  `python`                            Starts the Python interactive shell
                                      on systems where this command is
                                      configured

  `exit()`                            Exits the Python interactive shell
  -----------------------------------------------------------------------

**Remember:** On Windows, `python` or `py` is commonly used. On Linux
and macOS, `python3` is commonly used.



------------------------------------------------------------------------

# 2. Install and Configure IDEs

An IDE or code editor provides an environment where we can write and run
programs.

We will use:

-   Jupyter Notebook
-   Visual Studio Code (VS Code)

## A. Jupyter Notebook

### What is Jupyter Notebook?

Jupyter Notebook is an interactive environment where we can write and
execute Python code in small sections called **cells**. We can run one
cell at a time and immediately see its output.

### Installing Jupyter Notebook

First, make sure Python is installed.

1.  Open Command Prompt (Windows) or Terminal (Linux/macOS).
2.  Install Jupyter Notebook using:

``` bash
python -m pip install notebook
```

If your system uses `python3`, use:

``` bash
python3 -m pip install notebook
```

### Starting Jupyter Notebook

On Windows:

``` bash
jupyter notebook
```

On Linux/macOS:

``` bash
jupyter notebook
```

A browser window will open with the Jupyter Notebook interface.

### Creating a notebook

1.  Click **New**.
2.  Select **Python 3**.
3.  A new notebook will open.
4.  Type Python code in a cell.
5.  Press **Shift + Enter** to execute the cell.

Example:

``` python
print("Hello, Python!")
```

Output:

``` text
Hello, Python!
```

### Important Jupyter shortcuts

  Shortcut          Use
  ----------------- ----------------------------------------------------
  `Shift + Enter`   Run the current cell and move to the next cell
  `Ctrl + Enter`    Run the current cell and stay in it
  `A`               Insert a cell above (when in command mode)
  `B`               Insert a cell below (when in command mode)
  `M`               Change the cell to Markdown (when in command mode)
  `Y`               Change the cell to Code (when in command mode)

*Note: Press `Esc` to enter command mode before using the A, B, M and Y
shortcuts.*

## B. Visual Studio Code (VS Code)


### Installing VS Code

1.  Visit https://code.visualstudio.com/
2.  Download VS Code for your operating system.
3.  Open the installer.
4.  Follow the installation steps.
5.  Launch VS Code.

### Installing the Python extension

1.  Open VS Code.
2.  Click the **Extensions** icon on the left side.
3.  Search for **Python**.
4.  Select the Python extension published by Microsoft.
5.  Click **Install**.

### Selecting the Python interpreter

1.  Open the Command Palette:
    -   Windows/Linux: `Ctrl + Shift + P`
    -   macOS: `Cmd + Shift + P`
2.  Search for **Python: Select Interpreter**.
3.  Select the Python version installed on your system.

### Creating and running a Python file

1.  Open a folder in VS Code.
2.  Create a new file named `hello.py`.
3.  Write the following code:

``` python
print("Hello, Python!")
```

4.  Save the file.
5.  Click the **Run Python File** button, or open the integrated
    terminal and run:

``` bash
python hello.py
```

On Linux/macOS, you may need:

``` bash
python3 hello.py
```

Output:

``` text
Hello, Python!
```


------------------------------------------------------------------------

# 3. Write, Save and Run a Simple Python Program

We can run Python programs in two ways:

1.  Interactive mode using Jupyter Notebook.
2.  Script mode using Command Prompt or Terminal.

## A. Interactive Mode -- Jupyter Notebook

In interactive mode, we write code in a cell and execute it immediately.

### Steps

1.  Open Jupyter Notebook.
2.  Create a new Python notebook.
3.  Enter the following code in a cell.
4.  Press `Shift + Enter`.

Program:

``` python
print("Welcome to Python Programming")
print("This is my first Python program")
```

Output:

``` text
Welcome to Python Programming
This is my first Python program
```

### Saving the notebook

1.  Click **File**.
2.  Select **Save Notebook**.
3.  Give the notebook a name.

The notebook is saved with the `.ipynb` extension.

## B. Script Mode -- Command Prompt / Terminal

In script mode, we write the complete program in a file and execute that
file.

### Steps

1.  Open VS Code or any text editor.
2.  Create a file named `welcome.py`.
3.  Write the following code.
4.  Save the file.

Program:

``` python
print("Welcome to Python Programming")
print("This is my first Python program")
```

### Running the program

Open Command Prompt or Terminal in the folder where the file is saved.

On Windows:

``` bash
python welcome.py
```

You can also try:

``` bash
py welcome.py
```

On Linux/macOS:

``` bash
python3 welcome.py
```

Output:

``` text
Welcome to Python Programming
This is my first Python program
```

### Difference between Interactive Mode and Script Mode

  -----------------------------------------------------------------------
  Interactive Mode                    Script Mode
  ----------------------------------- -----------------------------------
  Executes code one statement or cell Executes code saved in a Python
  at a time.                          file.

  Output is displayed immediately.    Output is displayed after running
                                      the file.

  Commonly used in Jupyter Notebook.  Commonly used with `.py` files.

  Useful for testing small pieces of  Useful for writing complete
  code.                               programs.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 4. Python Program to Display System Information

## What is system information?

System information tells us details about the computer, such as:

-   Operating system name
-   Operating system version
-   Computer name
-   Processor information
-   Python version

Python provides built-in modules such as `platform` and `sys` to get
this information.

## Program

``` python
import platform
import sys

print("Operating System:", platform.system())
print("OS Version:", platform.version())
print("Computer Name:", platform.node())
print("Processor:", platform.processor())
print("Python Version:", sys.version)
```

## Sample Output

``` text
Operating System: Windows
OS Version: 10.0.XXXXX
Computer Name: DESKTOP
Processor: Intel64 Family 6 Model ...
Python Version: 3.x.x ...
```

*Note: The output will be different depending on the computer and
installed Python version.*

## Explanation

  -----------------------------------------------------------------------
  Statement                           Explanation
  ----------------------------------- -----------------------------------
  `import platform`                   Imports the platform module to get
                                      operating system and computer
                                      details.

  `import sys`                        Imports the sys module to get
                                      information about the Python
                                      interpreter.

  `platform.system()`                 Returns the operating system name,
                                      such as Windows, Linux or Darwin
                                      (macOS).

  `platform.version()`                Returns operating system version
                                      details.

  `platform.node()`                   Returns the computer's network
                                      name.

  `platform.processor()`              Returns processor information when
                                      available.

  `sys.version`                       Returns the installed Python
                                      version and additional build
                                      details.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Quick Revision

  Topic                            Important Point
  -------------------------------- -----------------------------------
  Python                           A high-level programming language
  Python file extension            `.py`
  Jupyter Notebook extension       `.ipynb`
  Python installation website      https://www.python.org/downloads/
  VS Code website                  https://code.visualstudio.com/
  Install Jupyter                  `python -m pip install notebook`
  Start Jupyter                    `python -m notebook`
  Check Python version             `python --version`
  Run a Python file                `python filename.py`
  Run a Jupyter cell               `Shift + Enter`
  System information module        `platform`
  Python interpreter information   `sys`


