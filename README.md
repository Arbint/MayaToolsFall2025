# My Python Plugins

This is a collection of python plugins I build to help with the 3D art pipeline.

-----------
* __Limb Rigger__

    Rigging tool to autmatically rig the arm/leg with given joints

* __Substance to Unreal__

    Send model and texture from Substance Painter to Unreal Engine.

## Tech Stack

|Name    |Version |
|--------|--------|
|Python  | 3.11.9 |
|Poetry  | 2.2.1  |
|PySide  | 6      |

----------------

## Limb Rigger

<img src="documentation/documentationAssets/LimbRiggingToolsCapture.png" width=500>

### how to install:

1, Copy ```src/LimbRigger.py``` to the ```Documents/Maya/Scripts/``` folder.

2, Reopen maya, on any shelf, click on the gear button, and click ```Edit Shelf```, in the edit shelf popup window, add a new shelf button, and name it Limb Rigger:

<img src="documentation/documentationAssets/InstallLimbRigger_01.png">

3, Go to the command tab of the edit shelf window, and add the following python command:
```py
from LimbRigger import Run
Run()
```

<img src="documentation/documentationAssets/InstallLimbRigger_02.png">

### How to Use

1, Select the 3 Joints you need to rig.

2, Use the Slider to control the size of the controllers.

3, Click on the ```Rig Limb``` button.

-----
## Substance to Unreal

### How to Install
* To install to substance painter
Copy ```src/substance_to_ureal/modules``` and ```src/substance_to_unreal/plugins``` to the ```Documents/Adobe/Adobe Substance 3D Painter/python``` folder.

Retart substance painter, and the plugin should appear under: ```File/Send to Unreal Engine```

* To allow importing to Unreal Engine, go to the project settings of your Unreal Engine project, check on  ```Enable Remote Excution``` under ```Plugins/Python```:

<img src="./documentation/documentationAssets/EnableRemoteExcutionUnreal.png" width = 600>

### How to Use

Simply click on ```File/Send to Unreal Engine``` and the model & textures should be automatically send over to your opening Unreal Engine project, and the material should be automatically built and assigned.