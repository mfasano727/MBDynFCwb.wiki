Welcome to the MBDynFCwb wiki!

This workbench will create FreeCAD scripted objects to store parameters for elements of an MBDyn simulation input file.  The input file can be written from the parameters stored in the scripted objects.  

NOTE:  Vectors are stored as FreeCAD vectors. 3 X 3 matracies are stored as a list of 3 FreeCAD vectors.  Orientation matracies are stored as 3 FreeCAD vectors even though sometimes only 1 or 2 are needed.  



instructions

open the MBDyn work bench

open a FreeCAD model

<img src="https://github.com/mfasano727/MBDynFCwb/blob/master/icons/IVP_icon.svg" width="32" height="32">  This command will open a tabbed dialogbox.
* The first tab is for input of initial values and optionally the solver type.
* The gravity tab lets you set the gravity parameters both uniform and central

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/initial_values.JPG" width="300" height="450">  <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/gravity.JPG" width="300" height="450">

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/rigidbody_icon.svg" width="32" height="32">  This command creates a rigid body scripted object and a node object.
A dialog will open with a selection box with a list of solid objects in the FreeCAD model.  The node will have the position of the center of mass and orientation of the FreeCAD rotation of the solid. The Body will have a Mass given by the density times FreeCad Volume property of the solid (now density is hard coded to be .01 g/mm**3). The moment of inertia matrix is the density times the FreeCAD MatrixOfInertia property.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/reference.svg" width="32" height="32">  This command will create a scripted object for an MBDyn reference. 
