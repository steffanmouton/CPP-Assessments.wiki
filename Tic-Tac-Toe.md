# Tic Tac Toe Documentation

Steffan Mouton -
s188045,
IntroCPP Assessment,
Tic Tac Toe

## Requirements Documentation

- Description of Problem
  - Name: Tic Tac Toe
  - Problem Statement: Create a program that allows two players on the same computer to play a game of Tic Tac Toe
  - Problem Specification: Two players alternate placing tokens on a 3 by 3 grid. The first player to get three of their respective tokens in a row wins. Player cannot place tokens on occupied sections of the grid. A player cannot place more than one token on their turn. A victory condition is met when a player has placed three of their tokens in a row horizontally, vertically, or diagonally. If all sections of the grid are filled and no player has met a victory condition the game ends in a draw.
    Program will finish when app is forced to quit, a player has won, or the draw condition is met.
    Must use variables, conditionals, loops, and arrays.

- Input Information
  - N/A
- Output Information
  - Computer prints current state of board and the current instructions on how to play. Will also print the victor when there is a winner.

- User Interface Information
  - Description: All interface occurs in the console. The first player is given instructions.
    First Player is ‘X’ and inputs a value 0-2 to determine the row and then another value 0-2 to determine the column. Their token is placed in the chosen location. Instructions are then printed for Second Player ‘O’, along with the current state of the board.
    Final output is of the winner’s token.

## Design Documentation

- System Architecture Description:
    All functionality occurs in the main function.
- Information about the objects
- Class Information
  - N/A