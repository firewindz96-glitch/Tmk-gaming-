# Blender environment and atmosphere notes — R16

Reviewed: 2 December 2026 (Malaysia time)

**Source reel:** [picsbymind — four Blender tutorial recommendations](https://www.instagram.com/reel/DfFUstConIH/)  
**Collection entry:** [R16 in the game reference guide](../references/game-reels.md#r16--four-blender-environment-and-atmosphere-lessons)

## Review scope

The four recommendation cards in the short reel were visually inspected. The original YouTube titles and creators were verified, and their complete on-page transcripts were read. Transcript review does not mean every visual action or node connection in each full video was inspected. Automatic captions can misrecognize technical terms and decimal values.

A separate, small sky-and-fog study was successfully rendered in Blender 4.3.2. It validates the foundations described below, not every tutorial technique. No game assets, Unity scene, Quest build or external add-on was installed or integrated.

## The four original lessons

| Topic | Original tutorial | Proposed priority |
| --- | --- | --- |
| Landscape construction | [That3dGuy — Making a Large-Scale Medieval Castle Environment in Blender](https://www.youtube.com/watch?v=CnwecP25Hto) | High for environment planning and art production |
| Sky and atmosphere | [c g s l a v — Realistic Blender Sky Without HDRIs](https://www.youtube.com/watch?v=v6iILlRZ-vE) | High for lighting and sky studies |
| Space rendering | [WillUrquhart3D — The Easiest Way to Make Space Scenes](https://www.youtube.com/watch?v=tpwVSAN6SkI) | Optional for backgrounds, menus and cinematics |
| Volumetrics | [Nico Linde — Photoreal Volumetrics in Blender](https://www.youtube.com/watch?v=0xZby2ObL6o) | High for atmosphere research; runtime adaptation required |

## 1. Landscape: establish structure before detail

**From That3dGuy's transcript:** At about 2:35–3:44, he blocks out terrain and the castle with simple forms before detailed modeling. The foliage section separates foreground, middle distance and background; distant assets receive less detail. At about 4:41–5:39, he combines ground textures with a painted mask, then reuses that mask to guide grass placement. The castle detailing section adds deliberately placed wear, exposed brick and grime instead of relying entirely on uniform procedural noise. Later chapters layer vegetation and small story details around the composition. [Tutorial](https://www.youtube.com/watch?v=CnwecP25Hto)

**Reusable principle:** Decide what the player needs to understand, establish the large forms, then spend detail where it contributes to that view. Shared masks can keep material transitions and vegetation placement consistent.

**Our proposed game application:** Block out the crossroad, exits and building silhouettes. Preserve traversal and combat sightlines before adding grass, rubble or damaged surfaces. Use a small reusable building kit, with controlled wear variations.

The creator's Scatter Flow performance comparison concerns his Blender viewport and particular scene. It is not evidence of equivalent Unity or Quest performance.

## 2. Sky: coordinate lighting with the visible background

**From Cgslav's transcript:** The base lighting uses Blender 5's multiple-scattering Sky Texture. He then demonstrates two background treatments: a plane with procedural noise, a color ramp and transparency for clouds; or layered sky photographs, blended with gradient masks and matched with color adjustments. Horizon fading helps the backdrop blend into the scene. A final atmosphere layer ties sky and terrain together. See approximately 0:21–1:26, 1:37–5:36, 5:43–9:15 and 9:25–10:33. [Tutorial](https://www.youtube.com/watch?v=v6iILlRZ-vE)

**Reusable principle:** Treat illumination, cloud shapes, horizon color and haze as coordinated controls. A good backdrop should agree with the scene's light direction and palette.

**Version distinction:** The tutorial's multiple-scattering sky is documented in [Blender 5.0](https://docs.blender.org/manual/en/5.0/render/shader_nodes/textures/sky.html). Our local test used the older Nishita model available in Blender 4.3.2; it did not test the newer sky model. Check the installed version before copying settings or scripting enum values.

**Our proposed game application:** Make a few lighting studies, select a palette, and reconstruct an appropriate surrounding sky in the actual engine. A flat backdrop composed for one camera needs a different treatment when players can turn and move around it.

## 3. Space: use contrast and composition intentionally

**From WillUrquhart3D's transcript:** The opening builds a star field from Voronoi distance and a color ramp, mixes different star sizes, and optionally adds colored noise for a nebula. The lighting section uses a strong main light with an optional weaker colored fill to reveal shadowed forms. Later sections adjust compositor glare, exposure, and camera framing; a longer lens is paired with moving the camera to change the foreground/background relationship. See approximately 0:09–1:52, 1:57–3:55, 4:03–6:05 and 6:14–8:22. [Tutorial](https://www.youtube.com/watch?v=tpwVSAN6SkI)

**Reusable principle:** Make the important silhouette readable, then add controlled glow and background detail. Compare the image with effects disabled so that polish does not conceal a weak composition.

**Our proposed game application:** Retain the star field and cinematic framing ideas for an appropriate menu, loading illustration, supernatural backdrop or trailer. These do not currently justify changing the crossroad's theme. Do not transfer a cinematic camera's lens or depth-of-field treatment directly to the player's VR camera.

## 4. Volumetrics: separate overall haze, ground fog and cloud structure

**From Nico Linde's transcript:** He demonstrates three approaches: bounded cubes with a Principled Volume material for general haze; a mapped gradient and color ramp for ground fog that fades with height; and imported VDB clouds for irregular structure. He separates overall haze from distant haze, uses colors that match the sky, and shows noise/mapping animation as a visual option. The chapters begin around 1:43, 2:55 and 3:24. His emission controls are part of his artistic setup, not a required physical fog model. [Tutorial](https://www.youtube.com/watch?v=0xZby2ObL6o)

**Reusable principle:** Control where atmosphere exists, its density, its vertical falloff and its color independently. Judge depth separation and subject visibility together.

**Our proposed game application:** Test distant street haze and localized mist around selected props. Place enemy-sized markers at intended encounter distances and compare the same view with fog enabled and disabled. Select density from scene scale and visibility requirements; transcript numbers are not universal presets.

The tutorial also uses photo projection for a largely controlled camera. Check how any projected texture behaves from all playable viewpoints. Confirm the source and terms of any photograph or VDB before importing it.

## Practical Blender foundation workflow

This is our own compact study workflow, supported by Blender's node documentation and the local test. It is not a full reconstruction of the four videos.

1. Create simple geometry at the intended scene scale, with clear foreground, middle-distance and distant markers.
2. In the World shader, connect Sky Texture **Color** to Background **Color**, then Background to World Output **Surface**. Choose a sky model supported by the installed version. Set light direction and exposure before adding fog.
3. For bounded fog, use a closed mesh with outward-facing normals. Give it a material with Principled Volume connected to Material Output **Volume**, with **Surface** unconnected.
4. Begin with low density and compare against a clear render. Adjust the volume's size together with density.
5. If uniform fog is too smooth, use texture coordinates, Noise Texture, ColorRamp and a Multiply control to drive density. This was the independently tested variation. A height-gradient variant from the tutorial remains a separate next study.
6. Add any ground gradient, cloud structure or subtle emission one change at a time. Keep the original clear view available for comparison.
7. Record Blender version, render engine, scene scale, sky controls and density controls with the study. Evaluate the result again in the game's actual renderer before adoption.

**Primary documentation:** [Sky Texture, Blender 4.4](https://docs.blender.org/manual/en/4.4/render/shader_nodes/textures/sky.html) · [Sky Texture, Blender 5.0](https://docs.blender.org/manual/en/5.0/render/shader_nodes/textures/sky.html) · [Principled Volume](https://docs.blender.org/UATEST/manual/en/4.5/render/shader_nodes/shader/volume_principled.html) · [Volume materials](https://docs.blender.org/manual/id/dev/render/materials/components/volume.html) · [Geometry Nodes instances](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/instances.html)

Blender's volume documentation distinguishes bounded mesh volumes from a volume filling the entire world. For a daylight study, use the bounded setup so that the extent of the atmosphere remains controlled. Instances share geometry data; realizing them increases unique geometry and memory use. Preserve instancing when it suits the next operation, and verify the export requirements separately.

## What was tested

**Independent study:** Blender 4.3.2, Cycles, CPU, 384 × 256 pixels, 32 samples.

| Foundation | Observed result |
| --- | --- |
| Nishita Sky → Background → World Surface | Constructed and rendered successfully |
| Closed box with Principled Volume and no surface shader | Every mesh edge belonged to two faces; volume rendered |
| Generated coordinates → Noise → ColorRamp → Multiply → Density | Constructed and rendered successfully |
| Clear and fog views of the same three depth markers | Fog reduced contrast and softened visible shadows; all markers remained visible |

The illustrative box measured 24 × 36 × 8 Blender units, with a 0.04 density multiplier and 0.3 anisotropy. These are study-specific values. The installed build lacked OpenImageDenoise, so denoising was disabled and the small renders contain sampling noise.

**Not tested:** Blender 5 multiple-scattering sky; the exact cloud-plane or photo-compositing setups; height-gradient fog; VDB imports; landscape generation; procedural stars; asset export; Unity/Quest rendering; multiplayer performance. The simple render demonstrates node compatibility and a visible fog effect, not production quality or a headset performance budget.

## Applying the lessons to the prior Unity/Quest plan

The actual game repository, Unity version, render pipeline and headset target must be inspected before implementation. The prior plan is useful context, not evidence of the current configuration.

| Area | Proposed adaptation | Acceptance evidence |
| --- | --- | --- |
| Layout and detail | Establish the crossroad and exits before decoration; reuse masks for related surface and foliage placement | Walk the layout and inspect spawn areas, paths and sightlines |
| Vegetation | Use detail levels and shared assets appropriate to viewing distance | Inspect transitions and measure actual device frame time |
| Sky | Use a surrounding sky representation that remains coherent as the player turns | Check the horizon and lighting from multiple positions and directions |
| Atmosphere | Start with the actual pipeline's supported fog, then evaluate localized effects only if needed | Compare clear/fog views; enemies and attack cues stay readable |
| Cinematic effects | Reserve strong lens changes, depth of field and glare for suitable non-gameplay shots | Review the intended output separately from the player camera |

Unity 6.0's [render-pipeline comparison](https://docs.unity.com/en-us/engine/6000.0/manual/render-pipelines/choose-a-render-pipeline/feature-comparison) lists ordinary fog in URP, while native local volumetrics are an HDRP feature; HDRP is not listed as supporting mobile VR. If the project remains standalone Quest, select an appropriate effect within its supported pipeline and profile on-device. A Blender shader graph is a visual and authoring reference, not a validated game-side effect.

## Future Codex use

For environment, lighting or fog work, consult this note together with R05, R09 and R14 for modular environments, and R12 for Blender tooling. Pick one relevant technique, translate it into a focused task, and record what was actually verified. Select tools and assets only after checking the target project's instructions and source terms.

**Current status:** source lessons reviewed through their transcripts; a small independent sky/volume foundation study completed; application to the game remains proposed.
