
**Set up the workbench**

You will need FreeCAD v0.19.?  
From Github go to the MBDynFCwb repository.    
https://github.com/mfasano727/MBDynFCwb  
go to the asm4 branch of the repository. It is the default branch.   
Download the zip file. Extract the files.    
Open the folder "MBDynFCwb-asm4" in it is another folder named "MBDynFCwb-asm4"   
move this folder to the Mod folder of FreeCAD.   
Start FreeCAD. 
Activate the MBDyn workbench.  
Go on the preference page by selecting the edit menu and choose "preferences".   
Scroll down on the left panel and select MBDyn.     
Go to the solver tab on the right panel.  
Give a name to your solver and add the path of the MBDyn executable(including binary) then click the + button.  
Select the default solver Leave the "use wsl" unchecked.  
Accept the modification (ok or apply).  



**Create a Part in the assembly.**  
If you don't have Assembly4 use the add-on manager to install the Assembly4 workbench.  
Create a new FreeCAD file.  
Activate the Assembly4 workbench.  
create an Assembly using Assembly4 create Assembly command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Model.svg" width="18" height="18"> The new object is automatically called "Model".  
create a Part using Assembly4 create part command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Part.svg" width="18" height="18"> Call it "rod". A new part will be in the Parts group at the top of the model tree.  
select the part "rod".   
activate the part design workbench.  
create a sketch in the xy plane.  
draw a square 10mm by 10mm and constrain it so a lower left corner of the square is at the origin.  
pad the square sketch in the positive z direction 100mm.  
activate the assembly4 workbench.  
select the rod part in the model tree.  
Create local coordinate system(LCS) using the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/CoordinateSystem.svg" width="18" height="18"> It will prompt for a name. call it "LCS_1".  
Right click on LCS_1 and select edit datum.   
*     In the task panel a button at the top left will say selecting.  
*     You will select a reference.  Select the face of the rod at the xy plane in the view screen.  
*     In the text field to the right of the button it will say something like "Pad:Face5".  
*     The LCS_1 should be positioned at the origin.   
*     to center it on the face selected. change the Attachment Offsets at the bottom of the task panel.  
*     change the text field labeled "In x-direction" to 5.0 mm and the text field labeled "In y-direction" to -5.0 mm.  
*     Change the rotation about the appropriate axis so its orientation matches the global orientation. In example it's rotated about x 180deg.  
*     Click OK button at the top of the task panel to finish.  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/edit_LCS_1.JPG" width="400" height="500">  

select the part "rod" in the model tree.  
Create another LCS call it LCS_2.  
Right click on LCS_2 and select edit datum..   
*     In the task panel a button at the top left will say selecting..  
*     You will select a reference.  select the end face of the rod in the view screen.  
*     In the text field to the right of the button it will say something like "Pad:Face5".  
*     The LCS_1 should be positioned at the origin.   
*     to center it on the face selected. change the Attachment Offsets at the bottom of the task panel.  
*     change the text field labeled "In x-direction" to 5.0 mm and the text field labeled "In y-direction" to 5.0 mm.  
*     No need to change the rotation about any axis so its orientation matches the global orientation.  
*     Click OK button at the top of the task panel to finish.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/edit_LCS_2.JPG" width="400" height="500">  

Save the file, I called it "pend", close it and reopen the file. Don't skip this step. App::Link feature needs this.  


**Build the assembly**  
select the Model in the model tree.  
Create another LCS call it LCS_gnd.  
Right click on LCS_gnd and select edit datum.   
*     In the task panel a button at the top left will say selecting.  
*     You will select a reference.  LCS at the global origin (LCS_Origin). You can select it in the model tree.  
*     In the text field to the right of the button it will say something like "LCS_Origin".  
*     The LCS_gnd should be positioned at the origin.   
*     to center it on the face of the rod. change the Attachment Offsets at the bottom of the task panel.  
*     change the text field labeled "In x-direction" to 5.0 mm and the text field labeled "In y-direction" to 5.0 mm.  
*     No need to change the rotation about any axis so its orientation matches the global orientation.  
*     Click OK button at the top of the task panel to finish.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/edit_LCS_gnd.JPG" width="400" height="500">  

Insert a part in the assembly using the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Link_Part.svg" width="18" height="18">  
*     In the task panel there is a list of parts available. Select to highlight rod listed as "pend#rod".  
*     Name the link in the field at the bottom of the task panel. call it "rod1".  
Attach the link with the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Place_Link.svg" width="18" height="18">  
*     In the task panel. at the top there is a text field with "rod1" in it.  
*     Below that is a combobox. pull down the list and select "Parent Assembly".  
*     On the left there is a list of of LCSs associated with rod1. select "LCS_1".  
*     On the right there is a list of of LCSs associated with the parent assembly. select "LCS_gnd".  
*     Click OK button at the top of the task panel to finish.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/place_link1.JPG" width="400" height="500">  

