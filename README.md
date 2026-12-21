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
in the following sections.

Questo solver ha due caratteristiche che ne
rendono le prestazioni ottime. La prima è
l'ordinamento delle soluzioni possibili in
base al loro numero, la seconda è l'uso del
bitmasking per rappresentare le soluzioni
stesse. Per meglio spiegare la prima
caratteristica, si vuole far notare che le
celle di un sudoku presentano varie possibilità
che a poco a poco si riducono a una sola
soluzione. Queste possibilità sono però diverse,
infatti in alcune celle sono possibili, per
esempio cinque cifre mentre in altre
solo una o due. L'idea è proprio quella di
partire a risolvere il sudoku dalle celle che
hanno minori possibilità di scelta (quindi da
quelle da una o due nel nostro esempio). La
seconda innovazione è data dal fatto che il
bitmasking permette di salvare tutti i numeri
possibili in una cella con un solo intero.
Ad esempio, se in una cella sono possibili i 
numeri 3 4 5 6 basta memorizzare il solo numero
0001111000 = 120.




## 2 Grid.py

This class stores information about the
input grid. The class is composed by five
methods:
- ```__init__(self) ```:
 is the constructor. It just initializes
the list representing the input grid
- ```update_cell(self,number,row,column) ```:
as its name says this functions update the value
of a single cell by putting number at the
position specified by row and column
- ```get_error_description(self,error_code) ```:
return a string describing error_code
- ```print_grid(self) ```:
print the grid in a human-readable form
- ```load_grid(self) ```:
this method get the input grid from grid.txt
file (see below). First it opens the file,
then it parses every line by removing spaces
and saving digits. In the end it checks for
grid correctness. If a line contains
less than nine characters, it means the line 
has a char which is not a digit. 
If the line has more than nine elements 
it means there are more than nine digits. 
If everything's ok, the input is stored in a 
list representing the input grid.

## 3 Solver.py

This is the core class of this program and it
provides a set of methods needed for solving
the riddle.

- ```__init__(self) ```: just the constructor
- ```is_number_in_row(self, number, row_index) ```:
this function checks whether number is in row
specified by row_index
- ```is_number_in_column(self, number, column_index) ```:
just like the above function but this time the check
is performed on the column
- ```is_number_in_subgrid(self,number,row,column) ```:
like previous functions, this method find the subgrid
containing the cell specified by row and column parameters.
When it finds this subgrid, it checks if the number is already
present.
- ```solve(self) ```:
This is the method solving sudoku. It starts by
loading input from text file and checking input 
correctness. If everything's ok, a timer is 
started. After that, fill_guest_list method is 
called to find all possible correct numbers. 
The list of solutions is ordered from the 
smallest set of possibilities to the largest 
and the backtracking_solver method is called. 
In the end, solved grid is shown to user and the
timer is stopped. Time taken for finding a 
solution is then displayed.
- ```check_input_grid(self) ```:
This method checks if input grid is correct by
searching for repeated numbers in row, column
or subgrid. If it finds repetitions than it
exits with error. Moreover, this method checks
if given constraints are at least 17 or the
solution is not unique.
- ```fill_guess_list(self) ```:
This method finds all possible solutions. It
just iterates over the grid trying every number
and checks if this number is valid. If this is
the case than it stores the guess using
bitmasking, the row, the column and the number of
possible guesses in a tuple. The tuple is saved
in a list.
- ```backtracking_solver(self) ```:
This method is the solver. The first operation
is to initialize the guess and the list 
keeping track of previous guesses.
The second step is to iterate over tuples
saved in guess_list and extract mask, row and
column information. A correct guess is found
by using the mask and all checks are performed.
If the guess is valid both input_sudoku 
and last_number_list are updated. If the guess
is not valid the research proceeds. If no valid
guess is found it means that an error was made
so we have to go back to correct.
- ```get_error_description(self, error)```:
Just like the one in Grid.py, this method
puts error parameter in a human-readable form

## 4 Main.py

This file is the program entry point.
There is very little to say abot it, it just
prints software version on screen, then it 
creates an instance of Solver class and runs it.
The function called in the if statement is 
useful for understanding what's going on 
in case of any kind of errors.

## 5 Error.py
This file just stores error constants

## 6 grid.txt
This is the input file. Grid rows are written
without spaces and using 0 to identify empty
cells.