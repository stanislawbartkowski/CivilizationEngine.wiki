# Action
Spend trade to increase the city production
# Format
> executeCommand(token,"SPENDTRADE",row,col, \<number\>})<br>

# Parameters:
 * row,col : a city where the production is to be boosted
 * param : the number of trade to spend, the relevant production increase is calculated and increased automatically


# Usage example:
> executeCommand("SPENDTRADE",2,2,3)

3 trade points are to be spent. The production in the city is increased by 1.

# Itemize

Returns a list of cities where production can be increased. Cities where city action has been executed already, are not included.<br>
Example<br>
```
[
  {'p': {'row': 2, 'col': 2}}, 
  {'p': {'row': 5, 'col': 4}}
]
```