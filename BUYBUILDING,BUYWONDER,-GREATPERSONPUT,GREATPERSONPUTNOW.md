# Action
This action buys the building or wonder for the city. GREATPERSONPUT and GREATPERSONPUTNOW action drop a great person on the board. GREATPERSONPUTNOW action is invoked immediately after receiving greatperson. It is accompanied by a separate GREATPERSONPUTNOWRESIGN, keep great person on hold.
# Format
> executeCommand(token,"BUYBUILIGING",row,col, { "row" : row, "col" : col, "building" : \<building name\>})<br>
> executeCommand(token,"BUYWONDER",row,col, { "row" : row, "col" : col, "wonder" : \<wonder name\>})<br>
> executeCommand(token,"GREATPERSONPUT",row,col, { "row" : row, "col" : col, "greatperson" : \<greatperson name\>})<br>
> executeCommand(token,"GREATPERSONPUTNOW",row,col, { "row" : row, "col" : col, "greatperson" : \<greatperson name\>})<br>

# Parameters:
 * row,col : a city where the building or wonder specified by command name is to be bought
 * param : 
   * row,col : a square at the outskirt of the city where the building or wonder is to be put up.
   * building : the building name
   * greatperson : the greate person name
   * wonder : the wonder name


Remark: The same command is used to build a new building on an empty square and as a replacement of the existing building. For replacement, the previous building is removed and new is nailed down. Also for a limited (starred) building. The previously limited building is removed regardless of where it is standing and a new building is put.

# Usage example:
> executeCommand("BUYBUILDING",0,4,{{"p":{"row":1,"col":4},"building":"Temple"})<br>
A temple is to be built in the city (0,4) on the square (1,4)

> executeCommand("BUYWONDER",0,4,{{"p":{"row":1,"col":4},"wonder":"TheColossus"})<br>
The Collosus wonder is going to be built

> executeCommand("GREATPERSONPUT",0,4,{{"p":{"row":1,"col":4},"wonder":"AlanTuring"})<br>
The AlanTuring greatperson will be dropped on the board at the square specified.

# Itemize
Returns a list of cities and list of buildings/wonder possible to buy and build on the outskirts of a particular city.
<br>
For every building, there is a list of buildings to be pulled down if a new building is to be put there. The list could contain 1 (for replacement) or 2 elements. The second case is for "limited" building marked with star sign. In order to build the next limited building, the previous one should be removed.
```
[{"p":{"row":1,"col":5},
  "list":[
      {"p":{"row":0,"col":4},"building":"Market","list":[]},
      {"p":{"row":0,"col":4},"building":"Temple","list":[]},
      {"p":{"row":2,"col":4},"building":"Market","list":[]},
      {"p":{"row":2,"col":4},"building":"Temple","list":[]},
      {"p":{"row":2,"col":6},"building":"Market","list":[]},
      {"p":{"row":2,"col":6},"building":"Temple","list":[]},
      {"p":{"row":1,"col":4},"building":"Market","list":[]},
      {"p":{"row":1,"col":4},"building":"Temple","list":[]},
      {"p":{"row":1,"col":6},"building":"Market","list":[]},
      {"p":{"row":1,"col":6},"building":"Temple","list":[]}
    ]
 }
 ]
```

