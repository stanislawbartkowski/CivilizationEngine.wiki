# Action
Devout city to culture. City can be helped by scout standing on the squAre having culture resource token.
# Format
> executeCommand(token,"DEVOUTTOCULTURE",row,col,[{"row":row,"col":col}])

# Parameters:
* row,col : city to be devoted to culture
* list, additional parameter: list of supporting scouts. If no scout is supporting, an empty list should be passed.

# Itemize

Return list of cities accompanied by a list of scout ready to send the culture to the city.

Example
```
[{"p":{"row":1,"col":1},"list":[]}]
```
City (1,1) can devout itself to culture. No scout can support.