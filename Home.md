# Welcome to the TicTacToe_Game wiki!
## # Rules

There is 9 cases where the players can play at their turn with their own color (green or red). When a player aligns 3 cell (diagonals included), he wins the game, and has +1 point in his score.

## # Functions

* In the menu, the players can choose their name, play/continue a game or exit the application (with an alert message to confirm).

* The players can play a party, reset the current game if there is no winner, and go back to the first menu (whitout losing their score).

* When a player wins, an alert party announcing the winner appears and can be closed to continue playing.

## # Explanation of the code

Most of the methods and code in general are commented in the code.

### TicTacToeGame.java

There is a first part with the different methods created to change the player, set the color of the clicked cess (red or green).

Then, there is a part where the game is initialized and all the parts of the GUI are created (panels, buttons, labels...), with the different methods associated with the click on each button.

### Player.java

This Player class has 2 constructors (with or whitout parameters), the 2 attributes playerName (String) and playerScore (Score) and their getters/setters, and a method that add one point to the score the current Player.

### Score.java

This Score class has 2 constructors (with or whitout parameters), the attribute scoreValue (int) and its getters/setters.
 
## # Users

As it's a really easy game to understand, this application is for everybody. I used many colors to make it more attractive, as it is a game.

## # Screenshots of the game

![](https://image.noelshack.com/fichiers/2017/49/3/1512590370-screenshotmenutictactoe.png)
This is the main menu where you can create names and start the game.

![](https://image.noelshack.com/fichiers/2017/49/3/1512590603-screenshotgametictactoe.png)
This is the basic game view, with scores, names, and the cells with their colors.




