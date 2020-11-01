<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/MBDyn_Tree_cmd.svg" width="32" height="32"> **Tree Layout Creation**   
This is the first command to use when creating a new MBDyn project.  
This command create a tree structure for all future MBDyn object.  
Notes:
* Actually some folder are not used (under developpement),  
* Containers logo are temporary.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/Create_Tree_Layout.png" width="500" height="200">  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/MBDyn_AddSim_cmd.svg" width="32" height="32"> **Simulation Creation**  
* This command show a utility windows to create a new simulation.
* The simulation will be located in the **simulations** folder.  
* Any existing simulation can be edited at any time by right click on it and select "edit" option.


The Windows is divided in 3 tabs:
1) The general tab:
    * Give a name  to the simulation
    * Select a Working directory
    * Select a specific solver (Not use at the moment)
1) Initial value problem tab:
    * Here you can setup some predifened parameters.
    * If some parameters are not implemented in the workbench gui, they can be added using the custom parameters;
1) Control data tab:
    * Parameters can be added using the custom parmeters.
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/Simulation_creation_windows_1.PNG" width="300" height="450">
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/Simulation_creation_windows_2.PNG" width="300" height="450">
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/Simulation_creation_windows_3.PNG" width="300" height="450">


**Gravity field**  
* This command show a utility window to create/ edit the gravity field
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/Gravity_field.PNG" width="300" height="350">
 
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/rigidbody_icon.svg" width="32" height="32"> **Rigid Body Creation**  
This command creates a rigid body scripted object and a node object.
A dialog will open with a selection box with a list of linked objects in the FreeCAD model.  Ther is a field to input the density for the body.  The node will have the position of the center of mass and orientation of the FreeCAD rotation of the object. The Body will have a Mass given by the density times FreeCad Volume property of the solid. The moment of inertia matrix is the density times the FreeCAD MatrixOfInertia property. 
  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/reference.svg" width="32" height="32"> **Reference frame creation**  
This command will create a scripted object for an MBDyn reference.  Top left combobox gives a list of existing references.  select the reference that the new reference is to refer. set reference to None if it is not to refer to an existing one. The three text field at the top are for the x, y,z position of the reference frame. With the comobox labeled orientation matrix type you set the orientation matrix type.  The choices for orientation matrix type are xy, xz,yz, matr, euler123, euler313, euler321, vector. The xy, xz ,yz are for when 2 rows of the orientation matrix input fields are set. The rows 1, 2, 3 for the x, y, z respectively are used. The matr type needs to have all 9 orientation matrix input fields need to be set.  The euler and vector orientation matrix types use only the first row of the orientation matrix input fields.  Only the input fields needed for the orientation type will be visible. The second to last row of input fields is for the velocity vector.  The last row is for setting the angular velocity.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/reference.JPG" width="350" height="450">
  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/struct_node_icon.svg" width="32" height="32"> **Create Structural Node**  
The structural node command opens a dialog to input the parameters for a new structural node object. The combobox at the top left allows you to choose the stuctural node type.  The node types are static, dynamic and modal,  In the combobox at the top right you choose the way you input the node parameters. You can do it by choosing a local coordinate system(LCS) or manually. If you choose manual input, many text input fields appears. The three text field at the top are for the x, y,z position of the node. With the comobox labeled orientation matrix type you set the orientation matrix type.  The choices for orientation matrix type are xy, xz,yz, matr, euler123, euler313, euler321, vector. The xy, xz ,yz are for when 2 rows of the orientation matrix input fields are set. The rows 1, 2, 3 for the x, y, z respectively are used. The matr type needs to have all 9 orientation matrix input fields need to be set.  The euler and vector orientation matrix types use only the first row of the orientation matrix input fields.  Only the input fields needed for the orientation type will be visible. The second to last row of input fields is for the velocity vector.  The last row is for setting the angular velocity.  If the node is to be defined with LCS, two comboboxes appear.  The one on the left, labeled "choose part", you select the part associated with node.  The right one, labeled chose LCS, select an LCS of the part chosen.  The node will have the position and orientation of the LCS chosen.
  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/nodes.JPG" width="300" height="450"><img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/nodes_LCS.JPG" width="300" height="450">
  
  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/RevolutePinIcon.svg" width="32" height="32"> **Create Revolute pin joint**  
