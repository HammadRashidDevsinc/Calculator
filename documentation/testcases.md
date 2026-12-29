# Test Case Documentation

## 1. Overview

This document outlines the test scenarios, test data, testing techniques, and expected results for the Arithmetic Calculator project.

The test cases validate the core arithmetic operations implemented in `calculator.py`.

## 2. Testing Approach

The test cases are designed using the following Black Box Testing techniques:

- **Equivalence Partitioning (EP):** Dividing input data into groups expected to produce similar behavior and selecting representative values from each group.
- **Boundary Value Analysis (BVA):** Testing values at or around critical boundaries, such as zero and exponent limits.

## 3. Test Scenarios and Test Cases

### 3.1 Addition

| Test Case ID | Test Scenario | Test Data (num1, num2) | Expected Result | Technique |
|---|---|---|---|---|
| ADD-01 | Add two positive integers | (5, 3) | 8 | EP |
| ADD-02 | Add a negative and a positive integer | (-5, 32) | 27 | EP |
| ADD-03 | Add a positive and a negative integer | (50, -32) | 18 | EP |
| ADD-04 | Add two negative integers | (-5, -23) | -28 | EP |
| ADD-05 | Add a decimal and a positive integer | (10.5, 3) | 13.5 | EP |
| ADD-06 | Add a positive integer and a decimal | (10, 3.90) | 13.90 | EP |
| ADD-07 | Add two decimal numbers | (10.5, 3.5) | 14.0 | EP |

### 3.2 Subtraction

| Test Case ID | Test Scenario | Test Data (num1, num2) | Expected Result | Technique |
|---|---|---|---|---|
| SUB-01 | Subtract two positive integers | (10, 5) | 5 | EP |
| SUB-02 | Subtract a positive integer from a negative integer | (-10, 5) | -15 | EP |
| SUB-03 | Subtract a negative integer from a positive integer | (10, -5) | 15 | EP |
| SUB-04 | Subtract two negative integers | (-10, -5) | -5 | EP |
| SUB-05 | Subtract a positive integer from a decimal | (10.5, 5) | 5.5 | EP |
| SUB-06 | Subtract a positive integer from a negative decimal | (-10.5, 5) | -15.5 | EP |
| SUB-07 | Subtract a negative decimal from a positive decimal | (10.5, -5.5) | 16.0 | EP |
| SUB-08 | Subtract two negative decimals | (-10.5, -5.5) | -5.0 | EP |

### 3.3 Multiplication

| Test Case ID | Test Scenario | Test Data (num1, num2) | Expected Result | Technique |
|---|---|---|---|---|
| MUL-01 | Multiply two positive integers | (4, 5) | 20 | EP |
| MUL-02 | Multiply a negative and a positive integer | (-4, 5) | -20 | EP |
| MUL-03 | Multiply a positive and a negative integer | (4, -5) | -20 | EP |
| MUL-04 | Multiply two negative integers | (-4, -5) | 20 | EP |
| MUL-05 | Multiply zero by a positive integer | (0, 5) | 0 | BVA |
| MUL-06 | Multiply a positive integer by zero | (4, 0) | 0 | BVA |
| MUL-07 | Multiply a decimal by a positive integer | (1.5, 2) | 3 | EP |
| MUL-08 | Multiply a positive integer by a decimal | (4, 5.5) | 22.0 | EP |
| MUL-09 | Multiply a negative decimal by a positive integer | (-1.5, 2) | -3 | EP |
| MUL-10 | Multiply a positive integer by a negative decimal | (4, -1.5) | -6.0 | EP |
| MUL-11 | Multiply two negative decimals | (-1.5, -1.5) | 2.25 | EP |

### 3.4 Division

| Test Case ID | Test Scenario | Test Data (num1, num2) | Expected Result | Technique |
|---|---|---|---|---|
| DIV-01 | Divide two positive integers | (10, 2) | 5 | EP |
| DIV-02 | Divide a negative integer by a positive integer | (-10, 2) | -5 | EP |
| DIV-03 | Divide a positive integer by a negative integer | (10, -2) | -5 | EP |
| DIV-04 | Divide two negative integers |
