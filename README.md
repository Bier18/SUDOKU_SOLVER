# SUDOKU SOLVER

## 1 Overview
A backtracking based sudoku solver in Python
composed by:
1) Main.py ( program entry point);
2) Grid.py ( class managing the input grid)
3) Solver.py ( class managing the solver 
algorithm)
4) Error.py ( file with error codes )
5) grid.txt ( input file )

All the previous files are better explained
in the following sections

## 2 Grid.py

This class stores information about the
input grid. The class is composed by five
methods:
- ```__init__(self) ```:
 is the constructor. It just initializes
the list representing the input grid
- ```update_cell(number,row,column) ```:
as its name says this functions update the value
of a single cell by putting number at the
position specified by row and column
- ```get_error_description(error_code) ```:
- ```print_grid() ```:
- ```load_grid() ```:

## 4 Main.py

This file is the program entry point.
There is very little to say abot it, it just
prints software version on screen, then it 
creates an instance of Solver class and runs it.
The function called in the if statement is 
useful for understanding what's going on 
in case of any kind of errors.