---
layout: project
title: Ithaca Bridge Portfolio ENGRD2020 
description: developing a suitable truss design for a bridge in Ithaca.
technologies:
  - MATLAB
  - Python
featured: true  
image: /assets/images/function-graph.png
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
---

As part of a class project, I was required to design a suitable truss design that would function as a bridge for the Ithaca community. In order to accomplish this, I needed to propose a truss configuration and select appropriate characteristics of the bridge (material, cross-sectional geometry, dimensions of the members). The bridge must satisfy provided specifications while meeting the required factor of safety and minimizing its total weight.

Design Requirements:
Bridge span 12 m
Truss height 2.0–3.0 m
Bridge width 2.0 m
Maximum vertical load 30 kN
Minimum factor of safety 2.0
Maximum allowable vertical deflection 25 mm 
Support conditions Pin and roller
Structural configuration Planar, pin-jointed truss

This was my plan of how I would solve the problem
1) Set limits based on requirements
2) Draw several truss configurations. 
3) Find all the member forces using the method of joints or the method of sections
4) Work backwards to size each member based on their force 
5) Repeat and iterate 

[View my full hand calculations (PDF)]({{ "/assets/statics-portfolio.pdf" | relative_url }})
<iframe src="{{ "/assets/statics-portfolio.pdf" | relative_url }}" width="100%" height="800px"></iframe>












