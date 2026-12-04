---
layout: project
title: Truss Design
description: Optimizing Weight of a Truss
technologies:
  - Statics and Mechanics of Solids
featured: false   # change to true to always show this project on your home page
image: /assets/images/truss.jpg
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---

In designing my truss, I first examined the given goals and parameters. The two goals for this project were to design a bridge that had a minimum factor of safety (FOS) of 2 and a maximum deflection of 25mm. The full list of the parameters can be found in my excel spreadsheet (see below).

I then brainstormed different truss configurations and the parameters I would be changing. I decided on testing High strength reinforcing steel, Titanium Alloy, and Aluminum Alloy 2014-T6, as these each had varying material properties while having one favorable property (e.g. steel had the highest Young's Modulus, aluminum was the least dense). Additionally, I decided to test trusses of 2, 2.5, and 3 meters in height, as I was curious to see the tradeoff between weight and FOS for the truss members. I also chose to keep the cross-sectional area of all members to be constant to help simplify calculations.

<video src="https://zach-leader.github.io/portfolio/assets/files/bridge-heights.mp4" controls width="100%"></video>
The iterations of the bridges tested (2 designs, 3 heights each and 3 materials each)

Cross-sectional area was the crux of the design. It shows up in both the truss-deflection unit load method as well as FOS, where uniaxial stress is equal to F/A. Therefore I wanted to minimize this area while still conforming to the two goals, as this would result in a bridge that meets the desired outcomes with the least amount of material.

I went on to draw FBDs for two of my four initial bridge designs. I solved for all reaction forces and internal forces symbolically, so that iterations of the bridge would use the right parameters without me having to repeat tedious calculations. 



After determining these equations by hand, I used them in my [excel spreadsheet](https://zach-leader.github.io/portfolio/assets/files/Truss.xlsx) (open in desktop to see formatting better). Now the FOS could easily be calculated with all internal forces being known. The same procedure was repeated with the deflection, where unit load forces were computed symbolically.

![Dimensioned truss drawing](https://zach-leader.github.io/portfolio/assets/images/excel.png)

[Download the truss design spreadsheet](https://zach-leader.github.io/portfolio/assets/files/Truss.xlsx)


