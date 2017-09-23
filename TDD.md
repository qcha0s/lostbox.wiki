# The Technical Design Documentation

## Git and Source control
Set up source control in your unreal editor.
* Ensure you are in your branch.
* Right click a blueprint.
* Go to bottom, click source control.
* add git (its in beta) as a source control.
* Double check it is the correct repository.

## Actors that need to be able to take damage
Controls have setup a damage interface that will handle damage dealt to/by actors.
To set your actor up to work through this interface you are required to do the following:
1. Open up the actor you want to deal/take damage
2. At the top go to class settings
3. On the right set the parent class to base actor (this ensures it has health and can take the damage interface)
4. Below that add a new interface
5. Search for 'damageinterface' and add it
6. now you can create a custom event('TakeDamage') with input of type float('damage')
7. From the executable type 'Affect health' and place that node
8. plug damage into delta and you are done
'Affect health' basically decrements health by the damage inputted, sets it and also sets the 'isAlive' Boolean in the parent class.


