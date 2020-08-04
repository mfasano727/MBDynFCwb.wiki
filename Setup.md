## Prerequisite
- FreeCAD v0.19.18353 or greater.   
- Assembly4 enabled (use the add-on manager to install the Assembly4 workbench, see https://wiki.freecadweb.org/External_workbenches for more informations)  
- MBDyn v1.7.2 or greater:  
    * Windows compiled version: http://www.aero.polimi.it/masarati/Download/mbdyn/mbdyn-1.7.2-win32.zip  
    * Installation from source [here](https://www.mbdyn.org/?Software_Installation)

## Install the workbench
1. From Github get the MBDynFCwb repository <https://github.com/mfasano727/MBDynFCwb/tree/asm4>:
1. Go to the asm4 branch of the repository (default branch).
1. Download/Extract the zip file.
1. Open the folder "MBDynFCwb-asm4" in it is another folder named "MBDynFCwb-asm4" move this folder to the **Mod** folder of FreeCAD.

See https://wiki.freecadweb.org/Installing_more_workbenches for full instruction.

## Set up the workbench parameters
1. Activate the MBBDyn workbenches.
1. Go on the preferences page: **edit** menu / **preferences...**
1. Scroll down on the left panel and select **MBDyn**
1. Go to the **solver** tab on the right panel
1. Add a solver binary:
    1. Give a name to your solver
    1. Select the path of the MBDyn executable(including binary)
    1. Click the **+** button
1. Select the default solver (Leave the "use wsl" unchecked, it is not used at the moment)
1. Accept the modification (**ok** or **apply**)