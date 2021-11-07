## What was our plan, how did we proceed?

After thinking about a good project, we remembered that we used to play Minesweeper and thought that we could recreate the game. The first step was to look up how minesweeper exactly works and what the specifications for the different levels are. After exchanging our ideas and brainstorming possible approaches we created some use cases and right after a simple UML that we used as a rough plan to start coding.  

The coding started by creating a grid in the background that contains the field values. These can be either 0 if there is no bomb around that field, the bomb value, or the number of bombs around the field. We then created a display using Java Swing to show the user the field and tried to make it responsive. Over time, we added more and more things to our game, for example, a mechanic that reveals all the bombs around a certain field if there are the same number of bombs around the field as there are marked bombs. 


## Use cases
### Case 1:  
**Left click on a not revealed or blocked field**

The field gets revealed, if there is a bomb is beneath the field the game is over else the field is revealed. If the field has no bombs around, all fields get revealed until there are bombs around the other fields.  

### Case 2: 
**Right click on a not revealed or blocked field**

The Field gets an indication, which stands for a bomb beneath this field.  

### Case 3: 
**Left click on a revealed or blocked field**

The click will be ignored. 

### Case 4:  
**Right clicking on a blocked field**

The flag on the button will be removed.  

### Case 5: 
**Right click on a revealed field**

The click will be ignored. 

### Case 6:  
**Middle click on a not revealed or blocked field**

The click will be ignored. 

### Case 7: 
**Middle click on a revealed field**

If the field has the same number of flags around the field as numbers all fields around this field will be revealed. If a revealed field is a bomb the game is over. If there is a field around this field, which has no bomb around this field all fields around the empty field get revealed.  

### Case 8:
**Middle click on a blocked field**

The click will be ignored. 


## Design choice
We chose our color design to resemble minesweeper on [google] (https://www.google.com/search?q=minesweeper&ie=UTF-8&oe=UTF-8), but we changed the font to match our game.
