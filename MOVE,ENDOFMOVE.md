# Action
This action continues movement started by last STARTOFMOVE or terminates the move.
# Format
> executeCommand(token,"MOVE",row,col,null)<br>
> executeCommand(token,"ENDOFMOVE",-1,-1,null)<br>
# Parameters
* row,col : target square to move, adjacent to the previous square
# Usage example
> executeCommand(token,"MOVE",2,3,null)<br>
# Itemize
Only for MOVE.<br>
{ p: {row:\<number\>,col:\<number\>}, moves[{row:\<number\>,col:\<number\> ...]}
* p : current square
* moves : list of possible target squares<br>

Examples:<br>
```JSON
{ p : {row : 2,col : 1}, moves : [{ row : 2, col : 2}, {row : 2,col: 0}]}
```
