This tutorial shows how to create a FreeCAD model of a slide crank mechanism using the Assembly 4 workbench.  An MBDyn multibody dynamics model will be made with the FreeCAD MBDyn workbench.   An MBDyn simulation of the mechanism is run, and an animation from post processing of the MBDyn simulation output is run. 
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/slide_crank.JPG" width="600" height="300">

# A. MODEL CREATION
**I. Create the template assembly [Assembly4 workbench].**
1. Create a new FreeCAD file.  
1. Create an Assembly using Assembly4 "**create Assembly**" command.\
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Model.svg" width="18" height="18"> The new object is automatically called "Model".  

# B. PART CREATION
**II. Create a Part using Assembly4 "**create part**" command.**
1. <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Part.svg" width="18" height="18"> Call it "crank".\
        command creates a new part in the Parts group at the top of the model tree.  
select the part "crank".  Make sure the "crank" is in bold type to be sure it is selected.  
1. <img src=https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Body.svg width="18" height="18"> creates a body in the part "crank".

**III. Create the crank geometry [Part design workbench].**  
1. double click the body in part "crank" and the task panel will show. Part Design workbench will be activated
1. select create sketch.
1. create a sketch in the xz plane.  
1. Draw a rectangle 5mm by 10mm and constrain it so a long side is centered on the x-axis and on the x-axis.
1. Make the rectangle so it is on the z negative side of the x axis.
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/sketch_rec_crnk.JPG" width="500" height="300">

1. Pad the rectangular sketch in the positive y direction 30mm.  
1. If the new Body is not included in the crank part, drag and drop it to the crank part.
1. With the body selected, create a sketch in the xy plane.
1. In the sketch create 2 circles 2mm radius along the y axis 4mm and 26mm from the origin.
1. exit the sketcher and create a pocket from the sketch.  Choose symmetric to plane and through all for the pocket.

**IV. Create the Local Coordinate Systems for the crank part [Assembly4 workbench].**
1. Creation of LCS "LCS_crnk_1"
    1. activate the Assembly 4 workbench  
    1. Select the crank part in the model tree.  
    1. Create local coordinate system(LCS) using the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/CoordinateSystem.svg" width="18" height="18">.\
         It will prompt for a name, call it "LCS_crnk_1".  
    1. Change the position/orientation of the LCS
        * Right click on LCS_crnk_1 and select **edit datum** in the popup menu.   
        * Select a reference with the **selection...** button:  Select the edge on the XY plane of the hole closest to the origin. In the text field to the right of the button it will say something like "Pocket:Edge5".  
        * The LCS_crnk_1 should be positioned in the middle of the edge of the hole. Note the edge highlighted green in picture below.
        * set the Attachment offset "Around the Z-axis" to -90 deg. so its orientation matches the global orientation.     
        * Click OK button at the top of the task panel to finish.\
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/LCS_crnk_1.JPG" width="800" height="500">