The revolute pin command creates a revolute pin joint object. A dialog box opens to input the joint parameters.  A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the node for the revolving part.  The top right has a combobox for the link constraint. A constraint in Assembly4 is an alignment of local coordinate systems(LCS) of each link part.  It is stored as a property of the link part and has the information as the LCS attached by the link part and the LCS of another link part to which it is attached.  In the case of the revolute pin joint the grounded LCS is will likely in the Parent Assembly. The link constraint in the combobox will be listed as part linked by first and the part liked to second.  There are 2 radio buttons allowing you to chose the way The rotation axis is specified.   The method to directly input the axis is not implemented. The choice of choosing an axis of an LCS of the link constraint.  The axis of rotation is chosen in the combobox in the middle of he dialog box labeled "choose z axis from LCS". (In MBDyn revolute pin joint the rotation axis is the z axis.)  Press The OK button to save the joint.  The joint is stored as a object in the joint folder in the element folder in the model tree.  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/revolutepin_AS4.JPG" width="450" height="350">
   
  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/RevoluteHingeIcon.svg" width="32" height="32"> **Create Revolute hinge joint**  
The revolute hinge command creates a revolute hinge joint object. A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the first node(node1) for the hinge.  The top right side there is a combobox to choose the second node(node2).  Just below the node comboboxes is a combobox for the link constraint. A constraint in Assembly4 is an alignment of local coordinate systems(LCS) of each link part.  It is stored as a property of the link part and has the information as the LCS attached by the link part and the LCS of another link part to which it is attached. The link constraint in the combobox will be listed as part linked by first and the part liked to second.  There are 2 radio buttons allowing you to chose the way The rotation axis is specified.   The method to directly input the axis is not implemented. The choice of choosing an axis of an LCS of the link constraint.  The axis of rotation is chosen in the combobox in the middle of he dialog box labeled "choose z axis from LCS". (In MBDyn revolute hinge joint the rotation axis is the z axis.)  Press The OK button to save the joint.  The joint is stored as a object in the joint folder in the element folder in the model tree.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/revolutehinge_AS4.JPG" width="450" height="350">
   
  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/TotalPinJointIcon.svg" width="32" height="32"> **Create total pin joint**  
The total pin joint command creates a total pin joint object.  A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the first node(node1) for the joint.  Just below the node  1 combobox is a combobox, labeled "node 1 LCS pos. offset and orient", to choose an LCS that defines the position offset and position orientation for node 1.  Below this is the comobox labeled, "node 1 LCS rotation orientation", to choose an LCS defining the rotation orientation for node 1.  To the left is a combobox labeled, "fixed LCS pos. offset and orient", to define a fixed position and position orientation, and another the comobox labeled, "fixed LCS rotation orientation", to choose an LCS defining the fixed rotation orientation.  There are 4 rows of three check boxes;  The first row indicates which axes the position relative to the node 1 position LCS chosen above is constrained.  If the box is checked, the node in that axis is constrained.  The next row is to impose a velocity of the axis checked. the axis for the position must not be checked.  The bottom two rows of check boxes are to constrain rotation and impose angular velocity in the directions of the node 1 LCS rotation orientation chosen.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/total_pin_joint.JPG" width="450" height="350">     
  
  
 
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/TotalJointIcon.svg" width="32" height="32"> **Create total joint**  
The total joint command creates a total joint object.  A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the first node(node1) for the joint.  Just below the node  1 combobox is a combobox, labeled "node 1 LCS pos. offset and orient", to choose an LCS that defines the position offset and position orientation for node 1.  Below this is the comobox labeled, "node 1 LCS rotation orientation", to choose an LCS defining the rotation orientation for node 1.  At the top right is a combobox where you choose the seond node(node2) for the joint.  Just below the node 2 combobox is a combobox, labeled "node 2 LCS pos. offset and orient", to choose an LCS that defines the position offset and position orientation for node 2.  Below this is the comobox labeled, "node 2 LCS rotation orientation", to choose an LCS defining the rotation orientation for node 2.  There are 4 rows of three check boxes;  The first row indicates which axes the position relative to the node 1 position LCS chosen above is constrained.  If the box is checked, the node in that axis is constrained.  The next row is to impose a velocity of the axis checked. the axis for the position must not be checked.  The bottom two rows of check boxes are to constrain rotation and impose angular velocity in the directions of the node 1 LCS rotation orientation chosen.   
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/total_joint.JPG" width="450" height="350">     
  
  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/clamp_icon.svg" width="32" height="32"> **Create clamp joint**  
