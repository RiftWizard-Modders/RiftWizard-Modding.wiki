Firstly, you should find your install directory. On windows, your RiftWizard install directory will be `<steamapps>/common/RiftWizard/RiftWizard`.  
Your install directory contains a 'mods' folder. All mods must be installed by placing them in this folder.  

## Mod Loading

The game will load all mods from the 'mods' folder where there exists a .py file with the same name as the mod folder.  
Example:
* `mods/ExampleMod/ExampleMod.py` will be loaded.  
* `mods/ExampleMod/Main.py` will **not** be loaded.  

Mod loading is case-sensitive. If your folder name doesn't match the python file name exactly, the game may crash when loading your mod.
* `mods/ExampleMod/exampleMod.py` will not work.

## Creating your first mod

Simply create a new folder in the `RiftWizard/mods` with a name of your choice and add a matching python file.
Your folder structure after creating your mod should look something like this:
```
mods
└─<modname>
  └─<modname>.py
```

## Importing extra python modules

Only the main file will be loaded automatically on startup. If you want to split your mod into multiply modules, you have to manually load those modules within your main file. The import statement's module path must be relative to the install root of RiftWizard.
Example file structure:
```
mods
└─MyCoolMod
  ├─MyCoolMod.py
  └─SomeSubModule.py
```
MyCoolMod.py:
```
import mods.MyCoolMod.SomeSubModule
```
You can also use this technique to import from other mods/libraries to use their functions.
```
import mods.API_SomeLibrary.API_SomeLibrary
```
Note that loading another mod in this way introduces subtle load order differences.

## Viewing the source code

The source code is included with the game in the root install directory as .py files and can be read by any text editor.

## Importing RiftWizard.py

Do not import RiftWizard.py using `import RiftWizard`. This causes mod loading to completely fail.
Instead, you can use stack inspection to retrieve a reference to the RiftWizard module, as your mod will be imported by the RiftWizard module:
```
import inspect 

frm = inspect.stack()[-1]
RiftWizard = inspect.getmodule(frm[0])
```

## Running the game from the command line

Running from the command line or shell is preferrable as you can read debug prints, crashlogs and stacktraces directly from the commandline.
Currently the game does not generate a crashlog file if the game crashes while loading mods, so starting from the commandline is the only way to read information about modloading crashes.

**Windows**  
* Open the Windows PowerShell
* Navigate to the RiftWizard directory with `cd <steamapps>/common/RiftWizard/RiftWizard`
* Run `./RiftWizard.exe`

<!--TODO: Other systems-->

### Commandline parameters
Important: do not prefix these parameters with '/' or '-' like you normally would on other programs/commands.
* windowed - Runs the game in windowed mode
* cheatmode - Activates cheat mode which includes several button combinations for debugging the game. You can find all cheat commands in RiftWizard.py
* native_res - The game runs at native resolution (1600x900) without decreasing the resolution to half on smaller monitors.
* nosound - The game runs silent
<!--TODO: tileset and water parameters-->