# Arithmetic Calculator

## Overview

A Python-based arithmetic calculator that provides both command-line and interactive GUI interfaces for performing basic mathematical operations.

## Features

- **Addition:** Adds two numbers.
- **Subtraction:** Subtracts the second number from the first.
- **Multiplication:** Multiplies two numbers.
- **Division:** Divides two numbers with division-by-zero handling.
- **Power:** Calculates a number raised to a specified exponent.
- **Command-Line Interface:** Performs calculations through terminal input.
- **Graphical User Interface:** Provides an interactive interface for performing calculations.
- **Automated Testing:** Validates calculation functions using pytest.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| pytest | Automated unit testing |
| Tkinter | Desktop GUI development |
| VS Code | GUI development and execution environment |
| Git & GitHub | Version control and project hosting |

## Getting Started

### Prerequisites

- Python 3.9 or later
- pip (Python package installer)


### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/ShaneAdams835/Arithmetic-Calculator.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Arithmetic-Calculator
   ```

3. Install the project dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

The calculator provides two interfaces: a command-line interface (CLI) and a graphical user interface (GUI).

### 1. Command-Line Calculator

Run the following command from the project directory:

```bash
python3 cli_calculator.py
```

Follow the terminal prompts to enter numbers and select an arithmetic operation.

### 2. GUI Calculator

The graphical interface is developed using Python's built-in `Tkinter` library.

To launch the GUI:

```bash
python3 calculator_gui.py
```

The calculator window will open. Enter the numbers, select an arithmetic operation, and click **Calculate** to view the result. Use **Reset** to clear the inputs and start again.

### Running Tests

Execute the following command from the project root directory:

```bash
python3 -m pytest -v
```


