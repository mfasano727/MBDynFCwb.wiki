Welcome to the MBDynFCwb wiki!

This workbench will create FreeCAD scripted objects to store parameters for elements of an MBDyn simulation input file.  The input file can be written from the parameters stored in the scripted objects.  

NOTE:  Vectors are stored as FreeCAD vectors. 3 X 3 matracies are stored as a list of 3 FreeCAD vectors.  Orientation matracies are stored as 3 FreeCAD vectors even though sometimes only 1 or 2 are needed.  



instructions

open the MBDyn work bench

open a FreeCAD model

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/IVP_icon.svg" width="32" height="32">  This command will open a tabbed dialogbox.
* The first tab is for input of initial values and optionally the solver type.
* The gravity tab lets you set the gravity parameters both uniform and central
* The control data and force tabs are unused

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/initial_values.JPG" width="300" height="450">  <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/gravity.JPG" width="300" height="450">

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/rigidbody_icon.svg" width="32" height="32">  This command creates a rigid body scripted object and a node object.
A dialog will open with a selection box with a list of solid objects in the FreeCAD model.  The node will have the position of the center of mass and orientation of the FreeCAD rotation of the solid. The Body will have a Mass given by the density times FreeCad Volume property of the solid (now density is hard coded to be .01 g/mm**3). The moment of inertia matrix is the density times the FreeCAD MatrixOfInertia property.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/reference.svg" width="32" height="32">  This command will create a scripted object for an MBDyn reference.  Top left combobox gives a list of existing references.  select the reference that the new reference is to refer. set reference to None if it is not to refer to an existing one. The three text field at the top are for the x, y,z position of the reference frame. With the comobox labeled orientation matrix type you set the orientation matrix type.  The choices for orientation matrix type are xy, xz,yz, matr, euler123, euler313, euler321, vector. The xy, xz ,yz are for when 2 rows of the orientation matrix input fields are set. The rows 1, 2, 3 for the x, y, z respectively are used. The matr type needs to have all 9 orientation matrix input fields need to be set.  The euler and vector orientation matrix types use only the first row of the orientation matrix input fields.  Only the input fields needed for the orientation type will be visible. The second to last row of input fields is for the velocity vector.  The last row is for setting the angular velocity.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/reference.JPG" width="300" height="450">


<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/struct_node_icon.svg" width="32" height="32">  The structural node command opens a dialog to input the parameters for a new structural node object. The combobox At the top allows you to choose the stuctural nod type.  The node types are static, dynamic and modal, The three text field at the top are for the x, y,z position of the node. With the comobox labeled orientation matrix type you set the orientation matrix type.  The choices for orientation matrix type are xy, xz,yz, matr, euler123, euler313, euler321, vector. The xy, xz ,yz are for when 2 rows of the orientation matrix input fields are set. The rows 1, 2, 3 for the x, y, z respectively are used. The matr type needs to have all 9 orientation matrix input fields need to be set.  The euler and vector orientation matrix types use only the first row of the orientation matrix input fields.  Only the input fields needed for the orientation type will be visible. The second to last row of input fields is for the velocity vector.  The last row is for setting the angular velocity.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/nodes.JPG" width="300" height="450">


<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/RevolutePinIcon.svg" width="32" height="32">  The revolute pin command creates a revolute pin joint object. A dialog box opens to input the joint parameters.  At the top is a combobox where you choose the node for the revolving part.  On the left are fields to input the position relative to the node, and the orientation matrix relative to the node.  The three text field at the top left are for the x, y,z position relative to the node. The orientation matrix has to be relative to the node and the Z axis has to be axis of rotation. 
 With the comobox labeled orientation matrix type you set the orientation matrix type.  The choices for orientation matrix type are xy, xz,yz, matr, euler123, euler313, euler321, vector. The xy, xz ,yz are for when 2 rows of the orientation matrix input fields are set. The rows 1, 2, 3 for the x, y, z respectively are used. The matr type needs to have all 9 orientation matrix input fields need to be set.  The euler and vector orientation matrix types use only the first row of the orientation matrix input fields.  Only the input fields needed for the orientation type will be visible.  The right side is for input the position and orientation for the fixed part of the joint.  It needs to be in the absolute reference frame and the z axis is the axis of revolution.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/revolutepin.JPG" width="450" height="450">


<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/RevoluteHingeIcon.svg" width="32" height="32">  The revolute hinge command creates a revolute hinge joint object. A dialog box opens to input the joint parameters.  At the top left is a combobox where you choose the first node(node1) for the hinge.  On the left are fields to input the position relative to node1, and the orientation matrix relative to node1.  The three text field at the top left are for the x, y,z position relative to node1. The orientation matrix has to be relative to node1 and the Z axis has to be axis of rotation. 
 With the comobox labeled orientation matrix type you set the orientation matrix type.  The choices for orientation matrix type are xy, xz,yz, matr, euler123, euler313, euler321, vector. The xy, xz ,yz are for when 2 rows of the orientation matrix input fields are set. The rows 1, 2, 3 for the x, y, z respectively are used. The matr type needs to have all 9 orientation matrix input fields need to be set.  The euler and vector orientation matrix types use only the first row of the orientation matrix input fields.  Only the input fields needed for the orientation type will be visible.  The top right side there is a combobox to choose the second node(node2).  There are input fields on the right to input the position and orientation for node2 of the joint.  It needs to be in the  reference frame of node2 and the z axis is the axis of revolution.

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/screenshots/revolutehinge.JPG" width="450" height="450">