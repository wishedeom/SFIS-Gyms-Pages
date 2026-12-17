# Biological computer prototype gallery

Third-party reference images are marked **PROTO** and reproduced as resized WebPs.

| Gallery file | Source and author | License |
| --- | --- | --- |
| `references/cajal-branching-PROTO.webp` | [Purkinje and granule cells](https://commons.wikimedia.org/wiki/File:PurkinjeCell.jpg), Santiago Ramón y Cajal | Public domain |
| `references/mycelium-PROTO.webp` | [The root-like Mycelium of a fungus](https://commons.wikimedia.org/wiki/File:The_root-like_Mycelium_of_a_fungus.jpg), FungiFriendly | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `references/heatsink-PROTO.webp` | [Control PCB Heatsink](https://commons.wikimedia.org/wiki/File:Control_PCB_Heatsink.jpg), tony_duell | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |

The four concept assets are **AI-generated PROTO** from OpenAI ImageGen. The project captures `biomass-metal-frame-PROTO.png` and `biological-local-pulses-PROTO.png` were used as visual references for material and palette.

| Gallery file | Prompt direction |
| --- | --- |
| `concepts/dendrite-rack-PROTO.webp` | Three branching tissue fans mounted to an open frame in a service room. |
| `concepts/membrane-stack-PROTO.webp` | Replaceable membranes on drawer rails and a shared backplane. |
| `concepts/suspended-spine-PROTO.webp` | A horizontal suspended node with folded tissue lobes and braided links. |
| `concepts/tissue-interface-PROTO.webp` | Assembled and exploded views of a fictional tissue pad mount with a steel clamp and ceramic spine. |

`concepts/dendrite-over-spine-PROTO.webp` is **AI-generated PROTO**, using the dendrite-rack and suspended-spine concepts as references for a cutaway with the dendrite fans on the upper deck and the hanging spine below.

`concepts/dendrite-growth-wall-PROTO.webp` is **AI-generated PROTO**, using the earlier two-level cutaway as the reference. The brief reworks the upper wall into five stages of fictional dendrite growth, with roots entering the suspended spine beneath the deck.

The Blender blockout and tissue interface are procedural PROTO models. The reduced interface uses a tangent-space normal bake from the authored high-detail tissue mesh. The Godot preview reuses the project's living-tissue shader on the suspended lobes. Gallery concept images remain separate from the geometry and bake.
