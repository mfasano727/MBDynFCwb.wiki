# A. ASSEMBLY CREATION
**I. Create the template assembly [Assembly4 workbench].**

1. Create a new FreeCAD file.  
1. Create an Assembly using Assembly4 "**create Assembly**" command.\
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Model.svg" width="18" height="18"> The new object is automatically called "Model".
1. Create a Part using Assembly4 "**create part**" command.\
    1. <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Part.svg" width="18" height="18"> Call it "crank".\
        A new part will be in the Parts group at the top of the model tree.  
select the part "rod".  Make sure the "crank" is in bold type to be sure it is selected.  
    1. <img src=https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Body.svg width="18" height="18"> creates a body in the part "crank".

**II. Create the rod geometry [Part design workbench].**  
1. double click the body in part "crank" and the task pannel will show.
1. select create sketch.
1. create a sketch in the xy plane.  
1. Draw a rectangle 5mm by 10mm and constrain it so a long side is centered on the x axis.  
1. **Pad** the rectangular sketch in the positive z direction 30mm.  
1. If the new Body is not included in the Rod part, drag and drop it to the rod part.