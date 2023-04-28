I would have called this Location, but something in MelonLoader took that :(

Contexts are flags used to signify where you want your module/instructions to be used. Each context has an associated "Base Module", the base module is responsible for exposing dependencies that mods are likely to use as well as loading other modules. Some contexts may overlap with others.

## List of Contexts
### App
Loaded at `OnLateInitializeMelon()`, it is used for adding dependencies to the base kernel, which is subsequently used for creating all other kernels. Any dependencies bound here will be available in every context following this.

### Bonelab
Loaded in every single base game level, excluding the Main Menu scenes and the Hub.

#### Exposed Types:
* BonelabGameControl
* TODO

### Campaign
Loaded in every single level that makes up the campaign excluding the Hub.

#### Exposed Types:
* BonelabInternalGameControl
* TODO

### Empty Ground
No clue where this is.

#### Exposed Types:
* GameControl_EmptyGround
* TODO

### Hub
Loaded in the Hub level. Self explainatory.

#### Exposed Types:
* GameControl_Hub
* TODO

### Intro
No clue either, probably towards the beginning.

#### Exposed Types:
* GameControl_intro
* TODO

### Loading
Loaded in the loading screen between levels.

#### Exposed Types:
* LoadingScene

### Player
Loaded in in every single scene where an instance of the RigManager exists.

#### Exposed Types:
* RigManager

### Startup
Loaded in the first main menu, before you finish the game.

#### Exposed Types:
* GameControl_startup

### VoidG114
Loaded in the Void G11.4 level, probably.

#### Exposed Types:
* GameControl_VoidG114

