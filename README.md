# The-Board-Game-Designer
The Scenario:
You are programming a brand-new digital board game. Before you can put pieces on the board, you need to actually draw the board on the screen using text.

The game board is a 5x5 grid of alternating squares.

"Light" squares are represented by the letter X.

"Dark" squares are represented by the letter O.

The Goal:
You need to write a C++ program that prints exactly this pattern to the screen:
X O X O X
O X O X O
X O X O X
O X O X O
X O X O X

Solution:

#include <iostream>
using namespace std;
int main()
{
	int j = 1;
	for (int i = 0; i < 5; i++)
	{
		for ( j = j + i; j < 6 + i ; j++)
		{
		
			if (j % 2 == 0)
				cout << "O ";
			else
			{
				cout << "X ";
			}
				
		}
		cout << endl;
		j = 1;
	}
	return 0;
}
