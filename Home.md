Welcome to the StackParse wiki!

This is the wiki page for group project #2 of Introduction to Data Structures with Java. This project was a collaboration between Sam Atienza, Ryan Schoonover, and Seth Wolf.

This program works by running off of a text file titled "expression.txt". The program then proceeds through a few steps to solve any expression(s):

1. The program adds spaces if necessary
2. The program converts the expression from infix to postfix
3. The program evaluates the postfix expression and prints the result to the console.

This program consists of 5 classes:
1. Main - Holds main method
2. InfixToPostFix - Holds infixToPostfix method, converts method from infix to postfix through use of StackedArrayList
3. PostFixEvaluation - Holds postfixEval method, solves the postfix expression created in the InfixToPostFix class and prints result to console
4. Precedence - Establishes order of precedence for our program:
          7. ^
          6. *, /, %
          5. +, -
          4. >, >=, <, <=
          3. ==, !=
          2. &&
          1. ||
5. StackedArrayList - Holds peek, pop, push, size, and empty methods

This project repository contains all code used in the creation of this project. All code is held in the folder titled "Project 2" for easy downloadable access. The test file used to test the program is also in this folder. Finally, the Project Report is available for download at the top, not nested in the Project_2 folder. The Project Report contains extensive information including a UML diagram of our project, multiple test cases to ensure proper working condition, a short summary of our system design, and possible future improvements for this program.