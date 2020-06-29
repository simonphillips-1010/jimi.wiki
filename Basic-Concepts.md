## jimiFlows
### Conducts

### Triggers

### Actions

## Logic
All action objects within jimiflows support logic that is evaluated before an action is executed.

The following example checks if the event dictionary set by the trigger has an ip key and it is equal to 127.0.0.1

`if data[event][ip] == "127.0.0.1"`

Logic supports standard python symbols !=, >, <, ==, (, ), and, or

Logic can reference any part of the data dictionary passed along the jimiflow

Jimi functions can also be used e.g. `if lower(data[event][ip]) == "127.0.0.1"`

Jimi preforms automatic type casting on variables before he attempts to use them e.g. "1" as a string will be converted automatically to an int 

## Variables 
Every object within a jimiFlow permits variable setting after it has run. 

The following example will set a variable called ip to the current value of the dictionary data[event][ip] set by the trigger starting the jimiflow

`{"ip":{"value":"%%data[event][ip]%%"}}`

Variables support str, int, float, list, dict but must follow the standard setting format `{ "<VARName>" : { "value" : <VARVALUE> }`

Set variables are only persistent for a given flow and can be accessed within `data[var][<VARName>]`