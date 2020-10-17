## jimiFlows

## Hot Keys
- "Control + S" - Saves within object editor
- "c" - Holding c while an object is selected and you click another will link them
- "del" - Pressing the delete key on a selected object or link will delete it
- "esc" - Closes a object properties window
- "Control + `" - Switches between the current and last opened tab

### Conducts
Conducts can be created within the Object Editor", click conduct within the table and then create object at the top of the page.

Make sure a conduct is given a name is enabled - "control + s" to save the page

You will need to refresh jimi for the new conduct to appear in the navigation bar

When you open a conduct there is a "+" in the top right hand corner that can be used to create new and/or insert existing objects. To insert existing objects search for one then double click it.

### Triggers
Triggers are objects that start a jimiFlow, they return a list of dictionaries that are then looped over any connecting objects.

### Actions
Actions needs to be connected from one another or from a trigger.

To connect to an action select the starting object e.g. a trigger, then hold the "c" key while clicking on the object you want to connect to.

Double clicking on an object or link will open the options menu whereby you can define properties.

Logic links support True, False, Return code and/or logic. To use a return code or true/false just then them and press save. To use logic just type the logic string starting with if just as you would for another logic object as shown below. 

## Logic
All action objects within jimiflows support logic that is evaluated before an action is executed.

![Screenshot](https://github.com/z1pti3/jimi/blob/v1.1/examples/screenshots/screenshot5.png)

The following example checks if the event dictionary set by the trigger has an ip key and it is equal to 127.0.0.1

`if data[event][ip] == "127.0.0.1"`

Logic supports standard python symbols !=, >, <, ==, (, ), and, or

Logic can reference any part of the data dictionary passed along the jimiflow

Jimi functions can also be used e.g. `if lower(data[event][ip]) == "127.0.0.1"`

Jimi preforms automatic type casting on variables before he attempts to use them e.g. "1" as a string will be converted automatically to an int 

## Variables 
Every object within a jimiFlow permits variable setting after it has run. 

![Screenshot](https://github.com/z1pti3/jimi/blob/v1.1/examples/screenshots/screenshot4.png)

The following example will set a variable called ip to the current value of the dictionary data[event][ip] set by the trigger starting the jimiflow

`{"ip":{"value":"%%data[event][ip]%%"}}`

Variables support str, int, float, list, dict but must follow the standard setting format `{ "<VARName>" : { "value" : <VARVALUE> }`

Set variables are only persistent for a given flow and can be accessed within `data[var][<VARName>]`