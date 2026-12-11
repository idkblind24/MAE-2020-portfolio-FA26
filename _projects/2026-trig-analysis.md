---
layout: project
title: Pedestrian Truss Bridge Design
description: ENGRD 2020 Portfolio Problem, Fall 2026
technologies: [Statics, Truss Analysis, Unit-Load Method]
image: /assets/images/truss-bridge.jpg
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
|---|---|---|
| Static | Yes | Bridge stands still; slow walking means no acceleration |
| Rigid (for reactions) | Yes | Deformations are millimeters on a 12 m span |
| Pin joints | Yes | Assignment specifies idealized pin joints |
| Two-force members | Yes | Pins at both ends, forces only at pins, so only push or pull |
| Loads only at joints | Yes | A load mid-member would cause bending |
| Planar (2D) | Yes | Specs table: "Structural configuration: Planar, pin-jointed truss" |
| Linear elastic | Yes | FOS of 2 keeps every member below yield (see note below) |
| Symmetric load split | Yes | Loading bullet: load is "transferred symmetrically to the two longitudinal trusses" |
| Members carry bending | No | Contradicts pin joints: pins mean pull or push, never bend |
| Loads at middle of members | No | Would cause bending, which a truss member cannot carry |

**Note on linear elastic:** Linear elastic is a safe assumption because the FOS of 2 means every member's stress stays at or below half of its yield stress, so the material never yields (deforms inelastically).

## Design 

| Decision | Choice | Reasoning |
|---|---|---|
| Truss type | Warren, 4 panels, no end posts | Fewest members. X-bracing rejected (statically indeterminate). End posts rejected (zero-force members that only add weight). Determinacy: m + r = 15 + 3 = 18 = 2j |
| Truss height | 3 m | Taller truss means smaller chord forces |
| Number of panels | 4 (3 m each) | Even number puts a joint at midspan for symmetry |
| Material | Aluminum (2710 kg/m³, σ_y = 95 MPa, E = 70 GPa) | Buckling depends on E, and aluminum had the best stiffness-to-weight (E/ρ) |
| Cross-section | Hollow circular tubes, t = 2 mm | Material far from the center gives a larger I for the same weight |
| Tension tubes | D_o = 25 mm (A = 144.5 mm²) | Needed A ≥ 138.2 mm². Member CE with self-weight: σ = 46.4 MPa, FOS = 2.05 |
| Compression tubes | D_o = 67 mm (A = 408.4 mm²) | Buckling of AB governs: needs I ≥ 209,413 mm⁴ with self-weight. 66 mm failed, 67 mm passes (I ≈ 215,891 mm⁴) |

## Geometry and Reactions

Warren truss, 4 panels × 3 m, height 3 m, roller at A and pin at I. Pedestrian load of 15 kN per truss is split to the bottom joints: 1.875 kN at A and I, 3.75 kN at C, E, and G.

![Hand calculations, page 1: FBD, reactions, and joints A to D]({{ "/assets/images/truss-work-1.jpg" | relative_url }})

## Member Forces

Solved by method of joints on the left half (A to D). The right half mirrors it: F ↔ D, G ↔ C, H ↔ B, I ↔ A.

![Hand calculations, page 2: joint D, material selection, and tube sizing]({{ "/assets/images/truss-work-2.jpg" | relative_url }})

| Member (mirror) | Force (kN) | T or C |
|---|---|---|
| AB (HI) | 6.289 | C |
| AC (GI) | 2.813 | T |
| BC (GH) | 6.289 | T |
| BD (FH) | 5.625 | C |
| CD (FG) | 2.096 | C |
| CE (EG) | 6.564 | T |
| DE (EF) | 2.096 | T |
| DF | 7.500 | C |

## Self-Weight, Mass, and Deflection

![Hand calculations, page 3: mass, self-weight check, and unit-load method]({{ "/assets/images/truss-work-3.jpg" | relative_url }})

![Hand calculations, page 4: unit-load member forces]({{ "/assets/images/truss-work-4.jpg" | relative_url }})

| Check | Result | Requirement |
|---|---|---|
| Lowest FOS (CE, yield, with self-weight) | 2.045 | ≥ 2.0 |
| AB buckling, 67 mm tube | I = 215,891 mm⁴ ≥ 209,413 mm⁴ | passes |
| Midspan deflection (unit-load method) | 9.12 mm | ≤ 25 mm |
| Mass of one truss | 34.76 kg | minimize |
| Mass of whole bridge (2 trusses) | 69.52 kg | minimize |

## Design Iterations

1. I first considered X-bracing in every panel, but rejected it because it is statically indeterminate (m + r > 2j), so it can't be solved with statics alone.
2. I tried adding vertical end posts, but removed them because they didn't carry any force. By the zero-force member rule, they would only add weight.
3. For the tension tubes, I chose 25 mm instead of 24 mm because 24 mm would sit right at FOS = 2, while 25 mm gives a FOS a little above 2, leaving margin for self-weight.
4. The compression tube started at 66 mm, but after adding self-weight, member AB failed the buckling check (I = 206,088 mm⁴ < 209,413 mm⁴ required). Both 67 mm and 68 mm passed, so I picked 67 mm, the lighter one.

## Recommendations

## Recommendations

My design was controlled by strength, not stiffness. Yield controlled the tension tubes (lowest FOS = 2.045 in member CE), and buckling controlled the compression tubes (member AB needed I ≥ 209,413 mm⁴). Deflection was only 9.12 mm out of the 25 mm allowed, so stiffness was never the limiting factor.

A real bridge design would also need to check weather loads such as wind, rain, and snow, as well as the effect of people walking, running, or jumping on the bridge, since those loads are not static.

## AI Disclosure
I had done this on a doc and on paper and had Claude convert it into a markdown. 