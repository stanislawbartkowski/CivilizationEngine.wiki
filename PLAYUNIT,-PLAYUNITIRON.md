# Action
Action should be used during the battle only. PLAYUNIT move the standing unit into the battle, PLAYUNITIRON increased the unit power by iron.
# Battle description
The battle is enforced when 'battle' attribute in the board is different than None. During the battle the player should not use 'command' list, the battle cannot be stopped unless is completed. During the battle, only PLAYUNIT and PLAYUNITIRON action can be issued.<br>
The battle format: 
```
{
'endofbattle' : boolean,
'attackerwinner, : boolean,
'bothsides' : boolean
'attacker' : <army>
'defender' : <army>
'winnerloot': <loot>
}
```
 * endofbattle 
    * 'true' - the battled is completed and the game is waiting for ENDOFBATTLE command.
    * 'false' - the battle is going on
 * attackerwinner : has meaning only if 'endofbattle' is true. The battle result. If false the defender won
 * bothsides : is true only if training game and village is attacked. The player should play both sided during the battle.
 * attacker': the attacker army
 * defender: the defender army
<br>
Army description, attacker and defender<br>

```
{
  'combatbonus' : int,
  'front': list of units fighting
  'waiting': list of standing unit ready to be engaged
  'killedunits': list of killed units
  'canuseiron' : boolean
  'you' : boolean
  'turn' : boolean
  'points' : int
  'saveunit' : boolean
  'civ' : text
}
```
 * combatbonus: starting combat bonus
 * front: list of units fighting now, standing in the front row
 * waiting: list of standing units waiting for their turn
 * killedunits: list of killed units
 * canuseiron: if true then PLAYUNITIRON is possible
 * you: the player is attacker or defender. If 'bothsides', 'you' is true for 'attacker' and 'defender'
 * turn: if true then the player, attacker or defender is expected to play the unit
 * points: winning points at this moment of the battle
 * saveunit: if the player can resurrect one killed unit after the battle, Spain civilization
 * civ: attacker or defender civilization. If the village is defending, the attacker civilization

# Format
> executeCommand(token,"PLAYUNIT",indexfrom, indexto,null)

# Parameters
 * indexfrom : the position of the unit on "waiting" line
 * indexto: position on "fighting" line where a unit is played to

# Usage example
> executeCommand("secret token",0,0,null)<br>

Waiting unit from position 0 is moving to position 0 in the fighting line.
  