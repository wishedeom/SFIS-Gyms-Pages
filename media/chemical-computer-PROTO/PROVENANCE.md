# Chemical computer prototype gallery

## Reference photographs

The gallery uses resized WebP copies. Each copy is a third-party reference marked **PROTO** and carries the source license for that photograph.

| Gallery file | Work and creator | License |
| --- | --- | --- |
| `references/reaction-waves-PROTO.webp` | [Belousov Zhabotinsky reaction](https://commons.wikimedia.org/wiki/File:Belousov_Zhabotinsky_reaction_(4013035510).jpg), Stephen Morris. Chemistry by Michael Rogers. | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |
| `references/microfluidic-chip-PROTO.webp` | [Microfluidic chip for point-of-care medical devices](https://commons.wikimedia.org/wiki/File:Microfluidic_chip_for_point-of-care_medical_devices.jpg), FMNLab | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `references/glass-reactor-PROTO.webp` | [Bioreactor for cell culture in the laboratory](https://commons.wikimedia.org/wiki/File:Bioreactor_for_cell_culture_in_the_laboratory.jpg), Habin Zhang | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `references/sight-glass-PROTO.webp` | [Sight glass](https://commons.wikimedia.org/wiki/File:Sight_glass.jpg), jasonwoodhead23 | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |
| `references/pipe-manifold-PROTO.webp` | [Close view of pipes and valves on a machine in an industrial setting](https://commons.wikimedia.org/wiki/File:Close_view_of_pipes_and_valves_on_a_machine_in_an_industrial_setting.jpg), Nenad Stojković / Shixart1985 | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |

## Project reference and concepts

The [chemical dye loop](../red-liquid/chemical-ai-dyes-loop-PROTO.mp4) is a capture of the existing project shader in `prototypes/red-liquid-PROTO/red_liquid.gdshader`. Its still was provided to OpenAI ImageGen as a fluid-motion and color reference for the following **AI-generated PROTO** concept studies.

| Gallery file | Prompt direction |
| --- | --- |
| `concepts/cascade-PROTO.webp` | Stepped horizontal cassette banks, transparent liquid paths, return manifolds, and a service aisle. |
| `concepts/columns-PROTO.webp` | Twin banks of glass bubble columns, a central aisle, secondary containment, and an overhead trolley. |
| `concepts/plates-PROTO.webp` | Low slide-out reaction plate rack, flat chemical-wave readouts, and one withdrawn plate. |
| `concepts/detail-PROTO.webp` | Assembled and exploded study of a removable windowed cassette, seals, serpentine channel plate, couplings, and optical pickups. |

The concepts are design exploration. Dimensions, interfaces, and material choices are provisional.

## Connected glassware concepts

OpenAI ImageGen used the earlier bubble-column concept as the material and palette reference. These three **AI-generated PROTO** directions explore distinct arrangements of continuous glass tubing, straight cylinders, spherical bulbs, and tapered flasks.

| Gallery file | Prompt direction |
| --- | --- |
| `concepts/glassware-serpentine-PROTO.webp` | Wide serpentine wall rack with long parallel runs and lower returns. |
| `concepts/glassware-bulb-tree-PROTO.webp` | Freestanding vertical tree with a central spherical junction and staggered branches. |
| `concepts/glassware-oval-loop-PROTO.webp` | Low oval circuit with nested returns and an inner bypass. |

## Oval loop blockout and flask detail

- `concepts/oval-loop-flask-detail-PROTO.webp` — **AI-generated PROTO**, made with OpenAI ImageGen using the selected oval-loop concept as a continuity reference. The brief requested a pear flask, orthographic views, and a close-up of a split stainless collar, gasket, and union.
- `blender/chemical-oval-loop-PROTO.blend`, `blender/chemical-flask-high-PROTO.blend`, and `blender/chemical-flask-reduced-PROTO.blend` — authored procedural Blender geometry based on the concepts. The reduced model retains open bores, bolts, and vessel volume. Its packed `flask-collar-normal-PROTO.png` was baked from the modeled high-detail collar to the UV-mapped reduced collar in Blender. No concept pixels are used in the models or the bake.
- `viewer/` — independent Godot project and web demo for the chemical computer. The preview stills and orbit clip show these models. The concept image is displayed alongside the model as a separate prototype reference.

## Remaining oval loop components

- `concepts/oval-loop-vessels-detail-PROTO.webp` and `concepts/oval-loop-routing-detail-PROTO.webp` — **AI-generated PROTO**, made with OpenAI ImageGen using the oval-loop design for continuity. The briefs covered the cylinder and bulb hardware, the transfer union and bundled lines, and the braced frame.
- `blender/chemical-oval-loop-detail-PROTO.blend` and the individual cylinder, bulb, transfer, and chassis projects — authored geometry, with separately editable high and reduced meshes. The reduced parts share the projected collar normal map on the machined fittings and frame bushings.
- `viewer/chemical_source.gdshader` reproduces the project’s existing `prototypes/red-liquid-PROTO/red_liquid.gdshader`. `viewer/chemical_surface.gdshader` maps its live output onto the contained liquid. The concept images remain separate reference art.
