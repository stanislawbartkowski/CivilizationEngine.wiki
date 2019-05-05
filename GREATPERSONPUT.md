# Action
Put a great person on the board
# Format
> executeCommand(token,"HARVESTRESOURCE",row,col,{ row : \<number\>, col : \<number\> } )
# Parameters
* row,col : city where city action is to be executed
* (param) row,col : square where resource is to be harvested
# Usage example
> executeCommand(token,"HARVESTRESOURCE",1,2,{ "row" : 2, "col" : 2})<br>

A resource is harvested in square (2,2). The city action is executed in city (1,2).
# Itemize
List of pairs: city and square to be harvested. 
[ { p : { row, col}, param : { row, col}} , .... ]
```JSON
[{'p': {'row': 2, 'col': 2}, 'param': {'row': 1, 'col': 2}}, {'p': {'row': 2, 'col': 2}, 'param': {'row': 2, 'col': 1}}]
```