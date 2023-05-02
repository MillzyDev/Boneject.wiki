I would have called this Location, but something in MelonLoader took that :(

Contexts are flags used to signify where you want your module/instructions to be used. Each context has an associated "Base Module", the base module is responsible for exposing dependencies that mods are likely to use as well as loading other modules. Some contexts may overlap with others.

## List of Contexts
### App
Loaded at `OnLateInitializeMelon()`, it is used for adding dependencies to the base kernel, which is subsequently used for creating all other kernels. Any dependencies bound here will be available in every context following this.

### Loading
Loaded in all loading screens between levels.

#### Exposed Types:
* SLZ.UI.LoadingScreen

### Campaign
Loaded in all campaign levels, exclusing the BONELAB Hub.

#### Exposed Types:

* SLZ.Bonelab.BonelabInternalGameControl
* SLZ.Rig.RigManager
* SLZ.Bonelab.SaveFeatures
* SLZ.SaveData.InventorySaveFilter

### Hub
Loaded in the BONELAB Hub level.

#### Exposed Types
* SLZ.Bonelab.GameControl_Hub
* SLZ.Rig.RigManager
* SLZ.Bonelab.Control_Player
* SLZ.Bonelab.GauntletElevator
* SLZ.SaveData.InventorySaveFilter

### Startup
Loaded in the first Main Menu, before you finish the game.

#### Exposed Types
* SLZ.Bonelab.GameControl_startup
* SLZ.Bonelab.Control_Player
* SLZ.VRMK.BodyVitals
* SLZ.UI.LaserCursor

### VoidG114
Loaded in the VoidG114 level.

#### Exposed Types
* SLZ.Bonelab.GameControl_VoidG114
* SLZ.Rig.RigManager
* SLZ.VRMK.BodyVitals

### Player
Loaded whenever the player's RigManager is started.

#### Exposed Types
* SLZ.Rig.RigManager