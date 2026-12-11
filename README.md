<h1 align="center">EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE</h1>

## AIM:

To design the various parts of a mechanical component and assemble it using a bottom-up approach, then convert it into the orthographic view.

## REQUIREMENTS:

1.  Autodesk Fusion 360
2.  Windows 10
3.  4 GB of RAM (integrated graphics recommend 6 GB or more)
4.  2.5 Mbps or faster download; 500 Kbps or faster upload

## COMMANDS USED:

## ALIGN:

The Align tool allows you to align, distribute, or organize selected elements, annotations, tags, and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view. The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation. Just select a few elements and the Align tool will sort them for you.

Name: Sri Harivarshan B  |  Roll Number: 26018662

---

## DERIVE:

Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns, or parameters from another design. The inserted elements update with changes to the original design.

## MOVE:

Moves the selected face, body, sketch, or construction geometry a specified distance or angle. Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator.

## PROCEDURE:

1.  Launch Autodesk Fusion 360 and start a new design. Configure the units to millimetres, and then save the file using the required name.
2.  Component 1 — Base plate: Select the Top Plane and click Create Sketch. Using the Line tool, sketch the outline of the plate with edges measuring 20, 30, 25, and 20 mm; slanted edges of 26.47, 26.47, and 20.62 mm; and a stepped cut-out measuring 14.2 and 27.8 mm. Verify that the overall size is 65.29 × 63.41 mm. Apply the dimensions using the Sketch Dimension tool, then use the Fillet tool to add the R3 corner.

---

<img width="560" height="426" alt="fig_01" src="https://github.com/user-attachments/assets/c0d5853c-ebd5-403d-a0d0-b2c3ddf514da" />


3.  In the same sketch, use the Center Diameter Circle tool to create the two Ø6 holes in the upper-left positions and the Ø4 holes at the other marked positions. Use Slot (Center to Center) to create the 15 mm slot. Position the holes and slot as shown in the drawing, then click Finish Sketch.

<img width="543" height="453" alt="fig_02" src="https://github.com/user-attachments/assets/8cd007b7-a6e6-4fb7-be95-dddfcf48e2d3" />


---

4.  Click Extrude and select the profile, leaving the holes and slot unselected. Enter 4 mm, choose New Component under Operation, then click OK.

<img width="312" height="463" alt="fig_03" src="https://github.com/user-attachments/assets/569a015d-f730-4140-9ecc-8ce4922d9b82" />

5.  Component 2 — Gear linkage: Select the Top Plane and click Create Sketch. Draw the gear as an R15 circle with an R3 hole at its centre. Use the Line tool and Tangent constraints to draw the arm below it, ending in a bottom circle of R5 with an R3 hole. The overall size should be 71.97 mm long and 31.97 mm wide.
6.  Draw the gear teeth around the circumference as shown in detail A (4:1). Sketch one tooth using dimensions of 1, 0.71, 1.54, 2.06, and 0.47 mm. Use Circular Pattern to repeat it around the centre point, then use Trim to remove unwanted portions. Click Finish Sketch.

---

<img width="407" height="502" alt="fig_04" src="https://github.com/user-attachments/assets/203b69db-34b7-494f-94a8-bd95ee3d43ae" />


7.  Click Extrude, enter 4 mm, choose New Component, then click OK. Create the second gear linkage using Ctrl+C and Ctrl+V, or Mirror, so the assembly has two gears that mesh with each other.
8.  Component 3: Select the Top Plane and click Create Sketch. Draw two end circles with their centres 45 mm apart. Join them with two tangent lines, using the Line tool and Tangent constraint to form a neck 36.34 mm long. Add a Ø6 hole at the centre of each end circle. The overall length should be 55 mm. Click Finish Sketch.
9.  Click Extrude, enter 4 mm, choose New Component, then click OK. Create the second link by copying the component with Ctrl+C and Ctrl+V.

---

10. Component 4: Select the Top Plane and click Create Sketch. Use the Line tool to draw the finger profile with long edges of 113 and 74 mm; notch dimensions of 12, 30, and 4.59 mm; angles of 44.96° and 154.44°; and tip dimensions of 7 and 9.9 mm. Draw the bottom end with an R6 curve and two R3 holes 25 mm apart. The overall size should be 149.84 × 58.99 mm. Use Fillet to add the R3 corners, then click Finish Sketch.
11. Click Extrude, enter 10 mm, choose New Component, then click OK. Create the second finger by copying the first or using a Mirror to make the opposite hand.

<img width="677" height="588" alt="fig_05" src="https://github.com/user-attachments/assets/e626305b-d00b-49e1-b055-a40c35ea91b7" />


12. Assembly: Open the Assemble menu and click Joint. Select the hole centres or faces to connect. Set the joint type to Revolute for the gear linkages on the base plate, the links on the gear arms, the fingers, and the fingers on the base plate. Use Rigid only for parts that should not move. Finally, use Motion Link or drag the arm to check that the two gears mesh properly.

---

13. Check that all parts move properly and do not overlap or interfere with one another.
14. When everything looks correct, switch to the Drawing workspace and create an ISO standard drawing. Add the front, side, and isometric views, along with the dimensions and a parts list showing Item, Qty, Part Number, and Material: Steel. Check the views, then save the drawing.

<img width="327" height="437" alt="fig_06" src="https://github.com/user-attachments/assets/a50a79b0-fcbd-495d-bfc9-53b237356f73" />


9

---

INPUT:

<img width="993" height="631" alt="fig_07" src="https://github.com/user-attachments/assets/20f7938a-6709-4c3b-8a0c-80aa52ed4935" />


<img width="1145" height="766" alt="fig_08" src="https://github.com/user-attachments/assets/25ebe6d7-e234-4b24-8b92-cd294b97cf0e" />


---

<img width="1142" height="757" alt="fig_09" src="https://github.com/user-attachments/assets/245fb8a9-7da5-4e87-afb9-f1d9042359dd" />

<img width="1060" height="762" alt="fig_10" src="https://github.com/user-attachments/assets/9e4eae91-24af-4525-8faf-aae182686fe6" />


---

<img width="971" height="501" alt="fig_11" src="https://github.com/user-attachments/assets/7c0ccef1-1233-458b-ba1f-aa20eaaf3883" />

OUTPUT:

<img width="1042" height="503" alt="fig_12" src="https://github.com/user-attachments/assets/a3260350-b89d-42b9-9351-aac3d0747ce0" />

---

<img width="1510" height="1071" alt="fig_13" src="https://github.com/user-attachments/assets/9f172955-405a-442a-93cb-468066cc6c08" />


RESULT:  
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done.
