---
layout: project
title: Ithaca Bridge Portfolio ENGRD2020 
description: developing a suitable truss design for a bridge in Ithaca.
technologies:
  - Statics, Truss analysis, Material selection]

featured: true  
image: assets/images/bridge-render.png
imagealt: 3D view of the aluminium Warren truss pedestrian bridge
---

## Executive summary

This project designs a lightweight pedestrian truss bridge to span a 12 m gorge in Ithaca, carrying a 30 kN uniformly distributed pedestrian load with a factor of safety of at least 2.0 and a midspan deflection under 25 mm.

The final design uses two identical 4-panel equilateral Warren through-trusses, 2.6 m tall and 2 m apart, with the deck on the bottom chord. Member forces were found by the method of joints and checked by the method of sections. The largest forces are 8.66 kN compression in the midspan top chord and 7.58 kN tension in the bottom chord.

Members were sized against yield and Euler buckling. Buckling governed every compression member, so round tubes were chosen for their high stiffness per unit area. Sizing the truss in both A36 steel and 6061-T6 aluminium showed aluminium was 56% lighter (79 kg vs 180 kg for both trusses), despite needing larger tubes.

With self-weight included, the final aluminium design has a minimum factor of safety of 2.10 (end-diagonal buckling) and a midspan deflection of 9.5 mm from the unit-load method, meeting every requirement.

**Design objectives**

- Propose a rigid, symmetric, pin-jointed truss that fits the 12 m span and 2–3 m height limit
- Select material and tube sizes for each member group
- Verify a factor of safety of at least 2.0, including self-weight
- Keep midspan deflection under 25 mm
- Minimise total structural mass

**Design Requirements**

- Bridge span 12 m
- Truss height 2.0–3.0 m
- Bridge width 2.0 m
- Maximum vertical load 30 kN
- Minimum factor of safety 2.0
- Maximum allowable vertical deflection 25 mm 
- Support conditions Pin and roller
- Structural configuration Planar, pin-jointed truss

This was my plan initial plan of how I would solve the problem:
1) Set limits based on requirements
2) Draw several truss configurations. 
3) Find all the member forces using the method of joints or the method of sections
4) Work backwards to size each member based on their force 
5) Repeat and iterate 

[View my full hand calculations (PDF)]({ "/assets/files/statics-portfolio.pdf" | relative_url }})
<iframe src="{{ "/assets/files/statics-portfolio.pdf" | relative_url }}" width="100%" height="800px"></iframe>













