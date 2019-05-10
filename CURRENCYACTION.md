# Action
Use "currency action" - activate Currency technology. Spend Incense to gain 3 culture tokens.
# Format
> executeCommand(token,"CURRENCYACTION",-1,-1, {"hv" : Hut/Village/empty, "resource" : "Incense"})<br>

* Additional parameter should specify which resource to spend.
  * "hv" 
    * "Village" : Incense token hidden under Village
    * "Hut" : Incense token hidden under Hit
    * null : Resource Incense token
  * resource : "Incense"

# Usage example
> executeCommand(token,"CURRENCYACTION",-1,-1, {"hv" : "Village", "resource" : "Incense"})<br>
<br>
Incense token hidden under Village token
> executeCommand(token,"CURRENCYACTION",-1,-1, {"hv" : null, "resource" : "Incense"})<br>
<br>
Use Incense token taken from market.
# Itemize
Empty list