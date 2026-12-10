---
layout: project
title: Wind Turbine Blade Design
description: MAE 4272 team project to design, 3D print and wind-tunnel test a small wind turbine blade. I owned the CAD and led the diagnosis of the rotor stall problem during testing.
technologies: [Autodesk Fusion, Blade element momentum (BEM) modeling, Python, SLA 3D printing, Wind tunnel testing, Data reduction in Excel]
image: /assets/images/blade-rotor-thumb.jpg
---

**MAE 4272: Fluids and Heat Transfer Laboratory, Fall 2026** · Team of four (Zachary Snarr, Liam Bayne, Steven Chen, Marcus Pang)

## Project Overview

Our team was asked to design a blade for a small three-blade wind turbine that gets as much **average power** as possible from a specified wind climate (a Weibull distribution centered near 5 m/s), then 3D print it and prove its performance in Cornell's wind tunnel. The blade had to fit hard limits: a tip radius of 6 in or less, the standard 1 in class hub, a fixed rotor speed no higher than 2,000 rpm, peak torque within the rating of the magnetic-particle brake that loads the rotor, a root strong enough for the printed resin, and no printed feature thinner than 0.025 in.

## Design Process

We chose the **SD7037 airfoil** because it is cambered and built for the very low Reynolds numbers (about 20,000 to 30,000) a 6 in blade sees. We set the design point at **5 m/s and 1,800 rpm** (tip-speed ratio 5.75), shaped the blade with Schmitz optimum twist and chord, then widened thin sections so every part would print. A **blade element momentum (BEM)** model in Python let us sweep design choices and keep the one with the highest Weibull-averaged power, about **0.84 W**. When the design point changed, the twist was re-solved and the CAD was rebuilt from the updated parameter table. The final blade cleared every check: 6.00 in tip radius, 0.039 in smallest feature, peak torque at 73% of the brake limit, and a root bending stress of 3.5 MPa against 55 MPa for the Accura 25 resin (a safety factor of about 15).

<img src="{{ '/assets/images/blade-cad.jpg' | relative_url }}" alt="Fusion CAD of the three-blade rotor and a single twisted SD7037 blade with its hub attachment piece" width="100%">
<p style="font-size:0.9em;color:#666">CAD rendered from the as-printed STL: the full rotor (left) and one blade showing the twist from root to tip and the etched group label on the attachment piece.</p>

## Testing Summary

We tested the printed blades in the wind tunnel, loading the shaft with a magnetic-particle brake and measuring wind speed with a pitot tube. We ran a power curve from 3 to 5 m/s and load sweeps at 4, 4.5 and 5 m/s, and always raised brake current upward to avoid the brake's hysteresis. From torque, rpm and wind speed we computed shaft power, power coefficient (Cp) and tip-speed ratio, filtered out 12 of 78 readings that were glitched or unsteady, and weighted the power curve by the wind distribution. The blade made **0.96 W at 5 m/s**, beating our BEM prediction of 0.77 W, and our best estimate of average power was **0.84 W**, matching the design target. Cp held between 0.16 and 0.19, but the rotor could never be held at its design speed: it stalled when loaded below about 1,800 to 2,000 rpm and otherwise ran above the 2,000 rpm cap.

<img src="{{ '/assets/images/blade-test-results.png' | relative_url }}" alt="Plots of measured brake torque versus rotor speed and power coefficient versus tip-speed ratio, compared with the BEM prediction" width="100%">

## My Contribution

The design, modeling and testing were team efforts. My specific roles were:

- **Owning the CAD.** I built the parametric blade in Autodesk Fusion: imported SD7037 sections as splines, scaled, positioned and pitched each of 11 stations from the team's BEM parameter table, lofted them into one body, and joined the hub attachment piece with our etched group number. I checked every geometric requirement (tip radius, hub fit, axial clearance, minimum feature size, twist orientation) with dimensioned screenshots for our QA report, rebuilt the model when parameters changed, and exported the final STL for printing.
- **Owning the stall problem.** Our first tunnel session produced no usable data: the rotor stalled as soon as load went on, or ran away when we backed off. I worked out why. The brake applies a nearly constant torque, and rotor torque peaks at some speed. Below that peak, any slowdown cuts aerodynamic torque below brake torque, so the rotor decelerates to a stop; above it, the rotor corrects itself. Our 1,800 rpm design point sat on the unstable side at the speeds we tested. Raising tunnel speed and brake load slowly together kept the rotor on the stable side, and that gave our 66 usable data points in the second session. My recommendation for the next design is to place the target rpm above the peak-torque speed, so the operating point is stable.

<img src="{{ '/assets/images/blade-stall-sketch.jpg' | relative_url }}" alt="Sketch of rotor torque and constant brake torque versus rotor speed, showing an unstable crossing below peak torque and a stable crossing above it" width="100%">
<p style="font-size:0.9em;color:#666">Stall diagnosis: the constant brake torque crosses the rotor torque curve twice. The low-speed crossing is unstable (a small slowdown grows into a stall); the high-speed crossing is stable.</p>
