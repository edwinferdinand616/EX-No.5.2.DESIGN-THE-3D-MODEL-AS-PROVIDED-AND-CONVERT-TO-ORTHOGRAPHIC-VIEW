# EX No.5.2.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:30/11/2026

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
## Step 1: Create the sketch for the tabletop
Click Create Sketch and pick the XY (top) plane. Use Center Rectangle to draw a square at the origin. Press D for Sketch Dimension and enter 30 for each side so that both sides measure 30 mm and are locked. Click Finish Sketch.

<img width="717" height="626" alt="Screenshot 2026-11-30 151542" src="https://github.com/user-attachments/assets/589b33ae-b485-47b0-8f92-08ed0c181585" />



## Step 2: Make the top with Extrude
Press E (Extrude) on the square, enter a Distance of 4 mm, set the Operation to New Body and name the body "Top".

Step 3: Sketch the legs on the underside
Click Create Sketch on the bottom face of the tabletop. Use Rectangle (2-Point) to draw a 2 x 2 mm square at each of the four corners, with the outer corner of each square snapped to the corner of the top. Lock the sizes with Sketch Dimension and click Finish Sketch.

<img width="530" height="502" alt="Screenshot 2026-11-30 151556" src="https://github.com/user-attachments/assets/fd12e50c-c5ba-436c-adda-6954544367f6" />


## Step 4: Extrude the legs
Press E and select the four corner squares as the profiles. Set Direction to One Side, enter a Distance of 30 mm so that the legs are pulled downward, and set the Operation to New Body. Click OK. All four legs are created in one operation.



## Step 5: Check the finished model
Rotate the view and confirm the table has a 30 x 30 x 4 mm top and four 2 x 2 x 30 mm legs, giving an overall height of 34 mm.

<img width="801" height="803" alt="Screenshot 2026-11-30 151607" src="https://github.com/user-attachments/assets/697825ee-c92a-4e20-9a42-709fad9956ee" />



## Step 6: Create the drawing from the design
Save the design, then go to File > New Drawing > From Design. Set the Standard (ISO), Units (mm), Sheet size and Scale (1:1), and click OK.


## INPUT
![image](https://user-images.githubusercontent.com/113594316/199412055-fa1f658d-65f4-42c2-9c3c-78c93512e905.png)

## OUTPUT
<img width="1220" height="864" alt="image" src="https://github.com/user-attachments/assets/4991e95d-a777-4983-9886-dfdab31a4d5e" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.
