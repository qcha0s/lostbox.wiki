# The Technical Design Documentation

## Git and Source control
Set up source control in your unreal editor.
* Ensure you are in your branch.
* Right click a blueprint.
* Go to bottom, click source control.
* add git (its in beta) as a source control.
* Double check it is the correct repository.

## Things that need to be able to take damage
### Character
1. All characters derive from a base character class that can take damage and will flash red upon taking damage.
2. All friendly characters derive from (1) above but have inputs and ally AI added.
3. All individual classes derive from (2) above but have individual meshes/animations and attacks.
4. All enemy characters derive from (1) above but have only enemy AI.
5. All individual enemies derive from (4) above but have individual meshes/animations and attacks.

Damaging a character done by casting to the type of character you want to damage, friendly? Cast to (2). Enemy? Cast to (4). Avoid casting to (1), (3) and (5). (1) is too generic, enemies hitting enemies, allies hitting allies. (3) and (5) are too strict and will require multiple casts.

### Actor
1. Two types of base actors exist so far: Interact-able and Damageable.
2. Spawners for instance we want to destroy so they would be damageable.

The player will store a reference to a interact-able actor when nearby to it (event overlap), and remove said reference when moving too far away (end overlap). If player presses interact while the reference is not null, it will call that objects "Activate" event. This event can be overridden by any actor inheriting from the base interact-able actor.

Note: both actors and characters that can be damaged automatically call an event "Death" when their health reaches zero. This event is empty by default but can be overridden by different classes based on their needs for example: Slimes override it to split into two, skeletons would flop over and disappear. _(possibly put a default at some stage depending on how the deaths between actors and various characters differ)_

## Character's interact input
As stated previously if an actor needs to communicate with the player to do something then the actor needs to inherit from the interact-able base actor class.

### How Do
Basically the base class has an event called Activate. This event will be overridden based on what you would like to happen when the player presses the interact key. For example the door blueprint that has the Activate event will check if the door is locked, if not, open, if it is locked then it will check if the player has the key, if not nothing will happen, if yes then the door will open. This is all in the Activate function in the door blueprint. 

Note that it is not called within the door blueprint. This means that something else needs to have access to the door blueprint to call Activate, yes? Kinda, it needs access to its parent which is the interact-able base actor. So why access interact-able actor instead of just getting my door? Well many things can inherit from the base actor and so we would only ever have to deal with 1 interact-able type object.

### TLDR
* Set parent class to interact-able base actor
* Override custom event "Activate" to do what you want in your blueprint
* Create collision around your blueprint actor
* If player overlaps with ^ add self to player's intractable object reference (variable within player)
* If player ends overlap with ^ set player's intractable object to null (set it with no input)

That's it! The player is already set up to check whether its intractable object reference is null or not, if not null, it accesses and calls that object's "Activate" event.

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

### TLDR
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

There are probably more that can be simplified but I think you get the idea. If unsure how to create children off of a parent or attach a new parent to existing children either ask someone or research it.

## UI Heirarcy

### OnStartup:
Level: MainMenu
HUD: MainMenu_HUD
* starts main menu with options for Solo, Co-op, Options, Credits, Exit
* Solo begins a level for character select for a single player
* Co-op goes to multiplayer level for lobby/Character select
* Options goes to option select widget
* Credits goes to a screen roll of all who helped create and co-ordinate
* Exit self-explanitory
* Options select contains route buttons for video(resolution), and sound with a back button at the bottom
* Video is the res_menu widget that contains options for resolution at 1920x1080, 1280x720, 640x480
* Sound is the Volume_Option widget that contains sliders to adjust the volmue of different sound layers including Master, Music, SFX
* All option widgets contain back buttons to the previously inhabited widget

### Co-op/solo select
Level: CharacterSelect
HUD: CharacterSelectHUD
* activates coop widget after Co-op is selected
* player is granted the choice between host or join as well as a name to be entered 
* upon choosing join; the player will find a game to join and just pick a class since a race is already selected
* player will then wait in the lobby widget until all party members are ready and the game is started by the host
* when host is selected the player will pick a race in one widget ,and a class in the other
* player is forced to wait in the lobby widget until all players check ready then is able to click start game
* solo includes race and character select widget but without the join and lobby widgets

### In Game UI
Level: (Any instance of the player character)
HUD: InGameHUD 
* Starts up upon the start of the main game level
* displays health bars of player and allies, as well as his/her own skills(?), currency(?), score(?) and minimap
* pause menu widget can be accessed at any time
* depletion of health in coop leads to a spectate mode
* depletion of health in solo leads to a game over screen
* can go to win condition screen(?)
* pause menu contains resume, options, exit to main, exit
* resume self-explanitory
* options leads to option select widget
* exit to main leads to main menu widget
* exit terminates the game entirely
Please linch mob Claydel on slack incase I forgot/missed anything or simply have further questions about the UI






