# EX No.4.1. CUT SECTION OF SOLIDS
## DATE: 10-11-2026

## AIM
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3.16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. Launch Autodesk Fusion 360 and start a new design from the File menu.
Confirm that the Design workspace and the Solid tab are active. Select the
Top view (XZ Plane), then choose Create Sketch so the canvas turns to
face you.

<img width="291" height="280" alt="image" src="https://github.com/user-attachments/assets/583fa66b-b9de-4661-84af-0e126277d4e3" />

2. Draw a horizontal and a vertical reference line through the origin,
converting them to construction lines if you do not want them to form part
of the final profile. On the horizontal line, mark two points 35 mm to either
side of the centre for the end holes, which gives 70 mm between them,
and fix their positions with Sketch Dimension.

<img width="445" height="357" alt="image" src="https://github.com/user-attachments/assets/ff5a9962-72ea-48a3-86f5-f4ba18363e9f" />

3. Use the Center Diameter Circle tool to draw a Ø50 mm circle at the centre
(origin). At each of the two marked points, create an outer Ø30 mm circle
(R15) and a concentric inner Ø12 mm circle. Apply the required
dimensions with Sketch Dimension, and check that every circle is fully
constrained (the sketch lines turn black).

4. Use the Line tool to connect each outer Ø30 mm circle to the central Ø50
mm circle with lines along the top and bottom. Add Tangent constraints
where the lines meet the circles so that each connection is smooth, with no
corner at the joint.

5. Use the Trim tool to remove the extra circle and line segments, hovering
over each one to preview what will be deleted before clicking. This
completes the outer profile, with both Ø12 mm holes kept open. Verify that
the outline is closed, then click Finish Sketch.

<img width="566" height="360" alt="image" src="https://github.com/user-attachments/assets/4aa69049-ed5f-4003-b8de-d024d7e8801f" />

6. Select Extrude (or press E) and choose the base profile, leaving the two
Ø12 mm holes open. Set the distance to 10 mm and click OK to form the
base plate.


<img width="322" height="361" alt="image" src="https://github.com/user-attachments/assets/ed73bf87-ff91-44b7-b29e-fbf1732d426c" />


<img width="397" height="412" alt="image" src="https://github.com/user-attachments/assets/cafa12ad-e991-4fc4-b977-c4438a110864" />

7. Start a new sketch on the plate's top face and select the central Ø50 mm
circular profile, for example with the Project tool. Finish the sketch, then
extrude it 18 mm with the Join operation to create the cylinder, bringing the
total height to 28 mm.


<img width="342" height="347" alt="image" src="https://github.com/user-attachments/assets/46e5e592-12ef-4efa-af64-d28e29d83744" />

8. Create a sketch on the cylinder's top face and draw a centred Ø20 mm
circle using Center Diameter Circle, snapping its centre to the middle of the
face. Finish the sketch, then use Extrude with the Cut operation and the
Through All extent to make the centre hole.

9. Start a sketch on the top face and draw a centred Ø30 mm circle. Finish
the sketch, then use Extrude with the Cut operation and set the depth to 6
mm to create the counterbore.

10. On the Front view (XY Plane), start a new sketch and draw a Ø6 mm
circle on the vertical centreline, 12 mm below the cylinder's top. Use
Sketch Dimension to fix both the diameter and the 12 mm distance, then
click Finish Sketch.

11.Use Extrude with the Cut operation to extend the side hole inward until it
connects with the centre hole. Check from a sectioned or rotated view that
the Ø6 mm hole opens into the Ø20 mm bore.

12. Review the dimensions against the given drawing:
    
  Ø50 mm, Ø30 mm counterbore with 6 mm depth,

  Ø20 mm centre hole,
  
  two Ø12 mm holes,
  
  Ø6 mm side hole,
  
  R15 mm,
  
  70 mm between the end holes,
  
  10 mm base thickness,
  
  28 mm overall height.
  
  then save the completed model using the required file name.

13. Open the Drawing workspace and create a drawing using the ISO
standard. Add the Top, Front, Right Side, and Isometric views. Include a
section view of the Front view, cutting through the centre, to show the
internal holes. Add the required dimensions, review each view for correct
alignment and completeness, and save the drawing.


## INPUT:


<img width="698" height="383" alt="image" src="https://github.com/user-attachments/assets/970b4d7e-afed-4bc9-a370-4efffc1cca66" />


## OUTPUT:


<img width="626" height="532" alt="image" src="https://github.com/user-attachments/assets/219b829d-7474-4fc6-aed8-8531544682d7" />


<img width="822" height="583" alt="image" src="https://github.com/user-attachments/assets/c50317f3-92b7-4b2a-80ea-20f22422ab05" />

## RESULT:

Thus, the cut section for solid model is created.

