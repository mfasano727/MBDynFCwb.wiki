# A. ASSEMBLY CREATION
**I. Create the template assembly [Assembly4 workbench].**

1. Create a new FreeCAD file.  
1. Create an Assembly using Assembly4 "**create Assembly**" command.\
    <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Model.svg" width="18" height="18"> The new object is automatically called "Model".
1. Create a Part using Assembly4 "**create part**" command.\
    1. <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Part.svg" width="18" height="18"> Call it "crank".\
        A new part will be in the Parts group at the top of the model tree.  
select the part "crank".  Make sure the "crank" is in bold type to be sure it is selected.  
    1. <img src=https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Body.svg width="18" height="18"> creates a body in the part "crank".

**II. Create the crank geometry [Part design workbench].**  
1. double click the body in part "crank" and the task panel will show.
1. select create sketch.
1. create a sketch in the xy plane.  
1. Draw a rectangle 5mm by 10mm and constrain it so a long side is centered on the x axis.  
1. **Pad** the rectangular sketch in the positive z direction 30mm.  
1. If the new Body is not included in the crank part, drag and drop it to the rod part.
1. With the body selected, create a sketch in the XY plane.
1. In the sketch crate 2 circles 2mm radius along the y axis 4mm and 26mm from the origin.
1. exit the sketcher and create a pocket fro the sketch.  Choose symmetric to plane and through all for the pocket.

1. Create another Part using Assembly4 "**create part**" command.\
    1. <img src="https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Part.svg" width="18" height="18"> Call it "conn".\
        A new part will be in the Parts group at the top of the model tree.  
select the part "conn".  Make sure the "conn" is in bold type to be sure it is selected.  
    1. <img src=https://github.com/mfasano727/MBDynFCwb/blob/media/pend%20tutorial/asm4_icons/Asm4_Body.svg width="18" height="18"> creates a body in the part "conn".

**II. Create the conn geometry [Part design workbench].**  
1. double click the body in part "conn" and the task panel will show.
1. select create sketch.
1. create a sketch in the xy plane.  
1. Draw a rectangle 5mm by 10mm and constrain it so a long side is centered on the x axis.  
1. **Pad** the rectangular sketch in the positive z direction 1000mm.  
1. If the new Body is not included in the conn part, drag and drop it to the rod part.
1. With the body selected, create a sketch in the XY plane.
1. In the sketch crate 2 circles 2mm radius along the y axis 4mm and 96mm from the origin.
1. exit the sketcher and create a pocket fro the sketch.  Choose symmetric to plane and through all for the pocket.