Place the part rod1 by editing the Attachment Offset property.   
*     In the property view panel double click the ... to the right of the Attachment Offset property.  
*     The task panel will show a placement editor.  
*     In the field labeled "around y-axis:", type "30.0" to have it rotate 30 degrees around the y-axis.   
*     Click OK button at the top of the task panel to finish.  

<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/prop_view.png" width="400" height="500"> <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/attach_offset.JPG" width="400" height="500">  

Insert another part in the assembly using the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Link_Part.svg" width="18" height="18">  
*     In the task panel there is a list of parts available. Select to highlight rod listed as "pend#rod".  
*     Name the link in the field at the bottom of the task panel. call it "rod2".  
Attach the link with the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Place_Link.svg" width="18" height="18">  
*     In the task panel. at the top there is a text field with "rod2" in it.  
*     below that is a combobox. pull down the list and select "rod1".  
*     On the left there is a list of of LCSs associated with rod2. select "LCS_1".  
*     On the right there is a list of of LCSs associated with the rod1. select "LCS_2".  
*     Click OK button at the top of the task panel to finish.  
Place the part rod2 by editing the Attachment Offset property.   
*     In the property view panel double click the ... to the right of the Attachment Offset property.  
*     The task panel will show a placement editor.  
*     In the field labeled "around y-axis:", type "50.0" to have it rotate 50 degrees around the y-axis.  
*     Click OK button at the top of the task panel to finish.    


**Create the MBDyn model**       
Activate the MBDyn workbench.  
Create an MBDyn model with the initial value problem command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/IVP_icon.svg" width="18" height="18">  
*     Set the Initial Time to 0.0.   
*     Set the Final Time to 30.0.  
*     Set the Time Step to 0.10.  
*     set the Max Iterations to 4.  
*     Set the Tolerance to 0.001.  
*     Set the Der. Tolerance to .005.  
*     Click the Set Initial Values Button. This creates a group called MBDyn in the model tree.  
*     Go to the Gravity tab in the Configure MBDyn dialog box.  
*     Check the Add Gravity checkbox.  
*     Select Uniform in the combobox to set to uniform gravity.  
*     In the Direction group set X: to 0, Y: to 0, and Z: to 1.  
*     Click the Set Gravity button.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/set_IVP.JPG" width="400" height="500"> <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/set_gravity.JPG" width="400" height="500">  

At this point in the MBDyn group has an objects "integration method", "initial values", and "gravity".  There are groups called "References", "Nodes", "Bodies", and "Elements".  In the Reference group is an object "global_reference". In the Elements group are three groups called "Bodies", "Joints", and "Forces".

Create a body element with the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/rigidbody_icon.svg" width="18" height="18">   
*     Choose "rod1" in the combobox.  
*     Set the density to 0.01.  
*     Click OK to create a body element and a node at the center of mass of rod1.  
Create another body element with the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/rigidbody_icon.svg" width="18" height="18">   
*     Choose "rod2" in the combobox.  
*     Set the density to 0.01.  
*     Click OK to create a body element and a node at the center of mass of rod2.  
Create a revolute pin joint with the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/RevolutePinIcon.svg" width="18" height="18">     
*     In the combobox labeled "node" select "rod1|cm".  
*     Select the link constraint "rod1#LCS_1 to Parent Assembly#LCS_gnd".  
*     Choose the radio button labeled "choose LCS axis for rotation".  
*     Select "rod1#LCS_1 y" in the combobox labeled "choose Z axis from LCS".  
*     Click OK to finish.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/rev_pin.JPG" width="500" height="400">  

Create a revolute hinge joint with the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/RevoluteHingeIcon.svg" width="18" height="18">     
*     In the combobox labeled "node 1" select "rod1|cm".  
*     In the combobox labeled "node 2" select "rod2|cm".  
*     Select the link constraint "rod2#LCS_1 to rod1#LCS_2".  
*     Choose the radio button labeled "choose LCS axis for rotation".  
*     select "rod2#LCS_1 y" in the combobox labeled "choose Z axis from LCS".  
*     Click OK to finish.      
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/rev_hinge.JPG" width="500" height="400">

**Running the simulation.**  
Create the MBDyn input file write MBDyn input command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/WrtMBDynIcon.svg" width="18" height="18">  
*     Choose MBDyn fo the solver.  
*     Give the input file a name.  Call it "pend_hinge_input". An extension .mbd will be added automatically.  
*     Set the path for the input file.  The "Browse" button will open a select folder dialog.   
*     Press the "Write Input File" button.  
*     Press the "run simulation" button to run MBDyn.  
*     Open the file "_console.log" in the selected folder to see the output MBDyn writes to the console. Any errors MBDyn has will be there.  
*     The output files MBDyn writes will be in the selected folder.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/write_input.JPG" width="500" height="400">


**Post Processing**  
Start post processing with the command.<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/icons/postproc_icon.svg" width="18" height="18">     
*     Press the "select output" button and a select file dialog will open.  
*     Select one of the MBDyn output files. choose "pend_hinge_input.mov".  
*     Click OK to start the animation.  
<img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/post_process.JPG" width="500" height="400">
    



    


    


        