This command will create a clamp joint object.  A dialog box appears with two comboboxes.  With the one labeled "Node 1" one choose the node that will be clamped.  With the other combobox labeled "Node 1 LCS" choose an LCS associated with the node. Press "OK" button to create the clamp joint.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/clamp_joint.JPG" width="350" height="400">
  
 
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/axialrotIcon.svg" width="32" height="32"> **Create axial rotation joint**  
The axial rotation command creates a axial rotation joint object. A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the first node(node1) for the axial rotation.  The top right side there is a combobox to choose the second node(node2).  Just below the node comboboxes is a combobox for the link constraint. A constraint in Assembly4 is an alignment of local coordinate systems(LCS) of each link part.  It is stored as a property of the link part and has the information as the LCS attached by the link part and the LCS of another link part to which it is attached. The link constraint in the combobox will be listed as part linked by first and the part liked to second.  There are 2 radio buttons allowing you to chose the way The rotation axis is specified.   The method to directly input the axis is not implemented. The choice of choosing an axis of an LCS of the link constraint.  The axis of rotation is chosen in the combobox in the middle of he dialog box labeled "choose z axis from LCS". (In MBDyn axial rotation joint the rotation axis is the z axis.)  Press The OK button to save the joint.  The joint is stored as a object in the joint folder in the element folder in the model tree.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/axial_rot_joint_LCSz.JPG" width="450" height="350">
  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/inline_icon.svg" width="32" height="32"> **Create inline joint**  
This command creates an inline joint object.  A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the first node(node1) for the inline joint.  The top right side there is a combobox to choose the second node(node2).  below each node combobox there is a combobox to select an LCS associated with the each node.  Below is a combow box alowing the selection of how the line of motion is chosen. The line from the positions of the two selected LCSs or choose an axis of the LCS associated with node 1.  Click the OK button to create the inline joint object.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/inline_joint.JPG" width="350" height="350">  
  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/prismatic_icon.svg" width="32" height="32"> **Create prismatic joint**  
This command creates a prismatic joint object.  A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the first node(node1) for the inline joint.  The top right side there is a combobox to choose the second node(node2).  Click the OK button to create the prismatic joint object.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/prismatic%20joint.JPG" width="350" height="350">  
  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/rampdriveIcon.svg" width="32" height="32"> **Create ramp drive caller**  
This command creates a ramp drive caller object.  A dialog box opens to input the drive caller parameters.  There is an input field for each parameter.  The parameters are slope, initial time, final time, and initial value.  Click the OK button to create the ramp drive caller object object.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/ramp_drive.JPG" width="350" height="350">



<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/WrtMBDynIcon.svg" width="32" height="32"> **Simulation Launcher**  
This command will write the MBDyn input file, and run the MBDyn simulation.  
A simulation need to be active (ie: double click on the simulation object)  
A dialog box opens for input of the file path and name of the MBDyn input file.  
A the top is a Combobox where you select the solver. At this time MBDyn is the only one available.  
Select the check box to the right if you are using the Windows Linux Shell(WLS).  text fields is where you select the MBDyn input file.  
In the top one type a file name for the MBDyn input file. If no extension is given, .mbd will be extended to the name in the text field.  
The file path can be typed into the txt field labeled "path".  
The brows button  opens a file dialog to select the directory the input file will be writen. The button labeled "write input file will write the MBDyn input file with the selected path and name.  The Buttons labeled "Run Simulation" will start the MBDyn simulation.  
Open the file "_console.log" in the selected folder to see the output MBDyn writes to the console. Any errors MBDyn has will be there.  
The output files MBDyn writes will be in the selected folder.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/WriteInput.JPG" width="350" height="350">
   
  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/postproc_icon.svg" width="32" height="32">  **Postprocessing command**  
This command will start an animation of the FreeCAD model from the output of the MBDyn simulation.  A dialog box opens where you will select an MBDyn output file; the "Browse button will open a file dialog box allowing you to choose a file.  The "OK" button will start the animation.  Only the .mov file is used for the animation at this time.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/PostProcess.JPG" width="450" height="350">

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/Postprocessing_toolbar.PNG">**Postprocessing toolbar**  
This toolbar is still a work in progress and therefore not used at the moment.