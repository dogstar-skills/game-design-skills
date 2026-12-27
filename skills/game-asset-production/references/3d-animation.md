# Models, rigs and animation

## Prepare and inspect the model

Block out dimensions, silhouette and contact points against the target camera and collision shape. Set units, axes, pivot and attachment points before detailing. Place edge loops around bending joints, unwrap UVs and inspect seams and normals before baking or painting. Match material slots, texture channels and resolution to the target renderer. Check triangle counts, materials and texture memory against project budgets on the exported asset.

Reimport into a clean context and measure orientation, bounds and scale. Fix conversion once at the responsible export or import step. Recheck attachments and collision. If over budget, simplify low-impact geometry, textures or material passes, then compare silhouette, shading and runtime cost at expected distances.

## Bind and test movement

Align the skeleton hierarchy, rest pose and joint axes. Bind the mesh, normalize weights and test deformation at extreme bends and twist joints. Correct joint placement, deformation topology or weights before compensating with poses.

Derive contact frames, duration and interruptions from the action rules. Assign each displacement to animation or gameplay so movement is applied once. Block key poses, refine timing and align transitions and event markers. After export, check retargeting, foot sliding, clipping, loop seams and repeated actions against obstacles. Compare rendered contact with collision and gameplay timing. Recheck shared clips when a rig changes.
