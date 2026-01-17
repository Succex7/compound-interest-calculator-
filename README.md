# Compound Interest Calculator in C

A simple **Compound Interest Calculator** built in **C** to compute the total amount after applying compound interest over a specified number of years. This project demonstrates user input handling, mathematical computations, and the use of the `math.h` library.

## Features

- Accepts principal amount, interest rate, number of years, and times interest is compounded per year.
- Calculates total amount using the **compound interest formula:** A = P * (1 + r/n)^(n*t)
Where:  
- `A` = Total amount after interest  
- `P` = Principal amount  
- `r` = Annual interest rate (decimal)  
- `n` = Number of times interest is compounded per year  
- `t` = Number of years

- Displays the result with 2 decimal precision.

## How to Use

1. Clone this repository:
git clone https://github.com/succex7/compound-interest-calculator-.git

2. Compile the C program:
gcc main.c - lm

3. Run the program:
main.exe

4. Follow the on-screen prompts to enter values

## Example

Enter the principal (P): 1000
Enter the interest rate % (r): 5
Enter the number of years (T): 3
Enter number of times compounded per year (n): 4
After 3 years, the total will be $1161.62

## Tech Stack

**Language:** C

**Library:** math.h for pow() function

**License:** This project is open source and available under the MIT License.