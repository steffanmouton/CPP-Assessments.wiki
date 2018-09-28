# Civil War Simulator Documentation

Steffan Mouton

s188045

IntroCPP Assessment

## Requirements Documentation

- Description of Problem
  - Name: Civil War Simulator
  - Problem Statement: Create a program that utilizes stack classes to simulate two teams fighting against each other.
  - Problem Specification: Create a simulator that fights the two sides of Marvel's Civil War. Must use a simulated stack implementation, holding Team1, Team2, Winners, and Losers.
  Must contain the following Classes: Stack, Hero, Game. As per Mr. Matthew, I was to push my Heros onto their original team stacks, then have the top of each stack fight each other.
  The winner and loser, as determined by remaining hp, are to be returned via a new DTO called Resolution. The winner is then pushed onto the Winner Stack, and the loser pushed onto the Loser stack. Then, the top of
  the Team stacks are popped off, allowing the next heros to be on top of the stack and the cycle continues until all heros have fought. After all combat is completed, the Winners and Losers are then printed to console from their stacks, displaying their name and HP.

- Input Information
  - N/A
- Output Information
  - Simulator runs all at once. Will print to console results of each battle, including winner and loser, and their remaining hp.

- User Interface Information
  - Description: The user does not interact with the program, except to launch it and close it.

## Design Documentation

- System Architecture Description
  - [Click here to view PDF of Architecture](https://drive.google.com/file/d/1ucHW4sUaIahvpzIl0J-Dh99hu6Z5PdED/view?usp=sharing)
- Information about the objects
  - *Class Information*
    - Name: Hero
      - Description: Contains data for each "Hero" fighter in our simulation
      - Base Class: NA
      - Class Attributes
        - Name: mHealth
          - Description: The current HP of the fighter
          - Type: int
          - Range of Acceptable Values: All int values
        - Name: mPower
          - Description: The randomly generated value for damage a hero can deal to another
          - Type: int
          - Range of Acceptable Values: All int values
        - Name: mName
          - Description: The name of the Hero
          - Type: string
          - Range of Acceptable Values: Characters in a string
      - Class Operations
        - Prototype: Hero(); AND Hero(std::string);
          - Description: Default constructor and constructor that takes in a name
          - Pre-Conditions: New instance of Hero is being generated
          - Post-Conditions: New hero has hp of 100, randomly generated power value, and a Name
          - Visibility: Public
        - Prototype: std::string Info();
          - Description: Prints out the name and HP of the hero calling the function
          - Pre-Conditions: Hero exists and is calling function
          - Post-Conditions: Print to console Hero's current Name and HP
          - Visibility: Public
        - Prototype: void Fight(Hero& hero);
          - Description: Makes one hero Fight another hero and call the TakeDamage function
          - Pre-Conditions: Two heros exist and are called together in a Battle function
          - Post-Conditions: Each hero deals damage to the other
          - Visibility: Public
        - Prototype: void TakeDamage(int power);
          - Description: Makes one hero decrement their own hp by the inputted power value
          - Pre-Conditions: Two heros exist and are called together in a Battle function and the Fight function
          - Post-Conditions: Hero hp is decremented by power value
          - Visibility: Public
        - Prototype: Hero operator = (const Hero& rhs); AND bool operator > (const Hero& rhs); AND bool operator < (const Hero& rhs);
          - Description: Operator Overloading, to ensure transfer of data when assigning one hero to another and for comparing HP values in a Battle
          - Pre-Conditions: Two heros exist and are being assigned or compared
          - Post-Conditions: All data is transferred or hp is compared, determining winner
          - Visibility: Public
    - Name: Stack
      - Description: Simulates a stack to hold the fighters in starting teams and their winner/loser groups
      - Base Class: NA
      - Class Attributes
        - Name: mData[20];
          - Description: Stack Array that holds Heros
          - Type: Hero*
          - Range of Acceptable Values: Any Hero
        - Name: mCount
          - Description: To keep track of the current place in the array
          - Type: int
          - Range of Acceptable Values: All int values 0 to 20
      - Class Operations
        - Prototype: Stack()
          - Description: Default constructor to set mCount to 0
          - Pre-Conditions: New instance of Stack is being created
          - Post-Conditions: New Stack is created, with mCount set to 0
          - Visibility: Public
        - Prototype: bool Pop();
          - Description: Removes the current top of the Stack and decrements mCount
          - Pre-Conditions: Stack exists and is calling function
          - Post-Conditions: Remove the Hero at the top of the stack, decrement mCount
          - Visibility: Public
        - Prototype: bool Push(Hero* h);
          - Description: Pushes a target Hero to the top of the Stack calling this function 
          - Pre-Conditions: A Hero and a Stack exist
          - Post-Conditions: Targetted hero is on top of the stack
          - Visibility: Public
    - Name: Game
      - Description: Simulates a stack to hold the fighters in starting teams and their winner/loser groups
      - Base Class: NA
      - Class Attributes
        - Name: Resolution
          - Description: Struct to hold the return of the Battle function, which is a winner and a loser
          - Type: Resolution
      - Class Operations
        - Prototype: Resolution* Battle(Hero& h1, Hero& h2);
          - Description: Puts two heros into an arena and makes them fight, returning a winner and loser determined by comparing HP
          - Pre-Conditions: Two Heroes exist
          - Post-Conditions:  New Resolution is created, storing winner and loser
          - Visibility: Public
