# Numerical Methods in Python

This repository contains beginner-friendly Python implementations of numerical methods using Jupyter Notebook. The notebooks focus on numerical integration, Monte Carlo simulation, and comparison of approximation methods.

## Topics

- Monte carlo simulation for pi
- Numerical integration
- Composite Midpoint Rule
- Composite Trapezoidal Rule
- Composite Simpson's Rule
- Function Approximation Examples using sin(x) and e^x
- counterexamples in Numerical Approximation

## Tools

- Python
- NumPy
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

## Description

The goal of this project is to practice implementing numerical methods in Python and to understand how different approximation techniques perform. The notebooks include code examples, numerical results, and visualizations to support learning.

## Files

- numerical integration.ipynb

This notebook introduces basic numerical integration methods and provides examples of how to approximate definite integrals using Python.

- composite integral-1.ipynb

This notebook implements and compares several composite numerical integration methods, including the composite midpoint rule, composite trapezoidal rule, and composite Simpson's rule. It also compares numerical approximations with exact integral values.

- sin(x) and e^x .ipynb

This notebook applies numerical methods to functions such as ( \sin(x) ) and ( e^x ), showing how approximation accuracy changes for different types of functions.

- counterexample.ipynb

This notebook explores counterexamples in numerical integration and approximation. It is used to demonstrate cases where different numerical methods may behave differently depending on the function being integrated.

- MC_for_pi.ipynb

This notebook uses Monte Carlo simulation to estimate the value of ( \pi ). Random points are generated inside a square, and the ratio of points inside the unit circle is used to approximate ( \pi ).s

## Key Ideas

Numerical integration methods approximate definite integrals when exact analytical solutions are difficult or inconvenient to compute. Composite rules divide an interval into smaller subintervals to improve accuracy. Monte Carlo simulation uses randomness to estimate quantities such as pi .


## Future Improvements
- Add more visualizations comparing numerical errors.

- Add convergence plots for different values of ( n ).

- Include more test functions.

- Organize notebooks by topic.

- Add explanations of the mathematical formulas used in each method.