1. Creation of LCS "LCS_crnk_2"
    1.  Follow the previous step (reference = edge on the XY plane of the hole far from the origin ("Pocket:Edge6")
    1.  set the Attachment offset "Around the Z-axis" to -90 deg. so its orientation matches the global orientation.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/LCS_crnk_2.JPG" width="400" height="500">

**V. Create another Part using Assembly4 "**create part**" command.**
1. set the crank part visibility to false to hide the part.
1. <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Part.svg" width="18" height="18"> Call it "conn".\
        A new part will be in the Parts group at the top of the model tree.  
select the part "conn".  Make sure the "conn" is in bold type to be sure it is selected.  
1. <img src=https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Body.svg width="18" height="18"> creates a body in the part "conn".

**VI. Create the conn geometry [Part design workbench].**  
1. double click the body in part "conn" and the task panel will show.
1. select create sketch.
1. create a sketch in the xz plane.  
1. Draw a rectangle 5mm by 10mm and constrain it so a long side is centered on the x-axis and on the x-axis.  
1. Make the rectangle so it is on the z positive side of the x-axis.
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/sketch_rec_conn.JPG" width="500" height="300">
1. **Pad** the rectangular sketch in the positive y direction 100mm.  
1. If the new Body is not included in the conn part, drag and drop it to the conn part.
1. With the body selected, create a sketch in the XY plane.
1. In the sketch create 2 circles 2mm radius along the y axis 4mm and 96mm from the origin.
1. exit the sketcher and create a pocket from the sketch.  Choose symmetric to plane and through all for the pocket.

**VII. Create the Local Coordinate Systems for the conn part [Assembly4 workbench].**
1. Creation of LCS "LCS_conn_1"
    1. activate the Assembly 4 workbench
    1. Select the conn part in the model tree.  
    1. Create local coordinate system(LCS) using the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/CoordinateSystem.svg" width="18" height="18">.\
         It will prompt for a name, call it "LCS_conn_1".  
    1. Change the position/orientation of the LCS
        * Right click on LCS_conn_1 and select **edit datum** in the popup menu.   
        * Select a reference with the **selection...** button:  Select the edge offset from the XY plane of the hole closest to the origin. In the text field to the right of the button it will say something like "Pocket001:Edge18".  
        * The LCS_conn_1 should be positioned at the middle of the hole edge.
        * set the Attachment offset "Around the Z-axis" to -90 deg. so its orientation matches the global orientation.             
        * Click OK button at the top of the task panel to finish.\
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/LCS_conn_1.JPG" width="800" height="500">

1. Creation of LCS "LCS_conn_2"
    1.  Follow the previous step (reference = edge offset from the XY plane of the hole far from the origin ("Pocket001:Edge16")
    1.  set the Attachment offset "Around the Z-axis" to -90 deg. so its orientation matches the global orientation.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/LCS_conn_2.JPG" width="400" height="500">

**VIII. Create another Part using Assembly4 "**create part**" command.(Assembly 4 workbench)**
1. Set the visability of the conn part to hide it.
1. <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Part.svg" width="18" height="18"> Call it "slide".\
        A new part will be in the Parts group at the top of the model tree.  
select the part "slide".  Make sure the "slide" is in bold type to be sure it is selected.  
1. <img src=https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Body.svg width="18" height="18"> creates a body in the part "slide".

**IX. Create the slide geometry [Part design workbench].**  
1. double click the body in part "slide" and the task panel will show.
1. Select create sketch.
1. create a sketch in the xz plane.  
1. Draw a rectangle 5mm by 15mm and constrain it so a long side is centered on the x axis and on the x axis.
1. Make the rectangle so it is on the z negative side of the x-axis.
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/sketch_rec_slide.JPG" width="500" height="300">  
1. **Pad** the rectangular sketch in the positive y direction 25mm.  
1. If the new Body is not included in the slide part, drag and drop it to the slide part.
1. With the body selected, create a sketch in the XY plane.
1. In the sketch create a circle with 2mm radius along the y axis 4mm from the origin.
1. exit the sketcher and create a pocket from the sketch.  Choose symmetric to plane and through all for the pocket.

**X. Create the Local Coordinate Systems for the slide part [Assembly4 workbench].**
1. Creation of LCS "LCS_slide_1"
    1. activate the Assembly 4 workbench 
    1. Select the slide part in the model tree.  
    1. Create local coordinate system(LCS) using the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/CoordinateSystem.svg" width="18" height="18">.\
         It will prompt for a name, call it "LCS_slide_1".  
    1. Change the position/orientation of the LCS
        * Right click on LCS_slide_1 and select **edit datum** in the popup menu.   
        * Select a reference with the **selection...** button:  Select the edge on the XY plane of the hole. In the text field to the right of the button it will say something like "Pocket002:Edge5".  
        * The LCS_slide_1 should be positioned at the middle of the hole edge.
        * set the Attachment offset "Around the Z-axis" to -90 deg. so its orientation matches the global orientation.             
        * Click OK button at the top of the task panel to finish.\
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/LCS_slide_1.JPG" width="800" height="500">

**IMPORTANT:** At this point you need to Save the file, I called it "slide_crank", close it and reopen the file. Don't skip this step. App::Link feature needs this.  

# C. ASSEMBLY CREATION  
**I. Build the assembly [Assembly4 workbench].**
1. with the **Model** selected, create another LCS named "**LCS_gnd**"
    1. edit the LCS:
        * reference=LCS_Origin (can be selected from the model tree)
        *  No need to change the rotation about any axis so its orientation matches the global orientation.
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/LSC_gnd.JPG" width="400" height="500">

**II. Add crank part.**
1. Insert the crank part in the assembly using the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Link_Part.svg" width="18" height="18">. 
    1.  In the task panel there is a list of parts available. Select to highlight rod listed as "slide_crank#crank".  
    1.  Name the link in the field at the bottom of the task panel. call it "crank001".  
       Attach the link with the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Place_Link.svg" width="18" height="18">  
    1.  In the task panel. at the top there is a text field with "crank001" in it.  
    1.  Below that is a combobox labeled "attached to". pull down the list and select "Parent Assembly".  
    1.  On the left there is a list of of LCSs associated with crank001. select "LCS_crnk_1".  
    1.  On the right there is a list of of LCSs associated with the parent assembly. select "LCS_gnd".  
    1.  Click OK button at the top of the task panel to finish.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/place_crank.JPG" width="400" height="500">

1. Place the part **crank001** by editing the Attachment Offset property.   
    1.  In the property view panel double click the "**...**" to the right of the Attachment Offset property.  
    1.  The task panel will show a placement editor.  
    1.  See that the translation fields and rotation fields are a 0.0   
    1.  Click OK button at the top of the task panel to finish.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/prop_view.png" width="400" height="500"> <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/crank_attach.JPG" width="400" height="500">   

**III Add conn part.**
1. Insert the conn part in the assembly using the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Link_Part.svg" width="18" height="18">.
    1.  In the task panel there is a list of parts available. Select to highlight rod listed as "slide_crank#conn".  
    1.  Name the link in the field at the bottom of the task panel. call it "conn001".  
       Attach the link with the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Place_Link.svg" width="18" height="18">  
    1.  In the task panel. at the top there is a text field with "conn001" in it.  
    1.  Below that is a combobox labeled "attached to". pull down the list and select "crank001".  
    1.  On the left there is a list of of LCSs associated with conn001. select "LCS_conn_1".  
    1.  On the right there is a list of of LCSs associated with the crank001. select "LCS_crank_1".  
    1.  Click OK button at the top of the task panel to finish.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/place_conn.JPG" width="400" height="500">  

1. Place the part **conn001** by editing the Attachment Offset property.   
    1.  In the property view panel double click the "**...**" to the right of the Attachment Offset property.  
    1.  The task panel will show a placement editor.  
    1.  See that the translation fields are a 0.0   
    1.  Set the field labeled "Around z-axis:" to 10.0 deg
    1.  Click OK button at the top of the task panel to finish.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/prop_view.png" width="400" height="500"> <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/conn_attach.JPG" width="400" height="500">   

**III Add slide part.**
1. Insert the slide part in the assembly using the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Link_Part.svg" width="18" height="18">.
    1.  In the task panel there is a list of parts available. Select to highlight rod listed as "slide_crank#slide".  
    1.  Name the link in the field at the bottom of the task panel. call it "slide001".  
       Attach the link with the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Place_Link.svg" width="18" height="18">  
    1.  In the task panel. at the top there is a text field with "slide001" in it.  
    1.  Below that is a combobox labeled "attached to". pull down the list and select "conn001".  
    1.  On the left there is a list of of LCSs associated with conn001. select "LCS_slide_1".  
    1.  On the right there is a list of of LCSs associated with the conn001. select "LCS_conn_2".  
    1.  Click OK button at the top of the task panel to finish.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/place_slide.JPG" width="400" height="500">  

1. Place the part **slide001** by editing the Attachment Offset property.   
    1.  In the property view panel double click the "**...**" to the right of the Attachment Offset property.  
    1.  The task panel will show a placement editor.  
    1.  See that the translation fields are a 0.0   
    1.  Set the field labeled "Around z-axis:" to -10.0 deg
    1.  Click OK button at the top of the task panel to finish.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/prop_view.png" width="400" height="500"> <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/slide_attach.JPG" width="400" height="500">   

# D. MBDyn MODEL CREATION
**I Create model tree.**
1. Activate the MBDyn workbench.
1. create the MBBDyn model tree using the command  <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/MBDyn_Tree_cmd.svg" width="18" height="18">.
    1.  A group called MBDyn_Workbench will appear in the FreeCAD model tree

**II Create ramp drive caller object**
1. Create the ramp drive caller using the command. <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/rampdriveIcon.svg" width="18" height="18">
    1.  Set the slope to 2.0
    1.  set initial time to 0.0
    1.  Set final time to 1.0
    1.  Set initial value to 0.0
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/ramp_dia.JPG" width="500" height="500">

**III  Create body and node objects.**
1.  Create the body and node objects for the crank using the command. <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/rigidbody_icon.svg" width="18" height="18">
    1.  Choose part crank001 from the combobox.
    1.  Set the density to 0.01 g/mm.
    1.  Select OK to create the body object and node at the center of mass of the crank part.
1.  Create the body and node objects for the connecting rod using the command. <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/rigidbody_icon.svg" width="18" height="18">
    1.  Choose part conn001 from the combobox.
    1.  Set the density to 0.01 g/mm.
    1.  Select OK to create the body object and node at the center of mass of the conn001 part.
1.  Create the body and node objects for the slide using the command. <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/rigidbody_icon.svg" width="18" height="18">
    1.  Choose part slide001 from the combobox.
    1.  Set the density to 0.01 g/mm.
    1.  Select OK to create the body object and node at the center of mass of the slide001 part.
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/body_dia.JPG" width="500" height="400">

**IV  Create static node objects.** 
1.  Create structural node with the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/struct_node_icon.svg" width="18" height="18">
    1.  select "static" from the combobox labeled "structural node type"
    1.  select "select LCS" from the combobox labeled "choose input method"
    1.  select "Parrent Assembly" from the combobox labeled "choose part"
    1.  select "LCS_gnd" from the combobox labeled "choose LCS" 
    1.  Select OK button to create node.
    1.  This will be at the pivot of the crank.
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/struct_node_dia.JPG" width="400" height="500">  

**V create clamp joint**  
1.  Create clamp joint using the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/clamp_icon.svg" width="18" height="18">.   
    1.  Select Model|LCS_gnd from the "node 1" comobox  
    1.  select "LCS_gnd" in the combobox labeled "node 1 LCS"
    1.  Select OK button to create joint.
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/clamp.JPG" width="600" height="500">  

**VI  Create axial Rotation joint**
1.  Create axial rotation joint using the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/axialrotIcon.svg" width="18" height="18">. 
    1.  Select crank001|cm from the "node 1" comobox
    1.  Select Model|LCS_gnd from the "node 2" comobox
    1.  Select "crank001#LCS_crk_1 to Parrent Assembly#LCS_gnd" from "link constraint" combobox
    1.  Select "choose LCS for axial rotation" radio button.  
    1.  Select "crank001|LCS_crk_1 z" from "Choose Z axis from LCS" combobox to assign axis of rotation.
    1.  Select "ramp_1" from the "choose drive caller" combobox to set drive caller
    1.  Select OK button to create axial rotation joint.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/rev_rotation.JPG" width="600" height="500">  

**VII Create revolute hinge between the crank and conn parts**    
1.  Create revolute hinge joint between the crank and conn parts using the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/RevoluteHingeIcon.svg" width="18" height="18">. 
    1.  Select crank001|cm from the "node 1" comobox
    1.  Select conn|cm from the "node 2" comobox
    1.  Select "conn001#LCS_conn_2 to crank001#LCS_crk_2" from "link constraint" combobox
    1.  Select "choose LCS for axial rotation" radio button.  
    1.  Select "conn001|LCS_conn_1 z" from "Choose Z axis from LCS" combobox to assign axis of rotation.
    1.  Select OK button to create revolute hinge joint.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/rev_hinge.JPG" width="600" height="500">  
**VIII  Create inline joint**  
1. Create inline joint between the slide part and the ground(LCS_grnd) with the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/inline_icon.svg" width="18" height="18">.
    1.  select "slide001|cm" in the combobox labeled "node1"
    1.  select "Model|LCS_gnd" in the combobox labeled "node2"
    1.  select "slide_LCS_1" in the combobox labeled "node 1 LCS pos"
    1.  select "LCS_gnd" in the combobox labeled "node 2 LCS pos"
    1.  select "node 1 LCS axis" combobox labeled "how to define line direction". A new combobox labeled "node 1 LCS axis" appears
    1.  select "Y" in the combobox labeled "node 1 LCS axis"
    1.  click the OK button to create the inline joint.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/inline_slide_grd.JPG" width="600" height="500">  
**Ix  Create a prismatic joint**  
1.  Create a prismatic joint between the slide part and the ground(LCS_grnd) with the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/prismatic_icon.svg" width="18" height="18">.
    1.  select "slide001|cm" in the combobox labeled "node1"
    1.  select "Model|LCS_gnd" in the combobox labeled "node2"
    1.  click the OK button to create the prismatic joint.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/prismatic.JPG" width="600" height="500">  
**X Create inline joint**  
1. Create inline joint between the conn part and the slide with the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/inline_icon.svg" width="18" height="18">.
    1.  select "conn001|cm" in the combobox labeled "node1"
    1.  select "slide001|cm" in the combobox labeled "node2"
    1.  select "conn_LCS_2" in the combobox labeled "node 1 LCS pos"
    1.  select "slide_LCS_1" in the combobox labeled "node 2 LCS pos"
    1.  select "node 1 LCS axis" combobox labeled "how to define line direction". A new combobox labeled "node 1 LCS axis" appears
    1.  select "Z" in the combobox labeled "node 1 LCS axis".
        *  The inline joint with the  Z direction as the line of motion is used to reduce the constraints.
        *  The parts are already constrained to the xz plain. This way the model is not over constrained.
    1.  click the OK button to create the inline joint.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/inline_conn_slide.JPG" width="600" height="500">
# E. RUNNING THE SIMULATION AND POST PROCESSING
1.  Set up the simulation using the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/MBDyn_AddSim_cmd.svg" width="18" height="18">.
    1.  In the "Edit Simulation dialog box select the "General" tab.
        *    give the simulation the name "slide_tut"
        *    select an appropriate directory for the working directory.
    1.  In the "Edit Simulation dialog box select the "Problem" tab.
        *  Set the Initial Time to "0.0"
        *  Set the Final Time to "10.0"
        *  Set the Time Step to "0.1"
        *  Set the check box to enable editing Max Iterations, and set it to "6"
        *  Set the check box to enable editing Tolerance, and set it to ".001"
        *  Set the check box to enable editing Derivative Tolerance, and set it to ".05"
        *  Click the OK button to create the new simulation.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/sim_setup_gen.JPG" width="400" height="500"> <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/sim_setup_prob.JPG" width="400" height="500">
1.  Run the simulation.
    1.  Double click the "slide_tut simulation in the FreeCAD model tree to select it.
    1.  Run the simulation with command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/WrtMBDynIcon.svg" width="18" height="18">.
        *  press the run simulation button in the dialog to start the simulation.
    1.  Check the run by opening the file "_console.log" in the working directory with a text editor.
        *  If the run was successful the last line in the file will say "MBDyn terminated normally"
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/run_sim.JPG" width="550" height="500"> 
1.  Start Post Processing with the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/postproc_icon.svg" width="18" height="18">.
    1.  Press the "select output" button in the dialog box.
    1.  A get file dialog box will open. Selict the MBDyn output file "slide_tut.mov"
    1.  Press the OK button to start the animation of the model.
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/slide%20tutorial/postproc.JPG" width="600" height="400">