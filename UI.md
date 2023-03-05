# Index
* [Workflow of the game menus and screens](https://github.com/GoForce-Games/Projecte-1/wiki/UI#workflow-of-the-game-menus-and-screens)
* [UI Analysis](https://github.com/GoForce-Games/Projecte-1/wiki/UI#ui-analysis)

***
# Workflow of the game menus and screens

When entering the game, you will encounter a screen showing an animation in the background and the title of the game above it, while a text asking you to insert a coin pops up and down. The next screen shows a flat background with a text popping up and down asking P1 (player 1) to press start, after P1 presses start, the text will change and asks if there is a P2 (Player 2), to press start. If player 2 presses start or 30 seconds pass, the next screen will show. This screen shows the name of the opponent and the strength of the character. After this one, you will enter the game, you will see 2 screens, each one having their own field, showing the score, firepower and the next bombermans the player will get. The player can interact with the current falling bombermans. When one of the 2 players loses, a text will appear in the fields indicating the winner and loser. Shortly after a countdown from 10 with a text above it that says: "Continue?" will appear, and after this, the words Game Over will appear on top of a battered bomberman. Once this screen goes down, it will show again the second one, making a loop of playing, finishing and repeating. If the player wins, instead of taking him back to the start of the level, it would advance to the next stage (only if it's level mode, not versus).

### Visual Workflow
![](https://github.com/GoForce-Games/Projecte-1/blob/webpage/ui/Workflow%20Panic%20Bomber.png)
Visual representation of the screen workflow

***
# UI Analysis

### The UI of Bomberman: Panic Bomber is split in two equal halfs, but not mirrored, each one corresponds a player or an AI if there is no player 2. The HUD has 4 elements:
* **Field**: Where the players can interact with their Bombermans, it changes it's background image throughout the match.
* **Score**: Keeps track of the player's score.
* **Bombermans in queue**: Shows the next set of Bombermans the player will get.
* **Fire Power**: Shows the firepower, this affects the explosions and can even reach a point where it affects entire columns.

The UI also includes a flat background.

![](https://github.com/GoForce-Games/Projecte-1/blob/webpage/ui/Play%20screen%20Bomberman%20Panic%20Bomber.png)
Image of the UI in a match




