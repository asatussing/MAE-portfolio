---
layout: project
title: Truss Design
description: A truss design project for ENGRD 2020
technologies:
  - Solidworks
  - Desmos
featured: true   # change to true to always show this project on your home page
image: /assets/images/truss-drawing.png
imagealt: Solidworks part drawing of my truss
---
**Executive Summary**

To decrease fabrication and assembly complexity, I chose a Warren truss. This kind of truss is formed from equilateral triangles, so each two-force member is the exact same length. For the truss to be 12 m long and between 2 and 3 m tall, I calculated that the bottom of the truss could only be made from 4 or 5 two-force members. I landed on constructing the bottom of the truss from 4 two-force members, as shown below, because this saves on parts and reduces complexity. Additionally, using fewer two-force members simplifies analysis.

![Screenshot of my truss]({{ "/assets/images/simple-truss.png" | relative_url }})

**Material Selection**

I selected structural steel over aluminum for my truss because it is far cheaper and significantly more available in 3 m lengths. Structural steel is widely used in bridges for its cost and strength, so I believe it's the safest choice.

**Two-Force Member Shape Selection**

Because all my members are pinned, they could buckle in any number of directions. Therefore, I selected a circular tube as my cross section. A tube offers the best omnidirectional buckling performance per unit area.

**Load Calculation**

In addition to the 30 kN from pedestrians, I calculated that the weight of 6” thick wooden decking would be ~30 kN under some conservative assumptions. Given the 90 m of steel tubing my design requires for two trusses, the total weight the bridge carries is approximately 60 + 7000A/m^2 kN (including its own weight), where A is the cross-sectional area of my two-force members. Assuming the pedestrian and decking weight is distributed evenly and using a similar approximation for the weight distribution of the two-force members, I found that the bottom middle three nodes in each truss are each pushed down with around P = (60 + 7000A/m^2)/8 kN ≈ 8 + 875A/m^2 kN of force.

**Free Body Diagrams**

I made a free body diagram for one truss and used the method of joints to find the force on each two-force member. I found that the maximum tensile load is 7P/(2sqrt(3)) and the maximum compressive load is 4P/sqrt(3). 

![FBDs on whiteboard]({{ "/assets/images/truss-calcs.jpg" | relative_url }})

**Failure/Safety Calculations**

In this section, I double P to 16 + 1750A/m^2 kN of force to build in a factor of safety of 2.0. I used Desmos to calculate the maximum stress and critical buckling loads for my two force members in terms of A and I, which Desmos calculates based on the OD and ID of my circular structural steel tubes (<https://www.desmos.com/calculator/p83njfgcu3>). (Note that the effective length of a two-force member with pinned ends is just 1 * L.) Only one hollow steel tube on McMaster-Carr was long enough and wide enough for the maximum stress and maximum compressive load to be less than 250 MPa (the yield strength of structural steel) and the critical buckling load. It has an OD of 2” and an ID of 1.5”. This is the member I found that worked: <https://www.mcmaster.com/7767T71-7767T256/>. Since it isn’t sold in exactly 3 m lengths, the extra material can be used to construct a hand railing for the bridge. Now that we know A, I was able to calculate the bridge mass: ~3700 kg, meaning it weighs ~36 kN.

The smallest safety factor in my design is 2.4, which is for buckling.

**Deflection Calculation**

Using the unit-load method for truss deflection, I determined a peak deck deflection of ~1 mm at the center of the bridge. This is much smaller than the maximum allowable vertical deflection of 25 mm.

**Alternative Designs**

Early in the process, I considered designing a Pratt or Howe truss. I worked with <https://www.trussanalysis.com/free>, a free truss calculator, to test different configurations. Ultimately, I pivoted to a Warren truss because it simplifies analysis and fabrication/assembly; Pratt and Howe trusses use members of multiple lengths.