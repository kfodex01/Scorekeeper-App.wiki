The goal of the proposed project is create a mobile app, which can be used to keep track of the user’s cash on hand for a board game. This app will only keep track of the user’s cash, and not the cash of other players. To accomplish this goal, the proposed program will need to complete the following objectives:
* Create a screen prompting the user to enter the amount of cash they are starting the game with.
* Create the main screen, which will display the current cash on hand.
* Add two buttons to the main screen.
  * Income
  * Pay Out
* Create a transaction activity.
* Create a SQLite database, which will store the transaction records.
* Allow the user to create a new transaction.
* Create a new menu item, “New Game” which will delete all transactions and send the user to the original “Starting Cash” screen
* Add a scrollable list of transactions to the main screen.
* Allow the user to edit a transaction.
* Allow the user to delete a transaction.

# Starting Cash Screen

This objective will be met once there is a screen, which allows the user to enter the amount of cash they start the game with. This is a simple screen. It will contain a text box for the user to enter their starting amount, along with a button to commit this amount to memory.

# Main Screen

The button on the starting cash screen will navigate the user to the main screen for this app. It is important to remember that the back buttons for both the phone and the app should either be disabled, or provide a popup message saying that all data will be lost. This main screen will only list the value the user entered in the previous screen when this objective is met.

# Transaction Buttons

To change the cash on hand, the user must enter transactions. These transactions are initiated using buttons created for this objective. One button will say “Income,” while the other will say “Pay Out.”

# Transaction Screen

No matter which button is pressed, the user will go to the same activity. The title of the screen will be the same as the button pressed. This screen presents the user with a text box for entering the amount of currency they are adding or subtracting, depending on which button was pressed in the previous screen. There will be a commit button underneath the text box. Pressing this button will send the user to the previous screen. However, no change will result from this action at this time.

# Database

For this objective, the code necessary for the creation of a database for storing the transactions for the app will be written. This database will use SQLite. The programmer will also create the classes needed for displaying the list of transactions and for adding and deleting records in the database.

# New Transaction

For the app to work, the user needs to be able to change their cash on hand. This functionality is the responsibility of the transaction screen. When the user commits the transaction, a new record is added to the database, and the user is sent back to the main screen where they can see the new total.

# New Game

This objective will see the creation of a menu item which will allow the user to start a new game. When the user selects this, a popup confirmation asks the user to confirm the new game. Once a new game is approved by the user, the database is purged and the user is sent back to the starting cash screen.

# Scrollable Transaction List

The main screen needs to display a scrollable list of transactions the user has committed. The list should be in reverse chronological order, with the most recent transaction on top. This list will be below the transaction buttons, and occupy the rest of this screen.

# Edit Transaction

An edit icon will be added to the scrollable transactions. When pressing this icon, the user is sent to the same activity as the new transaction objective did. The difference will be that the title will say “Edit Transaction” and the text box will already be populated with the current data. Once the user hits commit, the transaction will be updated and the user is sent back to the main screen with the corrected transaction and total cash displayed.

**Update:** This objective was changed. Instead of adding an icon for editing, it was decided that it was easier for users to simply click on the transaction to edit it.

# Delete Transaction

The user needs to be able to delete a transaction if needed. To do this, a delete icon will be added to the scrollable list of transactions. When the user presses this icon, a popup message asks the user to commit this action. Once it is approved, the transaction is deleted and the total cash is corrected.

**Update:** This objective was changed. Instead of adding an icon for deleting, it was decided that it was easier to instruct users to simply leave the amount field blank to remove the transaction.