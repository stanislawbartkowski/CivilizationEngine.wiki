# Action
Discard one culture card because the hand is at capacity
# Format
> executeCommand(token,"DISCARDCARD",-1,-1,[{"row":row,"col":col}])

# Parameters:
* list, additional parameter: list of supporting scouts. If no scout is supporting, an empty list should be passed.

# Itemize

Return list of cities accompanied by a list of scout ready to send the culture to the city.

Example
```
[{"p":{"row":1,"col":1},"list":[]}]
```
City (1,1) can devout itself to culture. No scout can support.