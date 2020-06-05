Hello! This is the guide on how to make your own Can You Escape game.
If you don't know what a CYE game is, the basic principle is you have to escape from a room by solving puzzles.

Here are the different tools and actions that you can use in the editor.

# Tools
## Edit (Pencil icon)
Click and drag to draw boxes.
Click on a box to open the config panel.

## Delete (Trash can icon)
Click on a box to delete it.

# Actions
## Preview (Eye icon)
Preview the game.
Press CMD+S (CTRL+S on Windows)

## Image (Image icon)
When clicked, a dialogue box will appear.
Paste in a image URL to set the image of the room.

## Room Menu (Menu icon)
Opens a room menu, from which you can create and select rooms.
You can also open the room settings panel, to edit the room name or delete the whole room.

The base of your game are the rooms.
A room is one view with any number of boxes.

A box is a area that you can interact with.
In the config panel, you change a box's...
* Type - What to do when you click on it in preview mode.
* Name - What to call the box.

The types of boxes are as follows:

## Move
Moves the player to another room.
If you want, you can set a condition, which means the player must have an item or complete a task before they can move to the set room. (It defaults to none.)
If the condition is set to item, type the name of the item in the first input, and the dialogue to display if you can't move in the second.

## Dialogue
Display text on the screen.

## Item
An item is something you can pick up.
The name of the box is also the name of the item.
If you put "-T" after the room name, when you pick up the item it will move to that room, making the illusion that you have taken the item.

The custom option is not yet implemented.