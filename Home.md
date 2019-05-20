# Welcome to the CS664- Artificial Intelligence - Project 1.


## Project Summary 
This project aims to simulate a game of Connect4 using the minmax algorithm. The game is played between the user and the AI with the user going first. All the rules of the game are followed during the process (A, Ibsen, & Zhang, 2003). The purpose of the agent is to defend the player’s and to avoid losing the game. In order to check for the winning move, the agent must check diagonally, vertically and horizontally to see if the player has a possibility of having 4 disks in row, if so the agent must place a disk and stop the player form winning. 
It was an interesting learning experience as I chose to refer to a lot of the projects which were available while trying to come up with my own approach and using simple algorithm to find the winning moves. Although, there were some limitations of this approach (as discussed later), I do feel it helped maximize my learning from this project. 


## Requirements:
Dn - Definite Requirements, Nn - Nice to do
Definite to do: <br>
D1. The game will be played in a grid of 7X6 <br>
D2. 42 disks, 21 for each player <br>
D3. Alternate turns for each player <br>
D4. The player makes a move by dropping a disk in a column <br>
D5. The newly dropped disk should occupy the lowest unoccupied square <br>
D6. Players cannot drop a disk in a column that is already full <br>
D7. The first player to have 4 disks in a row (horizontally, vertically or horizontally) wins the game<br>
D8. Command input <br>
D9. AI vs AI <br>
D10. Search agent based on MinMax algorithm <br><br>

Nice to do:<br>
N1. User against AI <br>
N2. Starting move is made by the user <br>
N3. Clicks as input <br>
N4. Problem based agent based on the Greedy Algorithm <br>

## Design and Theory
Connect 4 is a two-player game. The game is played on a rectangular board of 7 columns with 6 squares each. Each player starts with 21 pieces each. Any player can start the game (MIT, 2010). Each player takes turn by dropping a disk into a column. The first player to get 4 pieces in a row, horizontally, vertically or diagonally wins the game. If all the disks are played and nobody gets 4 disks in a row, the game ends in a draw. (MIT, 2010)<br>

### Game Design

To address each square in the board, we will label each square as the shown in the figure below. 

a6	b6	c6	d6	e6	f6	g6
a5	b5	c5	d5	e5	f5	g5
a4	b4	c4	d4	e4	f4	g4
a3	b3	c3	d3	e3	f3	g3
a2	b2	c2	d2	e2	f2	g2
a1	b1	c1	d1	e1	f1	g1
 Fig1.1 Labeling of the board 

For the ease of the programming, we will denote the moves made by the players as R and Y respectively. Each square in the board can either be empty, occupied by R or Y. (MIT, 2010) The figure below shows a winning scenario where R wins the game
						
						
						R
					R	Y
			R	R	Y	Y
			R	Y	Y	R
Fig1.2 A game scenario where R wins



