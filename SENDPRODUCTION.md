#  Action
This command sends production from tile to the city
# Format
> executeCommand(token,"SENDPRODUCTION",row,col,jsparam: { "row" : int, "col" : int })<br>
# Parameters
* row,col : the square where the city or capital is standing
* jsparam : scout square coordinates to be utilized for city production
# Itemize
List of pairs, city and scout. City, where production can be sent and the position of the scout to be utilized.

Format: [ { "p" : {"row" : int, "col" : int}, "param" : { "row" : int, "col" : int } } ]

Sample

[ { "p" : { "row" : 2, "col" : 2 }, "param" : { "row" : 1, "col" : 5 } } ]

Production from square (1,5) can be sent to city (2.2)