# Assembly guide illustration provenance

The 40 PNGs packaged alongside this guide are CAD-derived explanatory diagrams, not original fabrication drawings, measurements for production, or independent evidence of a completed machine.

## Source and revision identification

- [SnakeOilXY/ProosaXY main assembly STEP archive](../../src/MAIN-ASSEMBLY.step.zip). The assembly geometry and component names are used as the reference for the rendered components, positioning and exploded relationships.
- [MAIN.FCStd](../../src/freecad/component-assembly/MAIN.FCStd), document metadata modified 2025-02-01.
- [bed-assembly.FCStd](../../src/freecad/component-assembly/bed-assembly.FCStd), metadata modified 2024-02-08.
- [frame-assembly.FCStd](../../src/freecad/component-assembly/frame-assembly.FCStd), metadata modified 2023-06-14.
- [Original fabrication drawing](../frame/frame-extrusion-drawing.pdf), title-block date 2023-06-03. Refer to it for actual tool-access locations, not the explanatory renders.
- Dates above are CAD document/title-block metadata, not a release tag. The inspected local archive’s exact upstream commit has not been established. The historical H-member and 1515-bracket differences are explicitly noted in the guide.

## Generation method

Tessellated geometry from the upstream STEP assembly was projected into orthographic CAD views with each component's local-to-assembly placement. Selected parts were highlighted in orange, teal and gold while the surrounding structure was gray. Certain components were deliberately translated in exploded views to illustrate joint access, insertion direction or fastener position. English leader labels and orientation markers describe the main assembly. The views are not a new CAD design and contain no private device information, photos or wiring. The belt-plane figure marks modeled pulley positions and explicitly states that it is not a belt path. Triple-Z position labels are schematic physical locations, not firmware motor identifiers. PNGs retain their original render dimensions and were optimized to a 256-color palette for repository-friendly storage.

## Authors and licensing

Original project and geometry: SnakeOilXY and the contributors to ProosaXY. The proposed guide and explanatory annotations are offered under GNU GPL v3.0, in keeping with the upstream [license](../../LICENSE) and [copyright notice](../../README.md#5-copyright-notice). Preserve original source references and third-party notices. The upstream repository credits Annex Engineering (Sherpa Mini, ANNEX Engineering License), EVA-3D (EVA 2.3, GPL v3), Grégoire Saunier (BearExxa, GPL v3), Voron Design (DIN-derived parts, GPL v3), and Prusa Research (modified Original Prusa MK3 source/design parts, GPL v2, as stated in upstream README); individual component licenses are not superseded by this proposed documentation. Component source links appear in the upstream README. Source geometry is available in the files above; this contribution does not replace or modify it.
