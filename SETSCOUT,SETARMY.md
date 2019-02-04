# Action
Deploy army or scout. 
* SETARMY and SETSCOUT: are possible only at the beginning of the game. Deploy army or scout for free.
# Format
> executeCommand("token","SETARMY",row,col,{"row":row,"col":col})
> executeCommand("token","SETSCOUT",row,col,{"row":row,"col":col})
# Parameters
 * row,col : city or capital where figure is deployed or built
 * { row,col } : square adjacent to the city where figure is positioned