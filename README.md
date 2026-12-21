# VLSI Task 01 - Specify Logic

## Objective
To specify and verify the logic of a digital controller.

## Tool Used
Microsoft Excel

## Logic Expression
Y = NOT(Reset) AND Enable AND Input A AND Input B

## Procedure
1. Used the original practice dataset.
2. Calculated the truth table using Excel formulas.
3. Compared expected and observed outputs.
4. Performed three individual validation tests.

## Results
- Truth table: 16/16 passed.
- Normal input: PASS.
- Missing input: PASS.
- Constraint violation: PASS.

## Assumptions
Combinational logic, active-high reset and binary inputs. Missing and invalid input handling are assumed. Additional test inputs are synthetic.

## Limitations
Hardware timing and HDL simulation were not tested. Validation conditions were checked individually.

## AI Assistance
ChatGPT provided guidance, formulas and documentation assistance. I performed the calculations and verification in Excel.

## Conclusion
All 16 calculated outputs matched the expected outputs.
