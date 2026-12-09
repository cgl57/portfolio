---
layout: project
title: Bridge Design
description: ENGRD 2020 Statics and Mechanics of Solids Portfolio Project
technologies:
featured: true   # change to true to always show this project on your home page
image: /assets/images/truss_bridge.jpg
imagealt: Truss bridge over river.
---
The assignment is to create a truss bridge of length 12 m and height 2-3 m that can hold a distributed pedestrian load of 30kN. The bridge is made of 2 simply supported planar pin-jointed trusses and must have a factor of safety of 2 and maximum deflection of 25 mm. I chose to make each truss of 7 equilateral triangles as shown in the image below.

![Drawing of truss design]({{ "/assets/images/truss-drawing.jpeg" | relative_url }})
<br><br>

I first started by drawing an overall free body diagram to determine reaction forces. Each truss supports 15 kN of the 30 kN load, evenly distributed across the lowest joints. The weight of each member gets divided equally onto each pin. This is represented in the free body diagram.

![Overall Free Body Diagram]({{ "/assets/images/OverallFBD.jpeg" | relative_url }})
![Solve Reaction Forces]({{ "/assets/images/Reaction-Forces.jpeg" | relative_url }})
<br><br>

Next I solved for all internal forces in terms of w, the weight of one member in kN. 

![Solve Internal Forces]({{ "/assets/images/solve-internal-forces.jpeg" | relative_url }})
<br><br>

At this point I created an equation for the constraint to account for the factor of safety of 2.
For all material and beam shape considerations I used Appedices C and D from the textbook respectively. I decided to start with the Aluminum alloy 7075-T6 because it is a very light yet strong metal, allowing a lightweight bridge, then deciding the necessary beam shape. I decided to choose from various I-beams because I have seen them used in bridges before. 

![Initial material decisions and FoS considerations]({{ "/assets/images/FoS_considerations.jpeg" | relative_url }})
<br><br>

Next, I worked on the deflection condition to see if this would narrow down which possible I-beam shapes to use. I used the unit-load method as suggested. All work is shown below.

![Solve Internal Forces for unit load and sum unit load deflection]({{ "/assets/images/solve-deflection.jpeg" | relative_url }})
<br><br>

Since, 7075-T6 Aluminium is a strong enough material to allow for any of the I-beam shapes mentioned in the appendix, I chose the smallest one: S75x8.5 with an area of A = 1070 mm^2.

Now that all constraints have been created and the beam shape has been chosen, I can try to find the lightest material that meets the requirements. I first simplified both of my constraint inequalities to be in terms of only material properties.

![Constraint Equations in terms of Material Properties]({{ "/assets/images/constraint-eq.jpeg" | relative_url }})
<br><br>

Aluminum seems to be much stronger than necessary. The equations suggest that E must be greater than about 6 GPa and yield strength must be greater than 24.5 MPa. From this I chose the lightest material that satisfies these requirements, the Western White Pine timber

![Western White Pine Properties satisfy constraint equations]({{ "/assets/images/solve-internal-forces.jpeg" | relative_url }})
<br><br>

Now that the material and beam design have been finalized, a final mass of the bridge trusses can be found. There are 30 total members in the bridge.

![Solve Bridge Mass]({{ "/assets/images/solve-bridge-mass.jpeg" | relative_url }})
<br><br>

Overall, this design creates a lightweight bridge that safely supports a distributed load of 30kN and its own weight. 