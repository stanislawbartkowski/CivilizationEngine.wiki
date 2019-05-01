# Action
Spend trade to increase the city production
# Format
> executeCommand(token,"SPENDTRADE",row,col, \<number\>})<br>

# Parameters:
 * row,col : a city where the production is to be boosted
 * param : the number of production to increase, the trade is deducted automatically


# Usage example:
> executeCommand("SPENDTRADE",2,2,3)

Production in the city (2,2) is increased by 3. The appropriate trade, 3*3 = 9, is deducted.

# Itemize

Returns a list of cities where production can be increased. Cities where city action has been executed already, are not included.<br>
Example<br>
```
[
  {'p': {'row': 2, 'col': 2}}, 
  {'p': {'row': 5, 'col': 4}}
]
```