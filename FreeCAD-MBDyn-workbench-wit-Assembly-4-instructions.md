Start with a FreeCAD model 

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/IVP_icon.svg" width="32" height="32">  This command will open a tabbed dialogbox.
* The first tab is for input of initial values and optionally the solver type.
* The gravity tab lets you set the gravity parameters both uniform and central
* The control data and force tabs are unused

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/initial_values.JPG" width="300" height="450">  <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/gravity.JPG" width="300" height="450">


<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/rigidbody_icon.svg" width="32" height="32">  This command creates a rigid body scripted object and a node object.
A dialog will open with a selection box with a list of linked objects in the FreeCAD model.  The node will have the position of the center of mass and orientation of the FreeCAD rotation of the solid. The Body will have a Mass given by the density times FreeCad Volume property of the solid (now density is hard coded to be .01 g/mm**3). The moment of inertia matrix is the density times the FreeCAD MatrixOfInertia property. 

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/reference.svg" width="32" height="32">  This command will create a scripted object for an MBDyn reference.  Top left combobox gives a list of existing references.  select the reference that the new reference is to refer. set reference to None if it is not to refer to an existing one. The three text field at the top are for the x, y,z position of the reference frame. With the comobox labeled orientation matrix type you set the orientation matrix type.  The choices for orientation matrix type are xy, xz,yz, matr, euler123, euler313, euler321, vector. The xy, xz ,yz are for when 2 rows of the orientation matrix input fields are set. The rows 1, 2, 3 for the x, y, z respectively are used. The matr type needs to have all 9 orientation matrix input fields need to be set.  The euler and vector orientation matrix types use only the first row of the orientation matrix input fields.  Only the input fields needed for the orientation type will be visible. The second to last row of input fields is for the velocity vector.  The last row is for setting the angular velocity.  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/struct_node_icon.svg" width="32" height="32">  The structural node command opens a dialog to input the parameters for a new structural node object. The combobox At the top allows you to choose the stuctural nod type.  The node types are static, dynamic and modal, The three text field at the top are for the x, y,z position of the node. With the comobox labeled orientation matrix type you set the orientation matrix type.  The choices for orientation matrix type are xy, xz,yz, matr, euler123, euler313, euler321, vector. The xy, xz ,yz are for when 2 rows of the orientation matrix input fields are set. The rows 1, 2, 3 for the x, y, z respectively are used. The matr type needs to have all 9 orientation matrix input fields need to be set.  The euler and vector orientation matrix types use only the first row of the orientation matrix input fields.  Only the input fields needed for the orientation type will be visible. The second to last row of input fields is for the velocity vector.  The last row is for setting the angular velocity.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/nodes.JPG" width="300" height="450">




<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/RevolutePinIcon.svg" width="32" height="32">  The revolute pin command creates a revolute pin joint object. A dialog box opens to input the joint parameters.  A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the node for the revolving part.  The top right has a combobox for the link constraint. A constraint in Assembly4 is an alignment of local coordinate systems(LCS) of each link part.  It is stored as a property of the link part and has the information as the LCS attached by the link part and the LCS of another link part to which it is attached.  In the case of the revolute pin joint the grounded LCS is will likely in the Parent Assembly. The link constraint in the combobox will be listed as part linked by first and the part liked to second.  there are 2 radio buttons allowing you to chose the way The rotation axis is specified.   The method to directly input the axis is not implemented. The choice of choosing an axis of an LCS of the link constraint.  The axis of rotation is chosen in the combobox in the middle of he dialog box labeled "choose z axis from LCS". (In MBDyn revolute pin joint the rotation axis is the z axis.)  Press The OK button to save the joint.  The joint is stored as a object in the joint folder in the element folder in the model tree.  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/revolutepin_AS4.JPG" width="450" height="350">



<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/RevoluteHingeIcon.svg" width="32" height="32">  The revolute hinge command creates a revolute hinge joint object. A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the first node(node1) for the hinge.  The top right side there is a combobox to choose the second node(node2).