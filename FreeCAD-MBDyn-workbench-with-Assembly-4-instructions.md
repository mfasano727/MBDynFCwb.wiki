Set up the workbench  
You will need FreeCAD v0.19.18353 or greater.  
From Github go to the MBDynFCwb repository.  
https://github.com/mfasano727/MBDynFCwb  
go to the asm4 branch of the repository. It is the default branch.  
Download the zip file. Extract the files.    
Open the folder "MBDynFCwb-asm4" in it is another folder named "MBDynFCwb-asm4" move this folder to the Mod folder of FreeCAD.   
Activate the MBBDyn workbenches.  
Go on the preference page by selecting  the edit menu and choose "preferences"   
Scroll down on the left panel and select MBDyn     
Go to the solver tab on the right panel  
Give a name to your solver and add the path of the MBDyn executable(including binary) then click the + button  
Select the default solver Leave the "use wsl" unchecked  
Accept the modification (ok or apply)  
Start with a FreeCAD model   

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/IVP_icon.svg" width="32" height="32">  This command will open a tabbed dialogbox.
* The first tab is for input of initial values and optionally the solver type.
* The gravity tab lets you set the gravity parameters both uniform and central
* The control data and force tabs are unused

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/initial_values.JPG" width="300" height="450">  <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/gravity.JPG" width="300" height="450">


<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/rigidbody_icon.svg" width="32" height="32">  This command creates a rigid body scripted object and a node object.
A dialog will open with a selection box with a list of linked objects in the FreeCAD model.  Ther is a field to input the density for the body.  The node will have the position of the center of mass and orientation of the FreeCAD rotation of the object. The Body will have a Mass given by the density times FreeCad Volume property of the solid. The moment of inertia matrix is the density times the FreeCAD MatrixOfInertia property. 

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/reference.svg" width="32" height="32">  This command will create a scripted object for an MBDyn reference.  Top left combobox gives a list of existing references.  select the reference that the new reference is to refer. set reference to None if it is not to refer to an existing one. The three text field at the top are for the x, y,z position of the reference frame. With the comobox labeled orientation matrix type you set the orientation matrix type.  The choices for orientation matrix type are xy, xz,yz, matr, euler123, euler313, euler321, vector. The xy, xz ,yz are for when 2 rows of the orientation matrix input fields are set. The rows 1, 2, 3 for the x, y, z respectively are used. The matr type needs to have all 9 orientation matrix input fields need to be set.  The euler and vector orientation matrix types use only the first row of the orientation matrix input fields.  Only the input fields needed for the orientation type will be visible. The second to last row of input fields is for the velocity vector.  The last row is for setting the angular velocity.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/reference.JPG" width="350" height="450">

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/struct_node_icon.svg" width="32" height="32">  The structural node command opens a dialog to input the parameters for a new structural node object. The combobox at the top left allows you to choose the stuctural node type.  The node types are static, dynamic and modal,  In the combobox at the top right you choose the way you input the node parameters. You can do it by choosing a local coordinate system(LCS) or manually. If you choose manual input, many text input fields appears. The three text field at the top are for the x, y,z position of the node. With the comobox labeled orientation matrix type you set the orientation matrix type.  The choices for orientation matrix type are xy, xz,yz, matr, euler123, euler313, euler321, vector. The xy, xz ,yz are for when 2 rows of the orientation matrix input fields are set. The rows 1, 2, 3 for the x, y, z respectively are used. The matr type needs to have all 9 orientation matrix input fields need to be set.  The euler and vector orientation matrix types use only the first row of the orientation matrix input fields.  Only the input fields needed for the orientation type will be visible. The second to last row of input fields is for the velocity vector.  The last row is for setting the angular velocity.  If the node is to be defined with LCS, two comboboxes appear.  The one on the left, labeled "choose part", you select the part associated with node.  The right one, labeled chose LCS, select an LCS of the part chosen.  The node will have the position and orientation of the LCS chosen.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/nodes.JPG" width="300" height="450"><img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/nodes_LCS.JPG" width="300" height="450">




<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/RevolutePinIcon.svg" width="32" height="32">  The revolute pin command creates a revolute pin joint object. A dialog box opens to input the joint parameters.  A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the node for the revolving part.  The top right has a combobox for the link constraint. A constraint in Assembly4 is an alignment of local coordinate systems(LCS) of each link part.  It is stored as a property of the link part and has the information as the LCS attached by the link part and the LCS of another link part to which it is attached.  In the case of the revolute pin joint the grounded LCS is will likely in the Parent Assembly. The link constraint in the combobox will be listed as part linked by first and the part liked to second.  There are 2 radio buttons allowing you to chose the way The rotation axis is specified.   The method to directly input the axis is not implemented. The choice of choosing an axis of an LCS of the link constraint.  The axis of rotation is chosen in the combobox in the middle of he dialog box labeled "choose z axis from LCS". (In MBDyn revolute pin joint the rotation axis is the z axis.)  Press The OK button to save the joint.  The joint is stored as a object in the joint folder in the element folder in the model tree.  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/revolutepin_AS4.JPG" width="450" height="350">



