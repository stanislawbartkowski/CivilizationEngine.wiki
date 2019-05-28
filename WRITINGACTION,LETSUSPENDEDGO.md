# Action
WRITINGACTION allows nulling the opponent city action. The action can be issued only in "suspend" mode.<br>
https://github.com/stanislawbartkowski/CivilizationEngine/wiki#suspend<br>
The action does not require any parameter, it cancels the suspended opponent action and automatically spends "Spy" token. 
LETSUSPENDEDGO action allows the opponent to implement the action, the opponent is not notified that anything has happened.
# Format
> executeCommand(token,"WRITINGACTION",-1,-1,null)<br>
> executeCommand(token,"LETSUSPENDEDGO",-1,-1,null)<br>
# Usage example
> executeCommand(token,"WRITINGACTION",-1,-1,null)<br>

