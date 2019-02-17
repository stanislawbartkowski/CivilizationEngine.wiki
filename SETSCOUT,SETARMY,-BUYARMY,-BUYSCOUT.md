# Action
Deploy army or scout. 
* SETARMY and SETSCOUT: are possible only at the beginning of the game. Deploy army or scout for free.
* BUYARMY and BUYSCOUT : purchase figure
# Format
> executeCommand(token,"SETARMY",row,col,{"row":row,"col":col})
> executeCommand(token,"SETSCOUT",row,col,{"row":row,"col":col})
> executeCommand(token,"BUYARMY",row,col,{"row":row,"col":col})
> executeCommand(token,"BUYSCOUT",row,col,{"row":row,"col":col})
# Parameters
 * row,col : city or capital where figure is deployed or built
 * { row,col } : square adjacent to the city where figure is positioned
# Itemize
List of positions where army or scout canbe deployed. <p>
A single element in the table has the format:<p>
{
  'p' : {'row' : row, 'col' : col } ,
  'param' : {'row' : row, 'col' : col }
}
* 'p' : city or capital where figure can be deployed
* 'param' : square adjacent to the city where figure can be positioned<p>

If there is more then one square next to the city then element in the table is replicated.<p>
Example:<p>
```JSON
[{'p': {'row': 2, 'col': 1}, 'param': {'row': 1, 'col': 0}},
 {'p': {'row': 2, 'col': 1}, 'param': {'row': 1, 'col': 1}}, 
 {'p': {'row': 2, 'col': 1}, 'param': {'row': 1, 'col': 2}}, 
 {'p': {'row': 2, 'col': 1}, 'param': {'row': 3, 'col': 0}},
 {'p': {'row': 2, 'col': 1}, 'param': {'row': 3, 'col': 1}}, 
 {'p': {'row': 2, 'col': 1}, 'param': {'row': 3, 'col': 2}}, 
 {'p': {'row': 2, 'col': 1}, 'param': {'row': 2, 'col': 0}}, 
 {'p': {'row': 2, 'col': 1}, 'param': {'row': 2, 'col': 2}}
]
```