<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/RevoluteHingeIcon.svg" width="32" height="32">  The revolute hinge command creates a revolute hinge joint object. A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the first node(node1) for the hinge.  The top right side there is a combobox to choose the second node(node2).  Just below the node comboboxes is a combobox for the link constraint. A constraint in Assembly4 is an alignment of local coordinate systems(LCS) of each link part.  It is stored as a property of the link part and has the information as the LCS attached by the link part and the LCS of another link part to which it is attached. The link constraint in the combobox will be listed as part linked by first and the part liked to second.  There are 2 radio buttons allowing you to chose the way The rotation axis is specified.   The method to directly input the axis is not implemented. The choice of choosing an axis of an LCS of the link constraint.  The axis of rotation is chosen in the combobox in the middle of he dialog box labeled "choose z axis from LCS". (In MBDyn revolute pin joint the rotation axis is the z axis.)  Press The OK button to save the joint.  The joint is stored as a object in the joint folder in the element folder in the model tree.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/revolutehinge_AS4.JPG" width="450" height="350">



<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/TotalPinJointIcon.svg" width="32" height="32">  The total pin joint command creates a total pin joint object.  A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the first node(node1) for the joint.  Just below the node  1 combobox is a combobox, labeled "node 1 LCS pos. offset and orient", to choose an LCS that defines the position offset and position orientation for node 1.  Below this is the comobox labeled, "node 1 LCS rotation orientation", to choose an LCS defining the rotation orientation for node 1.  To the left is a combobox labeled, "fixed LCS pos. offset and orient", to define a fixed position and position orientation, and another the comobox labeled, "fixed LCS rotation orientation", to choose an LCS defining the fixed rotation orientation.  There are 4 rows of three check boxes;  The first row indicates which axes the position relative to the node 1 position LCS chosen above is constrained.  If the box is checked, the node in that axis is constrained.  The next row is to impose a velocity of the axis checked. the axis for the position must not be checked.  The bottom two rows of check boxes are to constrain rotation and impose angular velocity in the directions of the node 1 LCS rotation orientation chosen. 
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/total_pin_joint.JPG" width="450" height="350">     




<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/TotalJointIcon.svg" width="32" height="32">  The total joint command creates a total joint object.  A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the first node(node1) for the joint.  Just below the node  1 combobox is a combobox, labeled "node 1 LCS pos. offset and orient", to choose an LCS that defines the position offset and position orientation for node 1.  Below this is the comobox labeled, "node 1 LCS rotation orientation", to choose an LCS defining the rotation orientation for node 1.  At the top right is a combobox where you choose the seond node(node2) for the joint.  Just below the node 2 combobox is a combobox, labeled "node 2 LCS pos. offset and orient", to choose an LCS that defines the position offset and position orientation for node 2.  Below this is the comobox labeled, "node 2 LCS rotation orientation", to choose an LCS defining the rotation orientation for node 2.  There are 4 rows of three check boxes;  The first row indicates which axes the position relative to the node 1 position LCS chosen above is constrained.  If the box is checked, the node in that axis is constrained.  The next row is to impose a velocity of the axis checked. the axis for the position must not be checked.  The bottom two rows of check boxes are to constrain rotation and impose angular velocity in the directions of the node 1 LCS rotation orientation chosen.   
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/total_joint.JPG" width="450" height="350">     



<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/WrtMBDynIcon.svg" width="32" height="32">  This command will write the MBDyn input file, and run the MBDyn simulation.  A dialog box opens for input of the file path and name of the MBDyn input file.  A the top is a Combobox where you select the solver. At this time MBDyn is the only one available.  select the check box to the right if you are using the Windows Linux Shell(WLS).  text fields is where you select the MBDyn input file.  In the top one type a file name for the MBDyn input file. If no extension is given, .mbd will be extended to the name in the text field.   The file path can be typed into the txt field labeled "path".  The brows button  opens a file dialog to select the directory the input file will be writen. The button labeled "write input file will write the MBDyn input file with the selected path and name.  The Buttons labeled "Run Simulation" will start the MBDyn simulation.  Open the file "_console.log" in the selected folder to see the output MBDyn writes to the console. Any errors MBDyn has will be there.  The output files MBDyn writes will be in the selected folder.
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/WriteInput.JPG" width="350" height="350">



 

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/postproc_icon.svg" width="32" height="32">  This command will start an animation of the FreeCAD model from the output of the MBDyn simulation.  A dialog box opens where you will select an MBDyn output file; the "Browse button will open a file dialog box allowing you to choose a file.  The "OK" button will start the animation.  Only the .mov file is used for the animation at this time.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/PostProcess.JPG" width="450" height="350">