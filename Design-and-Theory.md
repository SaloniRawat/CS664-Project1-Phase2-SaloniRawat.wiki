Connect 4 is a two-player game. The game is played on a rectangular board of 7 columns with 6 squares each. Each player starts with 21 pieces each. Any player can start the game (MIT, 2010). Each player takes turn by dropping a disk into a column. The first player to get 4 pieces in a row, horizontally, vertically or diagonally wins the game. If all the disks are played and nobody gets 4 disks in a row, the game ends in a draw. (MIT, 2010) <br>

## Game Design
To address each square in the board, we will label each square as the shown in the figure below. 
```
a6	b6	c6	d6	e6	f6	g6
a5	b5	c5	d5	e5	f5	g5
a4	b4	c4	d4	e4	f4	g4
a3	b3	c3	d3	e3	f3	g3
a2	b2	c2	d2	e2	f2	g2
a1	b1	c1	d1	e1	f1	g1
```
_**Fig1.1:** Labeling of the board_ <br>
For the ease of the programming, we will denote the moves made by the players as R and Y respectively. Each square in the board can either be empty, occupied by R or Y. (MIT, 2010) The figure below shows a winning scenario where R wins the game
```
_	_	_	_	_	_	_
_	_	_	_	_	_	_
_	_	_	_	_	_	R
_	_	_	_	_	R	Y
_	_	_	R	R	Y	Y
_	_	_	R	Y	Y	R
```
_**Fig1.2:** A game scenario where R wins_ <br>

# Agent
In order to develop effective agents, we will first need to define the task environment (Russell & Norvig, 2010). The table below describes the tasks environment for the game using the PEAS (Performance, Environment, Actuators and Sensors) description. The environment properties are also defined below to have a clearer understanding of the environment.

## PEAS

Agent Type	Performance Measure	Environment	Actuators	Sensors
Connect 4	1.	Put 4 pieces in a row (either vertically, horizontally or diagonally)
2.	Prevent opponent from doing so	1.	7 X 6 Board
2.	21 Red Pieces
3.	21 Yellow	Make a move	Command Entry


## Environment Properties:
1.	**Fully observable** vs Partially observable <br>
	_The command entry will give access to the state of the entire board_
2.	Single agent vs **Multi-agent** <br>
	_Since it is a 2-player game, there are 2 agents playing against each other whether it be AI vs AI or AI vs Player_
3.	**Deterministic** vs Stochastic <br>
	_Connect 4 is a game. The opponent’s moves are unknown. However, if we know the current state and the action of the agent, we can determine the next state of the board_
4.	Episodic vs **Sequential** <br>
	_It is sequential since each move dictates the next move that needs to be made in order to win the game._
5.	**Static** vs Dynamic <br>
	_It is static since the board doesn’t change unless a move is made_
6.	**Discrete** vs Continuous <br>
	_It is discrete as the state only changes after each move_
7.	**Known** vs Unknown <br>
	_All rules and moves are known_

## Problem Solving Agent
We can also define the game as a problem using the following components (Russell & Norvig, 2010): <br>
•	**States**: Location of each of the 42 pieces and empty squares in the board is included in the state. <br>
•	**Initial State**: The board is empty, all squares are empty and all 42 pieces are available to play <br>
•	**Action**: Drop a piece down a column <br>
•	**Transition Model**: <br>
o	Returns the board with the piece added after a move is made <br>
o	No change in State if an illegal move is made <br>
•	**Goal Test**: There are 4 pieces in a row either vertically, horizontally or diagonally <br>
•	**Path Cost**: Each move is 1 change in the board, so the path cost is 1. <br>
Based on these parameters we can find a solution which will lead from initial state to the goal stage. The aim of the game is to get to the goal state before the other player, so the best solution will the one with the lowest path cost. (Russell & Norvig, 2010) <br>
_For the purpose of this project, we will implement the Greedy algorithm._ 

## Search Agent 
Since Connect 4 is a 2 player game, we can use the MinMax algorithm, where Min represents one player and Max another. There are 42 squares that can be occupied by either R or Y. It is not possible to analyses all possible scenarios (MIT, 2010). So, to effectively search through, we will use the following heuristic evaluation function. <br>
Much like the utility function, a win will evaluate higher than a draw, which must be evaluated higher than a loss (Saveski, 2009). The agent will check the board and assign values to each available move (Saveski, 2009). If the opponent has 3 pieces in a row, a value of 10 is assigned to the square that would win the game. If the opponent has 2 pieces in a row, then a value of 5 is assigned to the next square. 
An example for a game scenario is discussed later in Appendix A which further explains the logic used to evaluate possible moves. Pseudo code is discussed in section1.4.


## Contrast in Design

Although the initial phase proposed to use the minmax algorithm, but in retrospect, I feel that there is a combination of the both approaches in the project. The minmax is most useful when looking a few steps ahead (Russell & Norvig, 2010) but since the algorithm only check upto the next step, I could have achieved a similar result using the greedy algorithm as well. A major difference between the approaches is the use of heuristic as it does seem to help the effectiveness of the agent. (Suhartono, Wibisono, Elvaretta, & Willy). <br>
As I have played around with the heuristics, I see that the [1,5,10] weightage helped in isolating the winning move. In the greedy algorithm, we may have had to define this in terms of path cost. The game currently also doesn’t look for the most adjacent available square, and can disrupt the game play of the player by placing a disk anywhere in the winning 4 sq combination, which makes winning more complicated for the player. The added weightage assigned to the players also helped narrowing down the winning moves. (Dignum, Westra, van Doesburg, & Harbers, 2009). So, I do agree that minmax was a better choice than greedy algorithm. In order to fully experience the effectiveness of minmax (A, Ibsen, & Zhang, 2003) , it would have been better if I had explored evaluating up to 2 moves or using alpha beta pruning to reduce the processing time. <br>
