# Action
This action closes the battle. The command should be issued by the winning side.
# Format
> executeCommand(token,"ENDBATTLE",-1,-1,[list_of_loots])
* list_of_loots : the list of loots the winner is going to steal from the looser. The list can be empty.
Format of the single loot: https://github.com/stanislawbartkowski/CivilizationEngine/wiki#loot

# Usage example
> executeCommand(token,"ENDBATTLE",-1,-1,null)