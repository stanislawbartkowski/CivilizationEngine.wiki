



##
Welcome to the CivilizationEngine wiki! This wiki describes different formats to executeCommand.
## executeCommand(token,actionname,row,col,jsparam)
* Parameters
  * token : Returned by REGISTERGAME
  * action : Command to execute: SETCAPITAL, SETSITY, SPENDPRODUCTION
  * row,col : Square position identyfying the object. Depends on the action. For instance: SETCITY - square where city is supposed to be built
  * jsparam : Additional parameter in JSON format. Depends on the action. For instance: STARTMODE - fugures or armies to move moved. Null if parameter is not required.
* Result: if null then command executed succesfully. If not null, the command failed and the result contains failure description
* Usage example: executeCommand("secret token","SETCITY",2,2,null)
* Description: Executes command and moves game from one state to another. After success call getData(GETBOARDGAME) to receive current game state. 

## itemizeCommand(token,command)
* Parameters: token and command name
* Returns: List of possible parameters for the command. The content depends on a particular command
* Usage example: val l : String = itemizeCommand("secret token","SETCAPITAL")
* Description: Returns more detailed information. For instance: if the command is SETCAPITAL the command will return a list of all points where the capital can be built. Can be used by user interface to customize screen.

