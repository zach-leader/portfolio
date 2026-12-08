---
layout: project
title: Truss Design
description: Optimizing the Design of a Truss by Minimizing Weight
technologies:
  - Statics and Mechanics of Solids
featured: false   # change to true to always show this project on your home page
image: /assets/images/truss.jpg
imagealt: Truss
---
## Executive Summary

This project designs a lightweight, planar, pin-jointed truss for a 12 m pedestrian bridge that must carry a 30 kN vertical load with a minimum factor of safety (FOS) of 2 and a maximum vertical deflection of 25 mm, while minimizing weight. I compared two truss configurations (2 m and 3 m panel lengths), three materials (high-strength reinforcing steel, titanium alloy, and aluminum alloy 2014-T6), and three truss heights (2, 2.5, and 3 m), using a constant cross-sectional area for all members. Member forces were solved symbolically using the method of joints, and deflection was found with the unit-load method, with both the FOS and deflection checks built into a spreadsheet to find the minimum area that satisfies each requirement. The best-performing design among the tested configurations is the 3 m panel configuration at a height of 3 m, made of aluminum 2014-T6, with a cross-sectional area of 106 mm² and a total mass of 26.1 kg, governed by deflection. Taller trusses and lower-density materials consistently produced lighter designs. This analysis assumes idealized members and does not check buckling, so the final design would need a larger or hollow section to be built in practice.

## Initial Sketches and Truss Geometry

I first [brainstormed different truss configurations](https://zach-leader.github.io/portfolio/assets/files/Truss-Brainstorming.pdf) and chose to test the first and third drawings due to their similar structure but varying member lengths. Next I selected the parameters to vary. For materials, I tested high-strength reinforcing steel, titanium alloy, and aluminum alloy 2014-T6, since each has a different favorable property: steel has the highest Young's modulus, aluminum is the least dense, and titanium has the highest yield stress. Additionally, I tested truss heights of 2, 2.5, and 3 meters to see the tradeoff between weight and FOS. To simplify the calculations, I kept the cross-sectional area constant across all members, which makes the comparison easier.

<video src="https://zach-leader.github.io/portfolio/assets/files/bridge-heights.mp4" controls width="100%"></video>
<p style="font-size: 0.85em; text-align: center;"><em>Figure 1: Truss height at 2.0 m, 2.5m, and 3.0 m for the two selected bridge designs.</em></p>

Cross-sectional area was the crux of the design. It shows up in both the truss-deflection unit load method as well as FOS, where uniaxial stress is equal to F/A. Therefore I wanted to minimize this area while still conforming to the two goals, as this would result in a bridge that meets the desired outcomes with the least amount of material.

## FBDs, Member-Force Analysis, and Unit Load Deflection

I went on to draw FBDs for the two bridges I decided on. I solved for all reaction forces and internal forces symbolically, so that iterations of the bridge would use the right parameters without me having to repeat tedious calculations. 

<iframe src="https://zach-leader.github.io/portfolio/assets/files/Bridge-1-and-2-Calculations.pdf" width="100%" height="800"></iframe>
<p style="font-size: 0.85em; text-align: center;"><em>Figure 2: Bridge 1 and 2 calculations.</em></p>

After determining these equations by hand, I used them in my [excel spreadsheet](https://zach-leader.github.io/portfolio/assets/files/Truss.xlsx) (open in desktop to see formatting better). Now the FOS could easily be calculated with all internal forces being known. The same procedure was repeated with the deflection, where unit load forces were computed symbolically.

## Comparison of Design Iterations

I made the spreadsheet such that it would be clear what the governing factor for the design was (the stress or deflection) and with what minimum mass of truss these requirements would be satisfied. My findings are below:

![Spreadsheet comparing truss mass for different truss designs](https://zach-leader.github.io/portfolio/assets/images/excel.png)
<p style="font-size: 0.85em; text-align: center;"><em>Figure 3: Spreadsheet comparing truss design iterations.</em></p>

The data makes it clear that the greater the height of the truss, the less mass needed to satisfy the objectives. It is also evident that aluminum always produced a truss with a lower mass compared to steel and titanium, as its low density made up for its greater cross-sectional area. Finally Bridge 2's design of 3m long panels as opposed to Bridge 1's 2m long panels always resulted in a more optimal design. Therefore, the most optimal truss configuration was Bridge 2's design at a height of 3m and made of aluminum. This design resulted in a total mass of 26.1 kg and is achieved by a cross-sectional area of 106mm². This configuration results in a deflection of 24.9 mm and a FOS of 3.74.

![Final Design](https://zach-leader.github.io/portfolio/assets/images/Final-Design.png)
<p style="font-size: 0.85em; text-align: center;"><em>Figure 4: Optimal truss geometry.</em></p>

## Future Iterations and Recommendations

Since the truss members are modeled as idealized, pin-jointed members carrying only axial forces, cross-sectional geometry does not affect the stress or deflection calculations as long as the cross-sectional area remains constant. However, buckling was not considered in this analysis. In practice, a hollow tube could provide a favorable strength-to-weight ratio by distributing material farther from the centroid, increasing the area moment of inertia and resistance to buckling.

Composite designs could also be explored to take advantage of different material properties, potentially improving the strength-to-weight ratio of the structure. Also, members experiencing larger forces could be given larger cross-sectional areas, while members experiencing smaller forces could use less material. This would allow the design to better distribute material according to structural demands, potentially reducing weight while maintaining the required factor of safety and deflection limits.


