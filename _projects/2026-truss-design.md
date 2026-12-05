---
layout: project
title: Truss Design
description: Optimizing the Design of a Truss by Minimizing Weight
technologies:
  - Statics and Mechanics of Solids
featured: false   # change to true to always show this project on your home page
image: /assets/images/truss.jpg
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---

## Design Objectives

In designing my truss, I first examined the given goals and parameters. The two goals for this project were to design a bridge that had a minimum factor of safety (FOS) of 2 and a maximum deflection of 25mm. The full list of the parameters can be found in my excel spreadsheet (see below).

## Initial Sketches and Truss Geometry

I then [brainstormed different truss configurations](https://zach-leader.github.io/portfolio/assets/files/Truss-Brainstorming.pdf) (of which I decided on testing the first and third drawings) and the parameters I would be changing. I decided on testing High strength reinforcing steel, Titanium Alloy, and Aluminum Alloy 2014-T6, as these each had varying material properties while having one favorable property (e.g. steel had the highest Young's Modulus, aluminum was the least dense). Additionally, I decided to test trusses of 2, 2.5, and 3 meters in height, as I was curious to see the tradeoff between weight and FOS for the truss members. I also chose to keep the cross-sectional area of all members to be constant to help simplify calculations.

<video src="https://zach-leader.github.io/portfolio/assets/files/bridge-heights.mp4" controls width="100%"></video>
<p style="font-size: 0.85em; text-align: center;"><em>Figure 1: Truss height at 2.0 m, 2.5m, and 3.0 m for the two selected bridge designs.</em></p>

Cross-sectional area was the crux of the design. It shows up in both the truss-deflection unit load method as well as FOS, where uniaxial stress is equal to F/A. Therefore I wanted to minimize this area while still conforming to the two goals, as this would result in a bridge that meets the desired outcomes with the least amount of material.

## FBDs and Member-Force Analysis

I went on to draw FBDs for the two of bridges I decided on. I solved for all reaction forces and internal forces symbolically, so that iterations of the bridge would use the right parameters without me having to repeat tedious calculations. 

<iframe src="https://zach-leader.github.io/portfolio/assets/files/Bridge-1-Calculations.pdf" width="100%" height="800"></iframe>
<p style="font-size: 0.85em; text-align: center;"><em>Figure 2: Bridge 1 Calculations.</em></p>

After determining these equations by hand, I used them in my [excel spreadsheet](https://zach-leader.github.io/portfolio/assets/files/Truss.xlsx) (open in desktop to see formatting better). Now the FOS could easily be calculated with all internal forces being known. The same procedure was repeated with the deflection, where unit load forces were computed symbolically.

## Comparison of Design Iterations

I made the spreadsheet such that it would be clear what the governing factor for the design was (the stress or deflection) and with what minimum mass of truss these requirements would be satisfied. My findings are below:

![Dimensioned truss drawing](https://zach-leader.github.io/portfolio/assets/images/excel.png)

The data makes it clear that the greater the height of the truss, the less mass needed to satisfy the objectives. It is also evident that aluminum always produced a truss with a lower mass compared to steel and titanium, as its low density made up for its greater cross-sectional area. Finally Bridge 2's design of 3m long panels as opposed to Bridge 1's 2m long panels always resulted in a more optimal design. Therefore, the most optimal truss configuration was Bridge 2's design at a height of 3m and made of aluminum. This design resulted in a total weight of 26.1 kg and is achieved by a cross-sectional area of 106mm².

## Future Iterations and Recommendations

Although the cross-sectional geometry doesn't affect any variables in this bridge since we're assuming idealized members and not accounting for buckling, the specific cross-section doesn't matter. However, a hollow tube would be optimal because it would push material away from the middle, creating a high moment of inertia, and thus resisting buckling.

Future iterations that include composite trusses and members with varying cross-sectional area could be tested. Members experiencing larger forces could be given larger cross-sectional areas, while members experiencing smaller forces could use less material. This would allow the design to better distribute material according to structural demands, potentially reducing weight while maintaining the required factor of safety and deflection limits.


