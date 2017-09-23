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
* Open up the actor you want to deal/take damage
* At the top go to class settings
* On the right set the parent class to base actor (this ensures it has health and can take the damage interface)
* Below that add a new interface
* Search for 'damageinterface' and add it
* now you can create a custom event('TakeDamage') with input of type float('damage')
* From the executable type 'Affect health' and place that node
* plug damage into delta and you are done

'Affect health' basically decrements health by the damage inputted, sets it and also sets the 'isAlive' Boolean in the parent class.

## Polymorphism and File structure
### Parents and children
* A parent can have many children
* A child can have only 1 parent
* The child will inherit all variables and functionality from the parent unless said functionality/variables are overridden

For example:
Having a character class (for example named BOB) with health/damage/speed/scale etc will set the basis for its children. A child of this character (for example named JAMES) will have health/damage/speed/scale and can set these values as it likes. JAMES will have the same variables and functionality as BOB but these variables can be different (variables being able to VARY across characters, Crazy, I know). But for examples sake suppose BOB had hundreds of children and you wanted to access all their health/damage/speed/scale stats, it would be tedious to access them all individually. Because they are children of BOB, you can access them through BOB, the parent class. Saving time and effort, how does this help us?

### File structure
For examples sake lets look at traps and find common functionality among them:
* They all have damage
* They all have a delay before firing (could be 0)
* They all deal damage to the player (maybe in different ways, but this can be overridden)
* They all have a collision box
* They all have a static mesh

If we made one base class that had all of the above and called it **Base_Trap** we could make many traps that would all inherit the functionality of **Base_Trap**. That way if we were to collide with a trap, in order to make it do anything we would just need to confirm whether it was a **Base_Trap** or not (1 cast versus many).

### TLDNR
We should be doing polymorphism in everything. It is silly to cast more than once or twice for anything. Ideally we should have the following:
1. Base_Character
     * Base_Hero
         * (different hero classes)
     * Base_Enemy
         * (different enemy classes)
2. Base_Weapon
     * Base_Hero_Weapon
         * (different weapons, sword/dagger/arrow/firebolt)
     * Base_Enemy_Weapon
         * (variations same as heroes)
3. Base_Trap
     * (different trap classes)
4. Base_Player_Controller
     * Melee_Controller
     * Ranged_Controller
5. Base_AI_Controller
     * Melee_AI
         * (friendly and enemy variations)
     * Ranged_AI
         * (friendly and enemy variations)

There are probably more, that can be simplified but I think you get the idea. If unsure how to create children off of a parent or attach a new parent to existing children either ask someone or research it.