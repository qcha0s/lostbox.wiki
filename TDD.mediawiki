# The Technical Design Documentation

## Git and Source control
Set up source control in your unreal editor.
* Ensure you are in your branch.
* Right click a blueprint.
* Go to bottom, click source control.
* add git (its in beta) as a source control.
* Double check it is the correct repository.

## Actors that need to be able to take damage
We need a TakeDamage function in every actor that can be damaged (yes even the traps).
This TakeDamage function will be called from the actor that is damaging it. 
For example: A bullet will hit an enemy and call that enemy's TakeDamage function while plugging in the bullet's damage into it.
Simple implementation:
* Create a function
* Call it TakeDamage
* Give it an input
* Call the input Damage and make it a float
* In the function, decrement the health of the actor by the Damage that was plugged in and set it
* Then check if the actor is still alive
* If alive, do nothing
* If dead, call another function that will handle death
* This pretty much needs to be in all Heroes/Enemies and anything destructible
This will allow us to damage any of the above, with any damage value, from any weapon/trap.


