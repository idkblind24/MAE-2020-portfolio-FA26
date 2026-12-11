---
layout: project
title: Pedestrian Truss Bridge Design
description: ENGRD 2020 Portfolio Problem, Fall 2026
technologies: [Statics, Truss Analysis, Unit-Load Method]
image: /assets/images/KEEP-THE-EXAMPLE'S-IMAGE-PATH-FOR-NOW.jpg
imagealt: Truss bridge sketch
---

## Design Objectives

In this project, I am hired to develop a suitable truss design for a bridge that helps pedestrians cross a narrow gorge. I am also required to optimize the amount of material used. The bridge must hold a maximum vertical load of 30 kN (6,744.27 lbf), along with the other requirements listed below. For example, the bridge must be constructed from straight members connected by idealized pin joints and must be symmetrical about the centerline of the bridge.

## Given: Design Requirements

| Parameter | Specification |
|---|---|
| Bridge span | 12 m |
| Truss height | 2.0 to 3.0 m |
| Bridge width | 2.0 m (two trusses) |
| Total vertical load | 30 kN uniform, 15 kN per truss |
| Minimum factor of safety | 2.0 |
| Max vertical deflection | 25 mm |
| Supports | Pin and roller |
| Configuration | Planar, pin-jointed, rigid, symmetric |
| Self-weight | Included in final check |

## Find

1. Truss configuration
2. Material, cross-section, and member sizes
3. FOS of at least 2.0 in every member
4. Midspan deflection of 25 mm or less
5. Minimum total weight

## Assumptions 
| Assumption | Applies? | Reasoning |
| --- | --- | --- |
| Static | Yes | Bridge stands still; slow walking means no acceleration |
| Rigid (for reactions) | Yes | Deformations are millimeters on a 12 m span |
| Pin joints | Yes | Assignment specifies idealized pin joints |
| Two-force members | Yes | Pins at both ends, forces only at pins, so only push or pull |
| Loads only at joints | Yes | A load mid-member would cause bending |
| Planar (2D) | Yes | Specs table: "Structural configuration: Planar, pin-jointed truss" |
| Linear elastic | Yes | Linear elastic is a safe assumption because the FOS of 2 means every member's stress stays at or below half of its yield stress, so the material never yields (deforms inelastically). |
| Symmetric load split | Yes | Loading bullet: load is "transferred symmetrically to the two longitudinal trusses" |
| Members carry bending | No | Contradicts pin joints: pins mean pull or push, never bend |
| Loads at middle of members | No | Would cause bending, which a truss member cannot carry |