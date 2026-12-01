# Ex.No.-1.1-Design and Draft the given 2D Sketches in modelling software.

## AIM

To sketch the given drawing with dimensions using fusion 360 tool.

## REQUIREMENTS 

  1. Autodesk fusion 360
  2. Windows 10
  3. 16 GB of RAM (integrated graphics recommend 2 GB or more)
  4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
  
## PROCEDURE
Step 1: Setting Up the Workspace and Reference Axes 
1. Set the drawing units to millimeters (mm) with a precision of 0.00m 
2. Create a vertical centerline through the main axis of symmetry.
3. Create the required horizontal reference lines with respect to the origin: the top circle center is 65 mm Above the central axis; the middle lower horizontal reference is 26 mm below the central axis; the bottom circle center is 24 mm below the middle horizontal reference, making it 50 mm below the central axis


<img width="439" height="546" alt="image" src="https://github.com/user-attachments/assets/78f05259-63e8-460e-9c9d-3294d695c9c6" />






Step 2: Creating the Central Profile
1. From the main origin, create the reference circles: inner circle Ø40 mm (R20 mm) and outer pitch circle Ø66 mm (R33mm).
 2. Create the internal circular cutouts with radius R6 mm.
3. Arrange the R6 mm semicircular cutouts uniformly around the central profile using a Polar Array with 6 items.
4. Trim the unwanted portions of the arcs to obtain the required continuous internal star/spline profile.




<img width="638" height="403" alt="image" src="https://github.com/user-attachments/assets/20039b85-5147-4003-be58-3e176df8cb7d" />




    Step 3: Creating the Outer Lugs and Circular Ends
    
1. Top Lug: At 65 mm above the center, create an inner hole of Ø20 mm (R10 mm) and an outer boundary circle of Ø32 mm (R16 mm).
2. Bottom Center Lug: At 50 mm below the main center along the vertical centerline, create an inner hole of Ø10 mm (R5 mm) and an outer arc of Ø20 mm (R10 mm).
3. Left and Right Lower Lugs:Locate the centers 47 mm to the left and right of the vertical centerline and 26 mm below the main center. For the left side, use an inner hole of R7 mm and an outer curve of R10 mm . For the right side, use an outer curve of R10 mm with a symmetric arrangement.
 
<img width="785" height="589" alt="image" src="https://github.com/user-attachments/assets/028ce90d-a496-4811-a4e5-47e7ff4b9a2f" />


Step 4: Creating Connecting Tangent Arcs and Fillet 

1. Upper Outer Curves:Connect the outer boundary of the top lug to the central profile using concave arcs of R64 mm on both sides using the Tangent-Tangent-Radius (TTR) Fillet method.
2. Lower Outer Tangent Arcs: Create the connecting fillets between the central body and lower side lugs: left-side transition fillet R20 mm and right-side transition fillet R10 mm.
3. Create the bottom connecting arc between the bottom center lug and the lower side lugs using a radius of R20 mm.




Step 5: Trimming and Dimensioning
1. Use the Trim command to remove construction lines, overlapping arcs and unwanted internal geometric elements.
2.  2. Apply centerlines to all the circular holes. 3. Add the required dimensions: Ø20, Ø32, Ø40, Ø66, R64, R20, R10, R7, R6 and linear dimensions 65, 26, 24 and 47 mm. 


## SKETCHS
![image](https://user-images.githubusercontent.com/113594316/198208087-87ed794e-5f1c-4583-82e0-f29699dfc305.png)

## OUTPUT
<img width="971" height="767" alt="image" src="https://github.com/user-attachments/assets/1ce8f1f6-74e3-4d11-97ff-6e5966562aed" />
<img width="520" height="613" alt="image" src="https://github.com/user-attachments/assets/d903f41b-7f94-4da4-9d84-e4547b1b99b3" />








## RESULT
Thus the given sketch is drawn and drafted using fusion 360 tool.
