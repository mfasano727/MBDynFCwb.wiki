**Note:** If you use MBDyn workbench for the first time make sure you have properly define a solver by follow those [**instructions**](https://github.com/mfasano727/MBDynFCwb/wiki/Setup)\
**Note:** Each time [workbench name] apears you should activate it.  
**Note:** Note that freecad use unit for a lot of stuff (position, mass,...). However, mbdyn workbench does not use unit at the moment so input value should be chosen accordingly to your freecad model.
 
**Problem description:**  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/Dble_Pend_Desc.png" width="200" height="200">

# A. ASSEMBLY CREATION
**I. Create the template assembly [Assembly4 workbench].**

1. Create a new FreeCAD file.  
1. Create an Assembly using Assembly4 "**create Assembly**" command.\
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Model.svg" width="18" height="18"> The new object is automatically called "Model".
1. Create a Part using Assembly4 "**create part**" command.\
    1. <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Part.svg" width="18" height="18"> Call it "rod".\
        A new part will be in the Parts group at the top of the model tree.  
select the part "rod".  Make sure the "rod" is in bold type to be sure it is selected.  
    1. <img src=https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Body.svg width="18" height="18"> creates a body in the part "crank". 

**II. Create the rod geometry [Part design workbench].**  
1. double click the body in part "rod" and the task pannel will show.
1. select create sketch.
1. create a sketch in the xy plane.  
1. Draw a square 10mm by 10mm and constrain it so a lower left corner of the square is at the origin.  
1. **Pad** the square sketch in the positive z direction 100mm.  
1. If the new Body is not included in the Rod part, drag and drop it to the rod part.

**III. Place parts in the assembly [Assembly4 workbench].**
1. Creation of LCS "LCS_1
    1. Select the rod part in the model tree.  
    1. Create local coordinate system(LCS) using the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/CoordinateSystem.svg" width="18" height="18">.\
         It will prompt for a name, call it "LCS_1".  
    1. Change the position/orientation of the LCS
        * Right click on LCS_1 and select **edit datum** in the popup menu.   
        * Select a reference with the **selection...** button:  Select the face of the rod at the xy plane in the view screen.  
            In the text field to the right of the button it will say something like "Pad:Face5".  
        * The LCS_1 should be positioned at the origin.   
        * To center it on the face selected, change the Attachment Offsets at the bottom of the task panel.  
        * Change the text field labeled "In x-direction" to 5.0 mm and the text field labeled "In y-direction" to -5.0 mm.  
        * Change the rotation about the appropriate axis so its orientation matches the global orientation. Rotate about x 180deg.    
        * Click OK button at the top of the task panel to finish.\
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/edit_LCS_1.JPG" width="400" height="500">

1. Creation of LCS "LCS_2
    * Follow the previous step (reference = end face of the rod("Pad:Face6"),"In x-direction" = 5.0 mm, "In y-direction" = 5.0 mm).  
    *  No need to change the rotation about any axis so its orientation matches the global orientation.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/edit_LCS_2.JPG" width="400" height="500">

**IMPORTANT:** At this point you need to Save the file, I called it "pend", close it and reopen the file. Don't skip this step. App::Link feature needs this.  


**IV. Build the assembly [Assembly4 workbench].**  
1. with the **Model** selected, create another LCS named "**LCS_gnd**"
    * edit the LCS:
        * reference=LCS_Origin (can be selected from the model tree)
        * "In x-direction" = 5.0 mm "In y-direction" = 5.0 mm
        *  No need to change the rotation about any axis so its orientation matches the global orientation.
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/edit_LCS_gnd.JPG" width="400" height="500">  

1. Insert a part in the assembly using the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Link_Part.svg" width="18" height="18">.  
    *  In the task panel there is a list of parts available. Select to highlight rod listed as "pend#rod".  
    *  Name the link in the field at the bottom of the task panel. call it "rod1".  
       Attach the link with the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Place_Link.svg" width="18" height="18">  
    *  In the task panel. at the top there is a text field with "rod1" in it.  
    *  Below that is a combobox. pull down the list and select "Parent Assembly".  
    *  On the left there is a list of of LCSs associated with rod1. select "LCS_1".  
    *  On the right there is a list of of LCSs associated with the parent assembly. select "LCS_gnd".  
    *  Click OK button at the top of the task panel to finish.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/place_link1.JPG" width="400" height="500">  

2. Place the part **rod1** by editing the Attachment Offset property.   
    *  In the property view panel double click the "**...**" to the right of the Attachment Offset property.  
    *  The task panel will show a placement editor.  
    *  In the field labeled "around y-axis:", type "30.0" to have it rotate 30 degrees around the y-axis.   
    *  Click OK button at the top of the task panel to finish.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/prop_view.png" width="400" height="500"> <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/attach_offset.JPG" width="400" height="500">  

1. Insert/Place another part following the previous steps with the folowwing parameters:
    * Name: rod2
    * Parent part: rod1
    * LCS Part: LCS_1
    * LCS Parent: LCS_2
    * "around y-axis:" = "**50.0**"  


***
# B. MBDYN MODEL CREATION
**I. MBDyn Tree view model creation [MBDyn Workbench]**       
1. Create an MBDyn model with the **create tree layout** command <img src="https://github.com/mfasano727/MBDynFCwb/blob/asm4/icons/MBDyn_Tree_cmd.svg" width="18" height="18">.  
There are groups created called "References", "Nodes", "Bodies", and "Elements".  In the Reference group is an object "global_reference". In the Elements group are three groups called "Bodies", "Joints", "Loads", "Drive_callers" and "Simulations".  
2. Create a new simulation with the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/MBDyn_AddSim_cmd.svg" width="18" height="18">.  
A tabbed dialog box will open. The "Genera tabb will allow you to give the simulation a name. The "Problem" tab allows you to input initia values for the simulation. set the values bellow.
    *  Set the Initial Time to 0.0.   
    *  Set the Final Time to 30.0.  
    *  Set the Time Step to 0.10.  
    *  Set the Max Iterations to 4.  
    *  Set the Tolerance to 0.001.  
    *  Set the Der. Tolerance to .005.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/sim_gen.JPG" width="400" height="500"> <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/sim_IVP.JPG" width="400" height="500">    

3. Add gravity by selecting the **Add gravity command**  
    *  Click the **Set Initial Values** Button. This creates a group called MBDyn in the model tree.  
    *  Go to the Gravity tab in the Configure MBDyn dialog box.  
    *  Check the Add Gravity checkbox.  
    *  Select Uniform in the combobox to set to uniform gravity. 
    *  Put a value of **9.810**
    *  In the Direction group set X: to 0, Y: to 0, and Z: to 1.  
    *  Click the **Set Gravity** button.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/set_IVP.JPG" width="400" height="500"> <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/sim_IVP.JPG" width="400" height="500">  

At this point in the MBDyn group has an objects "integration method", "initial values", and "gravity".  There are groups called "References", "Nodes", "Bodies", and "Elements".  In the Reference group is an object "global_reference". In the Elements group are three groups called "Bodies", "Joints", and "Forces".

**II. Create the MBDyn model[MBDyn Workbench]**  
1. Create a body element for the **rod1** with the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/rigidbody_icon.svg" width="18" height="18">.   
    *  Choose "rod1" in the combobox.  
    *  Set the density to 0.01.  
    *  Click OK to create a body element and a node at the center of mass of rod1.  
2. Create another body element for the **rod2**
3. Create a revolute pin joint with the command<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/RevolutePinIcon.svg" width="18" height="18">.     
    *  In the combobox labeled "node" select "rod1|cm".  
    *  Select the link constraint "rod1#LCS_1 to Parent Assembly#LCS_gnd".  
    *  Choose the radio button labeled "choose LCS axis for rotation".  
    *  Select "rod1#LCS_1 y" in the combobox labeled "choose Z axis from LCS".  
    *  Click OK to finish.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/rev_pin.JPG" width="500" height="400">  

4. Create a revolute hinge joint with the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/RevoluteHingeIcon.svg" width="18" height="18">.     
    *  In the combobox labeled "node 1" select "rod1|cm".  
    *  In the combobox labeled "node 2" select "rod2|cm".  
    *  Select the link constraint "rod2#LCS_1 to rod1#LCS_2".  
    *  Choose the radio button labeled "choose LCS axis for rotation".  
    *  Select "rod2#LCS_1 y" in the combobox labeled "choose Z axis from LCS".  
    *  Click OK to finish.      
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/rev_hinge.JPG" width="500" height="400">

**III. Running the simulation[MBDyn Workbench]**  
Create the MBDyn input file with the **write MBDyn input** command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/WrtMBDynIcon.svg" width="18" height="18">.  
    *  [Mandatory] Choose MBDyn fo the solver.  
    *  Give the input file a name.  Call it "**pend_hinge_input**". An extension .mbd will be added automatically.  
    *  Set the path for **working directory**.  The "Browse" button will open a select folder dialog.   
    *  Press the "**Write Input File**" button.  
    *  Press the "**run simulation**" button to run MBDyn.  
    *  Open the file "_console.log" in the selected folder to see the output MBDyn writes to the console. Any errors MBDyn has will be there.  
    *  The output files MBDyn writes will be in the selected folder.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/write_input.JPG" width="500" height="400">

**IV. Post Processing[MBDyn Workbench]**  
Start post processing with the command <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/postproc_icon.svg" width="18" height="18">.     
    *  Press the "**select output**" button and a select file dialog will open.  
    *  Select one of the MBDyn output files. choose "**pend_hinge_input.mov**".  
    *  Click OK to start the animation.  
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/post_process.JPG" width="500" height="400">
    



    


    


        









