# ProosaXY: a community assembly guide

**Standard MK3/S CoreXY conversion | Illustrated build sequence | Community draft V2 for maintainer review**

This guide complements the [ProosaXY project README](../README.md). It turns the public CAD, fabrication drawings, parts list and assembly notes into a practical sequence for builders. The reference configuration is the standard-size **8 mm smooth-rod, triple-Z, single V6** machine; alternatives are explicitly separated. It is not a new hardware revision, a universal electrical schematic, or an official approval to build or operate the printer.

![Standard ProosaXY assembly, rendered from upstream CAD](assembly-guide/cover.png)

*Figure 1. Standard-size assembly. Printed parts are highlighted; panels are omitted to expose the structure. The actual machine may differ by revision.*

> **Safety and scope.** This guide is a documentation contribution cross-checked by the contributor against the repository geometry and source material. It is not independently validated by a complete physical build. Read the upstream [irreversibility warning](../README.md#3-warning---read-this) first. The conversion involves drilling original metal components and shortening shafts and leadscrews. Such changes cannot simply be reversed. If an instruction, drawing, kit or physical part disagrees, stop and resolve the difference against the specific revision before machining, powering, heating or moving the machine.

## Contents

1. [Select your exact build](#select-your-exact-build)
2. [Tools, BOM and printed parts](#tools-bom-and-printed-parts)
3. [Prepare parts and metalwork](#prepare-parts-and-metalwork)
4. [Frame assembly: 13 illustrated stages](#frame-assembly)
5. [Build the Z system and moving bed](#z-system-and-moving-bed)
6. [Build the XY gantry](#xy-gantry)
7. [Default V6-compatible toolhead and filament path](#toolhead-and-filament-path)
8. [Belts and mechanical alignment](#belts-and-mechanical-alignment)
9. [Electronics and cable management](#electronics-and-cable-management)
10. [Commissioning gates](#commissioning-gates)
11. [Optional modifications](#optional-modifications)
12. [Troubleshooting, review items and sources](#troubleshooting-and-review)

---

<a id="select-your-exact-build"></a>
## 1. Select your exact build

The ProosaXY conversion reuses parts of the Original Prusa MK3/S family to create a compact CoreXY structure. The two rear motors drive two independent belt loops. Both motors participate in XY positioning. The bed moves along Z on the vertical shafts. A third Z support is included in the later standard assembly. Select the architecture, then order matched parts rather than collecting every STL in the repository.

| Decision | Standard reference in this guide | Upstream alternatives (see section 11) |
|---|---|---|
| Machine size | Standard full-size ProosaXY | ProosaXY Mini has its own dimensions, CAD and documentation. Do not mix shaft lengths. |
| XY guidance | 8 mm shafts and LM8UU bearings | MGN9H X-axis or carrier upgrade, HS variant using 10 mm bearings (as described by the front-tensioner mod) and other variants: separate fit and travel checks. |
| Z system | Three lead screws/supports, three guide shafts | Dual Z is optional; synchronized and independently driven triple Z require different control arrangements. |
| Toolhead | V6-style single hotend, Sherpa Mini | Dragon or Voron-style Volcano mount; Bambu-style carrier is a separate modification. |
| Belt tension | Standard toolhead belt holders/tensioners | Front belt tensioners change the hardware and clearances. |
| Idlers | Matching F623RS bearing-stack configuration | Toothed-idler carrier variants have different pockets, offsets and fasteners. |
| Electronics | Upstream SKR Pro Klipper sample; confirm your own controller and ratings | Donor board reuse or another controller; independent triple Z requires a driver per motor. |
| Cooling/display | Appropriate rated hotend and part fans; donor display if retained | AUX fan, mini12864 display, enclosure accessories or other upstream-provided mounts. |
| Panels | Semi-enclosure is the upstream default; plan the panels. | Fit panels after cold motion checks so wiring and clearance stay visible. Full top-hat enclosure is not the default. |

Record the exact download date or commit, toolhead variant, bearing type, Z arrangement, electrical board model/revision and hotend/sensor part numbers. Keep the STL set, BOM, CAD and configuration together. Do not use photographs from a different revision as machining templates.

**Terminology and evidence:** Default means upstream ProosaXY standard configuration; donor means a part reused from the original MK3/S. Documented means stated by upstream; CAD-observed means counted or measured in the inspected assembly; confirm marks a variant-specific or physically unverified item. Unless a source is linked, verify numerical observations in your selected revision. File metadata dates identify inspected CAD, not release tags.

### Orientation and terminology

Stand at the side carrying the original Prusa front plate and display. That is **front**. The two rear XY motors are at the opposite side. Left and right refer to this viewpoint. The diagram colors identify parts under discussion, not a required filament color. F = front, B = back, L = left, R = right; lettered extrusions A through I are the drawing IDs.

![Frame orientation and bed structure](assembly-guide/base.png)

*Figure 2. The 2020 frame, 1515 bed subframe and front/rear orientation.*

<a id="tools-bom-and-printed-parts"></a>
## 2. Tools, BOM and printed parts

### 2.1 Tools

- A flat reference surface, machinist's square, calipers or rule, tape measure, straightedge and marker.
- Metric hex keys (including the keys for M3 and M5 fasteners), small spanners, tweezers and suitable fastener drivers; select the tool by screw-head type.
- Clamps, a drill guide or drill press and correctly sized drill bits for the verified drawing, deburring tools, cutting fluid when appropriate, eye protection and swarf collection.
- For required cutting: an appropriate tool for hardened rods and leadscrews, a fixture that protects the bearing surface and motor, a means to chamfer the finished end and protective equipment. If you lack suitable equipment or experience, have a machine shop perform the cutting and drilling.
- Heat-set-insert iron with a suitable tip, belt-position jig, bearing-stack holder, Z mount aligner and POM nut fitting tool.
- Continuity/voltage meter, rated crimp tools and terminals, insulation, cable sleeves and strain relief for the chosen controller and PSU. Work on disconnected equipment; mains wiring requires a qualified person.

Do not reuse cracked printed parts, pitted rods, binding bearings, damaged heaters, connectors showing heat discoloration or degraded belts. Catalogue odd-length bolts before starting, including square nuts and slot nuts. Match the slot profile and screw head clearance; different extrusion manufacturers may not accept the same nuts.

### 2.2 Procurement references and revision-specific counts

Start from the [current BOM entry point](BOM/readme.md) and its linked spreadsheet. The [frame BOM](BOM/bom-frame.md) and [historical BOM](BOM/readme-backup.md) are useful cross-checks, not independent shopping lists to add together.

**Unresolved revision discrepancy.** The inspected MAIN.FCStd (metadata modified 2025-02-01) and bed-assembly.FCStd (modified 2024-02-08) show 2 × H (240 mm) and 2 × I (225 mm) in the modeled bed rectangle, with four end-face joints and no visible modeled 1515 brackets. The [extrusion drawing](frame/frame-extrusion-drawing.pdf) (title block 2023-06-03) and [frame BOM](BOM/bom-frame.md) explicitly list 3 × H and 2 × I; the BOM also lists six 1515 brackets. These are differing source observations, not evidence that one version supersedes the other. Check hidden or suppressed CAD items and your own revision before ordering; do not mix them.

| ID | Profile | Length (mm) | Reference assembly count | Location |
|---|---|---:|---:|---|
| A | 2020 | 400 | 4 | Left/right, front-rear, bottom and top |
| B | 2020 | 370 | 2 | Front/rear base, full width |
| C | 2020 | 340 | 2 | Rear outer uprights |
| D | 2020 | 330 | 3 | Front/rear top; inner rear crossmember |
| E | 2020 | 350 | 2 | Side mid-level rails |
| F | 2020 | 340 | 2 | Front outer uprights |
| G | 2020 | 320 | 2 | Inner rear uprights |
| H | 1515 | 240 | 2 modeled; 3 in drawing and frame BOM (unresolved) | Bed subframe; third H position not identified |
| I | 1515 | 225 | 2 | Moving bed subframe |

A–G total 17 lengths of 2020. The inspected four-member bed rectangle is a CAD observation, not a maintainer-confirmed correction to all revisions. The main frame contains 14 modeled 2020 corner brackets: four at the front bottom, four at the rear bottom, two beneath the side rails E, two beneath the inner crossmember D, and two beneath the front upper D. The linked frame BOM lists six 1515 brackets, whereas the inspected modeled bed rectangle uses four end-face joints without visible modeled 1515 corner brackets. Confirm the selected bed construction before purchasing extra brackets or substituting fasteners.

For reference, the frame CAD yields 26 M5×16 blind-connection bolts, 28 M5×10 bolts for the 14 brackets, and ten M5×12 mounting bolts at the front plate (verify bolt head clearance against your front plate). These counts exclude the feet, motion system, DIN rails and optional accessories. Keep the BOM totals and actual bolt lengths distinct. Do not take an isolated subtotal as a full-machine count.

The BOM also distinguishes six-millimetre GT2 belt, two 20-tooth drive pulleys, flanged bearing stacks, MR115 shaft support bearings, the Sherpa Mini hardware, heat inserts, POM lead nuts (check lead and flange compatibility), guide rods, linear bearings, a third Z motor, 35 mm DIN rails and optional electronics/fans. Confirm the count of bearings and idlers for the chosen carrier version; the [historical BOM](BOM/readme-backup.md) lists 30 F623RS bearings; this is not an established count for every CAD or idler variant. Count stacks at each modeled position before ordering.

### 2.3 Reused hardware

A standard conversion can reuse the original front plate, suitable 8 mm rods and LM8UU bearings, MK52-style heated bed and original metal bed carrier, appropriate motor/lead-screw assemblies, hotend components, fans, P.I.N.D.A./SuperPINDA probe if compatible, display, filament sensing hardware and power supply as appropriate. Compatibility is not guaranteed solely because a part came from an MK3 family printer. Verify its revision, condition and electrical ratings. Count the installed drive pulley teeth: the belt travel per revolution is tooth count × belt pitch (for example, 20 teeth × 2 mm = 40 mm, versus 16 teeth × 2 mm = 32 mm). Confirm this in the selected firmware, rather than copying a donor configuration.

### 2.4 Print orientation and calibration

Use the author's [STL printing notes](../STLs/readme.md). Their starting settings are 0.2 mm layer height, five perimeters, five top and bottom layers, 30% gyroid infill and outer/inner/infill widths of 0.4/0.45/0.5 mm. They are reference settings, not a guarantee of strength. Prefer suitable heat-resistant structural materials; motor mounts and the toolhead may require higher temperature resistance than other parts. Filled decorative materials can be brittle or exhibit creep. Check actual material properties and fit.

Print the [SnakeOil calibration tool](snakeoil_test_tool.md) before production parts. Let it cool completely; compare its nominal 100 mm dimension and test the rod, LM8UU, MR115 and screw fits. Use the slicer's specific material shrink compensation as described by the upstream guide, then reprint and measure. Its published goal is very tight; do not confuse a nominal target with a tolerance guaranteed by consumer calipers or all print processes. A poorly calibrated jig can shift machining hole centers. The [drill-jig notes](../STLs/tools/drill%20jig/readme.md) also require its 130 mm overall reference to be checked.

The STL library specifies build-plate support for the POM-nut mounts and a custom support inside the Y-carrier channel. Inspect the author's support image. Remove all support material from the bearing and belt passages. Test a single heat insert, bearing, spacer and nut in a representative printed part before making all of them.

### 2.5 Printed-parts planning sheet

File stems here identify families; use the matching filenames in the [STL tree](../STLs/) for the selected variant. Files starting with a quantity prefix should still be checked against the actual assembly. Do not print duplicate alternatives.

| Area | Standard part families | Qty / choice |
|---|---|---|
| Z | Z motor mounter; POM nut mounter; bed LM8UU mounter | 3 each for triple Z |
| Z guide rods | left-loose bottom/top; right-pref bottom/top | left variants 2 each; right variants 1 each |
| Bed | bed cable mounter and cover; appropriate extrusion end covers | 1 each as applicable |
| XY motors | left and right motor mount base, cap and spacer; motor shaft spacer | 1 per motor side; shaft spacer 1 in main CAD |
| Y carriers | matching F623RS or selected toothed-idler carrier; carrier caps | 2 each; do not mix |
| Y guides | rod mounts, rod caps and mirrored caps, long/short spacers | 4 mounts; 2 of each cap flavor; 4 spacers of each type as CAD/BOM require |
| X carrier | carrier body, top/bottom bearing caps, cable mount, probe mounter | 1 each |
| Standard belts | belt holders and tensioner caps | 2 each, unless replaced by matching mod |
| Default hotend | V6 front/back mount; common hotend bottom mount | 1 each; alternatives require different matched mounts |
| Extruder | Sherpa Mini mount and C_ body parts, filament arm | 1 each; collet style must match kit |
| Fans | back fan mounter, duct spacer, back fan spacers, selected EVA duct | 1, 1, 3, 1 |
| DIN mounts | back DIN holders, bottom DIN holders | 4 and 2; controller adapters depend on hardware |
| Filament sensor | matching Bear sensor housing and cover, arm/lever, cable cover | 1 each as appropriate |
| Display | donor adapter arms (normal + mirrored), spacers | 1 each arm, 2 spacers |
| Feet | M5 or M6 compatible foot mounts, optional TPU foot pads | 4 matched sets |
| Service tools | bearing stack holder, belt-position jig, Z aligner, POM tool, calibration tool | 1 each |
| Default semi-enclosure | matching panel parts | fit after cold travel and wiring checks |
| Optional | cable clips, spool holder, AUX fan, alternate display, motor supports | inspect selected assembly; defer until motion and wiring checked |

<a id="prepare-parts-and-metalwork"></a>
## 3. Prepare parts and metalwork

**Gate before cutting or drilling:** inspect the physical donor parts, compare their dimensions with the chosen main CAD and all three drawings, verify hole centers from controlled datum edges, and double-check whether a purchased frame kit has already been fabricated. A later CAD revision may differ from an older fabrication drawing. Never duplicate machining blindly.

The [extrusion drawing](frame/frame-extrusion-drawing.pdf) specifies the profile type, end tapping and tool-access hole positions. For the drawn 2020 connections, the M5 tapped ends are nominally 15 mm deep and the tool-access holes are 5 mm. For 1515 members, the drawing specifies M3 tapped ends nominally 10 mm deep and 3 mm access holes. Confirm slot geometry, screw-head passage, tapped depth and actual thread engagement on a sample joint before machining the full set.

The following positions are a reading aid only, not a substitute for the two-view drawing.

| ID | Access-hole location shown in the drawing |
|---|---|
| A | 40 mm from the designated end |
| B | 10 mm and 360 mm in the depicted transverse views; consult both views for all four accesses |
| C | 10 mm from the designated end in both required faces |
| D, E | No access holes shown |
| F | 10 mm and 100 mm from the designated end in the front view; 10 mm in the side view |
| G | 60 mm in one view, 80 mm in the other |
| H | No access holes shown |
| I | 7.5 mm from each end in the corresponding view (225 mm total) |

Mark the extrusion IDs, end datum and face orientation with removable tape. A 340 mm C and F are not interchangeable after machining. When the kit contains pre-tapped profiles, check hole depth and squareness rather than re-tapping. Use a jig or controlled fixture, inspect clearance with the real screw and wrench, deburr without gouging, and remove every metal chip.

The original Prusa front plate and bed carrier require revision-specific modification: see the [center-frame drilling PDF](frame/mk3-center-frame-drilling.pdf) and [bed-frame drilling PDF](frame/mk3-bed-frame-drilling.pdf). Remove electrical and heat-sensitive components from the machining area, including the bed heater and electronics. Compare existing holes, identify which are enlarged and which are new, and use the original PDFs to establish the actual fastener and hole sizes; do not work from a scaled printout unless its scale is checked.

![Front plate and bed carrier separated from the frame](assembly-guide/jig.png)

*Figure 3. Donor metal parts are removed and separately prepared before final assembly.*

The guide shafts and leadscrews must be shortened to fit your assembled, measured frame and Z mount geometry. The [upstream README](../README.md#3-warning---read-this) describes required cutting but does not establish a universal cut dimension. Distinguish the complete guide-rod length from the integrated motor leadscrew protrusion measured from the motor mounting face; measure each against the actual CAD and assembled frame before making irreversible cuts. Machine only the free end of an integrated motor leadscrew, never near the motor; do not clamp across a precision bearing surface or let abrasive grit or heat reach bearings, motors, or electronics. Smooth and chamfer the new ends; test that the intended POM nut or bearing enters without damage. The two 370 mm X shafts and two 330 mm Y shafts remain the lengths shown in the standard main assembly.

<a id="frame-assembly"></a>
## 4. Frame assembly: 13 illustrated stages

The original frame uses end-face screws captured in extrusion slots. The beam slides over a screw head that is then tightened through the drilled tool-access hole. This is not equivalent to relying only on the external corner brackets. Reinforcement brackets supplement the blind joints.

This assembly order is reconstructed from the main CAD and has not been independently test-assembled. Before closing a slot, check the CAD for all nuts it must carry. Keep fasteners loose enough to align until the cage has been squared. An assistant or temporary blocks can support long or elevated members. Do not move the frame unsupported.

### F01. Trial fit the two base A rails and two full-width B crossmembers

**Parts:** A 400 ×2; B 370 ×2; four M5×16 blind-joint screws.

On the flat surface place B across the front and rear, with the two A rails between B. Pre-thread the screws into the end faces of the A rails just far enough that their heads slide into the B slots. Trial fit one connection and confirm the hex key can reach the screw through the designated B access hole. Then remove B again: the open A slots will be needed to slide on the inner G uprights.

**Check:** the bare base perimeter is nominally 370 mm wide and 440 mm deep in the reference CAD; compare the same datum corners. The B ends are flush with the A outer edges. This is a trial fit, not final tightening.

![F01 base trial fit and screw-head access](assembly-guide/f01.png)

### F02. Install the two inner rear uprights G

**Parts:** G 320 ×2; two M5×16 blind-joint screws; preload the required slot nuts for feet, Z mounts and brackets.

Fit the bottom screw to each G. The access holes for the later rails E and inner D belong toward the upper end. Slide the screw heads into the upper slots of the base A rails from the accessible ends. Put both uprights at the matching datum and use the holes in A to snug the joints. Support them while adding the rails. Preload the right and left slot nuts for later bottom brackets, motor mounts, feet and DIN holders before closing the slots.

**Check:** the inner G centerlines are approximately 350 mm apart in the reference CAD. Their final position is 50 mm forward of the C centerline, leaving about 30 mm between the 20 mm profile faces. The G rail positions must be identical on both sides.

![F02 inner G uprights and sliding joint](assembly-guide/f02.png)

### F03. Fit the mid-height side rails E

**Parts:** E 350 ×2; four M5×16 screws.

Set the rear screw head of each E in its corresponding G front slot. The front screw head remains available for the F upright. Insert Z-mount and bracket slot nuts in the E and G slots now, before installing the top rails. Support E at equal heights using blocks; tighten the rear connection through the correct G hole just enough to hold it. The reference G access hole for E is 80 mm below the top.

**Check:** E rails should be level and parallel. Their centers are about 250 mm above the base-A centers. Actual hole locations, not a rounded height, establish the joint.

![F03 mid-level side rails E](assembly-guide/f03.png)

### F04. Fit the inner rear D crossmember

**Parts:** D 330 ×1; two M5×16 screws.

Preload additional slot nuts on D for the motor mounts, brackets, later cable mount and DIN holders. Fit screws to D, then slide both ends down the inward-facing G slots simultaneously. The crossmember sits above E: the reference G access hole is 60 mm below the top. Snug both sides without forcing the G rails outward.

**Check:** D and G occupy the same rear plane; D center is nominally 20 mm above E center. D should fit between G without widening the frame.

![F04 inner rear D crossmember](assembly-guide/f04.png)

### F05. Fit the upper A rails onto G

**Parts:** A 400 ×2; six M5×16 screws including the four A end screws for subsequent connections and the two G upper screws.

Pre-thread both ends of upper A and the upper faces of G. Slide the lower slot of A over the G upper screw heads from the rear. Align the A access holes and snug the joint from above. Keep front and rear ends accessible for outer uprights and any later slot nuts. Support the free ends until the front and rear outer uprights are installed.

**Check:** the upper and lower A rail rear ends align in plan. The upper A centerline is approximately 340 mm above the base-A centerline.

![F05 upper A rails](assembly-guide/f05.png)

### F06. Add outer uprights F and C

**Parts:** F 340 ×2 at the front; C 340 ×2 at the rear; four M5×16 base-end screws.

Identify F using its additional access hole, then check all holes face their intended tool-access directions. Slip the F rear slots over the E front and top-A front screw heads. Use the corresponding front holes to snug those joints. The C uprights capture the rear A screw heads. Install the base-end screw heads but keep B unattached until the next stage.

Preload the F and C slots for the front metal plate, Y rod supports, top crossmember brackets and optional supports. End access will disappear when the upper crossmembers are fitted.

**Check:** the two F pieces are on the display side; the C pieces are at the rear. The front A and E joints on each side are both seated. The upright bottoms align with the intended top faces of the B base rails.

![F06 outer uprights F and C](assembly-guide/f06.png)

### F07. Refit the two base B rails

Use a helper or support blocks to hold the cage. Slide each B laterally so its top slot receives the outer-upright bottom screw heads and its inward-facing side slot receives the corresponding A end screw heads. Feed any trapped M5 slot nuts before centering B. The inner face of a screw head should seat correctly without forcing the profile open.

Snug each of the existing eight screws through its corresponding tool-access hole in B only after all four corners engage. Keep the frame adjustable for squaring.

**Check:** four accessible tool holes in each B, flush outer joints, base exterior 370 × 440 mm in the reference geometry.

![F07 refitting both B crossmembers](assembly-guide/f07.png)

### F08. Fit the remaining two top D rails

**Parts:** D 330 ×2; four M5×16 screws.

Preload front D for the front plate and under-rail brackets. Fit screw heads to both ends and lower the front crossmember simultaneously into both F slots. Fit the rear D between the C pair in the same way. Use the appropriate outward tool-access hole to tighten the D ends.

**Check:** upper D, upper A and outer upright top edges are flush. The bare cage is nominally 360 mm high in the reference CAD, excluding feet and protruding donor plate. The blind-joint subtotal is 26 M5×16 screws. Do not progress if any joint has insufficient thread engagement or is bottomed out.

![F08 upper front and rear D crossmembers](assembly-guide/f08.png)

### F09. Reinforce both front-bottom corners

**Parts:** four compatible 2020 brackets; eight M5×10 fasteners, compatible washers and eight corresponding M5 slot nuts.

Fit two brackets at each front corner in perpendicular planes: one joining F to front B and one joining F to side A. Seat the bracket flats on the extrusion, engage both nuts and snug the screws only; final tightening follows squaring in F11. Inspect access around the front plate mounting slots.

**Check:** four bracket bodies, no proud screw head or interference with neighboring hardware.

![F09 front bottom bracket planes](assembly-guide/f09.png)

### F10. Reinforce the rear-bottom region

**Parts:** four 2020 brackets; eight compatible M5×10 sets.

Place the rear flat brackets between the base A and rear B as CAD depicts; the two remaining upright brackets support the inner G rails against base A. Do not blindly mirror the front bracket arrangement to the rear. Engage both nuts and snug the screws only; final tightening follows squaring in F11.

**Check:** eight total bottom brackets, the rear G locations have not changed, and the frame rests flat.

![F10 rear bottom bracket positions](assembly-guide/f10.png)

### F11. Fit the six remaining upper brackets and square the cage

**Parts:** six 2020 brackets; twelve compatible M5×10 sets.

Install one bracket beneath E on each side, one at each inner G-to-D joint, and one below front upper D at each end. Loosely fit all brackets before squaring. Use a straightedge and square; compare both diagonals of base/top rectangles and front/side planes, not just one face. Bring each joint fully seated while alternating between opposite sides. Torque to the actual fastener/extrusion specification where available, not an assumed universal value.

**Check:** 14 brackets overall; four front-bottom, four rear-bottom, two under E, two under inner D, two under front upper D. Rails are not twisted. Re-measure after final tightening and after adding the front plate.

![F11 upper bracket positions](assembly-guide/f11.png)

### F12. Mount the prepared original front plate

**Parts:** the drilled metal plate; ten front mounting bolt positions in reference CAD, M5×12 in the inspected CAD and frame BOM with appropriate washers and matching independent slot nuts.

Finish squaring the frame first because the plate may obstruct some access holes. Attach the plate with its original front orientation. Locate all ten mounting points; install their screws finger-tight before gradually tightening in diagonal passes. Verify the selected screw heads clear nearby parts and the bolt is not bottomed in its slot nut.

**Check:** plate lies flat against the intended faces and does not pull the frame out of square. The ten positions are approximately four upper, one per side and four lower. Verify that later display mount access remains clear.

![F12 front plate alignment](assembly-guide/f12.png)

### F13. Install four compatible foot assemblies

**Parts:** four matched printed foot mounts, fasteners and feet/pads. For the M6 version represented by CAD, each mount is attached across the A/B corner with two M5×20 screws and slot nuts, and the foot uses its corresponding M6×30 screw/nut. The M5 version is different.

Support the assembled frame safely while turning it over; do not rest it on vulnerable parts. Fasten each mount across the respective joint, fit the appropriate pads and return the cage upright. Confirm the DIN and Z mounting nuts remain accessible.

**Check:** all feet contact the reference surface without rocking; diagonals and crossmember heights remain equal.

![F13 foot mounting access](assembly-guide/f13.png)

<a id="z-system-and-moving-bed"></a>
## 5. Z system and moving bed

The standard design alternates lead screws and guide rods around the bed. The front is the display side. Right rear and right front are the original-style Z motor positions; the third motor sits at left middle. The left front and rear rods use the loose-side mounts, and the right-middle rod uses the preferred-side mount. The upstream filename suffixes pref and loose identify distinct mount types; preserve the intended location and fit.

![Triple-Z arrangement](assembly-guide/z1.png)

*Figure Z1. RF, RR and LM identify right-front, right-rear and left-middle physical supports, not firmware motor names. Match the actual controller/firmware mapping to measured positions.*

### Z01. Assemble the four-member bed rectangle

This step follows the inspected CAD. If your drawing, BOM or kit includes a third H or 1515 brackets, stop and resolve the discrepancy; this step does not establish their positions. In the inspected main CAD use two H rails (240 mm) and two I rails (225 mm). Trial-fit the four corners on a flat surface. The reference CAD shows four M3×10 screws captured through the I access holes into the end faces of H. Insert the bed-attachment fastener nuts and support-block mounting nuts in the required slots before closing the rectangle. If a variant specifies extra corner brackets, resolve their positions with its drawing or maintainer; recheck all moving clearances. Do not treat the historical quantity as revision-independent.

![Bed rectangle and corner fasteners](assembly-guide/bed1.png)

**Check:** profile, width, length, squareness, and clearance from Z supports; no twist on the flat surface.

### Z02. Prepare six bed support pieces

Install the heat-set inserts at the depths modeled for the selected printed parts. Use the POM-nut installation tool to seat matching lead nuts in their three mounts without distortion. Test actual nut lead against the screw; the historical BOM specifies lead 8 mm and a 22 mm standard flange diameter, but do not assume all purchased or reused screws match. Fit each LM8UU freely and support evenly; do not deform bearing sleeves with excessive set-screw pressure.

![Bearing and POM-nut mount details](assembly-guide/bed2.png)

Fit all six printed blocks loosely on the bed rectangle.

| Viewed from front | Lead-nut mount | Guide-bearing mount |
|---|---|---|
| Left | Middle | Front and rear |
| Right | Front and rear | Middle |

![Alternating bed supports](assembly-guide/bed3.png)

Do not fully lock their positions before guide-rod and screw axes have been aligned.

### Z03. Mechanically mount the donor bed carrier and heater

Follow the [bed modification drawing](frame/mk3-bed-frame-drilling.pdf) and verified hardware arrangement. The reference CAD has nine bed spacers, five central clamp positions and four outer positions, with different screw lengths where corner screws reach the 1515-slot fasteners. Assemble all spacers at equal height and ensure screw tips cannot contact heater traces, wires or frame components. Install the cable support and end covers. Keep the heater electrically disconnected.

![Original heated bed, spacers and new support frame](assembly-guide/bed4.png)

**Check:** bed lies on all nine spacers without forced bending; cable exits rear-left in reference geometry and does not cross the rod/screw paths. Measure the actual stack before choosing a screw length.

![Bed mounting and cable exit](assembly-guide/bed5.png)

### Z04. Align vertical guides

The [Mini Z-axis assembly notes](../Mods/ProosaXY%20Mini/doc/z-axis-asembly.md) describe an analogous technique; full-size dimensions and hardware remain those of the full-size CAD. Support the bed so it cannot drop.

1. Place the three verified-length rods through their bearings, then fit upper/lower mounts. Identify the two loose-side left pairs and the right-middle preferred pair.
2. Fit the mounts to the lower/upper structural rails with matching hardware; retain adjustment for alignment.
3. Use the alignment jig and a reference rod/mount to establish alignment. The preferred side establishes the reference; allow the loose side to align without forcing.
4. With bed supported, check alignment through intended vertical travel and finalize mounts. If a bearing drags, investigate mechanical alignment first. Do not increase motor current to overcome binding.

![Guide shaft and bed alignment](assembly-guide/z2.png)

![Upper and lower mount access](assembly-guide/z3.png)

**Check:** parallel secured rods, freely moving bearings, no sharp rod end damages seals, and the bed cannot fall onto the toolhead. Verify both extreme positions against actual physical limits.

### Z05. Install three Z motor assemblies

Confirm motor and screw length, lead, mounting geometry and ratings. Secure each motor to its matched bracket and thread its POM nut onto the correct screw by hand with the assembly supported. Attach brackets loosely until lead screws align naturally with the nuts; correct visible inclination or eccentricity mechanically before tightening.

![Motor and mount arrangement](assembly-guide/z4.png)

**Check:** all screws align without perceptible forcing or scraping during guide motion. Motor screws do not bottom in the housing. All guide and lead-nut blocks are finally secure. Record each physically labeled motor and its assigned driver if using independent triple Z. Synchronized and dual-Z variants need their own arrangement.

![Assembled Z system](assembly-guide/z5.png)

<a id="xy-gantry"></a>
## 6. XY gantry

The two Y rods are on either side of the frame; the two vertically separated X rods span the moving Y carriers. Reference Y rods are 330 mm, X rods 370 mm. Verify donor shaft dimensions and matched mounts. Two rear motor pulleys occupy different belt planes.

![XY guide shaft arrangement](assembly-guide/xy1.png)

### XY01. Assemble bearing stacks

Use the author's bearing-stack jig and the exact CAD for the selected idler/carrier. In the F623RS double-stack configuration the bearing flanges guide the belt and the specified inter-bearing spacer sets track width; verify the belt face is supported without rub. Long/short spacers establish the independent belt levels. Match axle diameter, washers/spacers and fastener length; both bearings must turn freely after tightening. Avoid clamping outer races.

If a toothed-idler configuration is selected, use the matching carrier pockets, axle and spacer geometry. Do not install a bearing stack in a toothed-idler pocket solely because diameter appears similar. Do not mix rear live idlers or front tensioners with default fastener sequences without their corresponding parts.

### XY02. Prepare rear drive mounts

Fit inserts in left/right bases and caps. Check actual motor shaft dimensions and pulley bore; the shaft must engage the upper support-bearing location without forcing against the housing. Fit each 20-tooth drive pulley provisionally; assemble support bearing, spacers, cap and motor to the matching base. Main CAD depicts M3×40 motor mounting bolts, but usable engagement length depends on actual motor and printed stack.

![Rear drive motor assembly](assembly-guide/xy2.png)

Reference drive pulley orientations place one tooth plane lower and the other higher. Compare actual geometry rather than arbitrarily lining up the pulley flanges.

![Drive pulley orientation](assembly-guide/xy3.png)

Fit both assemblies at intended rear positions along inner D without obstructing guide rods or belt lanes. Alternate motors may have shorter shafts; verify fit before purchase. Parts marked TESTING are not mandatory and must not force a motor out of alignment.

![Rear A and B motor mount positioning](assembly-guide/xy4.png)

### XY03. Prepare four Y guide-end mounts

Fit inserts and matching caps. For the default configuration, fit idler stacks and spacers at the specified upper/lower planes of each front/rear mount. The rear CAD depicts two stacked levels sharing an axle; verify actual diameter and shaft length. A front-tensioner variant replaces some front mount/cap parts; do not mix assemblies.

![Two-level rear idler mount](assembly-guide/xy5.png)

Attach the mounts to the frame outer faces loosely enough for alignment. Insert Y rods after corresponding Y carriers are on them. Use normal/mirrored caps according to mount geometry.

### XY04. Assemble both Y carriers

Fit inserts, two LM8UU bearings in each carrier and its two matching idlers at the designed levels. Remove support fragments from belt passages. Check axle shoulder, screw length, flanges and cap orientation before fastening. Tighten bearing caps uniformly; belt tension cannot compensate for a distorted or loose bearing.

![Y carrier exploded view](assembly-guide/xy6.png)

Slide each completed carrier onto its Y shaft, X rod holes toward the opposite carrier. Attach shaft/cap assemblies to frame loosely. Check translation throughout intended travel for variation in drag.

### XY05. Connect X shafts and carrier

Prepare the X carrier's three bearings and caps per section 7. Before closing the X shafts between Y carriers, slide the carrier over shafts in correct upper/lower relationship. The standard CAD shows two bearings on one shaft, one on the other; verify their pockets.

![X/Y shaft and carrier relationship](assembly-guide/xy7.png)

With shafts seated, move both Y carriers through intended travel. Compare parallelism and clearance. Correct sticking mechanically before final tightening. Ensure the X carrier does not twist or bind; do not compress bearing shells.

**Mechanical gate:** neither motor is powered; no belt loaded. Both X and Y move freely. If drag occurs, loosen and realign the corresponding guide mounts, then retighten and check squareness.

<a id="toolhead-and-filament-path"></a>
## 7. Default V6-compatible toolhead and filament path

This section uses the standard single V6-style geometry. Use matching parts from the [toolhead STL tree](../STLs/toolhead/). Alternate hotend and rail carriers have different mounts and tensioning. Assemble the carrier before closing inaccessible X-shaft connections.

### TH01. Carrier, bearings and belt holders

Fit inserts in common carrier, caps and mounting pieces. Locate the two upper bearings and single lower bearing as modeled. Install caps with bolts suitable for the actual parts; lubricate and test rods according to bearing manufacturer's instructions. Fit both default belt-holder/tensioner caps in matching pockets. Check adjustment access and keep both belts in their separate planes.

![Default carrier, bearing caps and belt holders](assembly-guide/head-carrier.png)

**Check:** bearings seat without distortion; carrier slides freely. Holder teeth and fasteners engage and nothing projects into rod or belt paths.

### TH02. Mount V6-style hotend and probe

Select the default V6 front/back mount and common bottom mount. Mechanically assemble the heatsink and hotend to manufacturer instructions with an appropriate rated heater, thermistor, insulation and fan. Do not select a heater by its advertised power alone. The printed assembly and wiring must match actual components.

Fit the cold-end cooling fan and probe mount. Provisionally install the nozzle and probe to check relative position against a flat reference; the probe must trigger before the nozzle strikes the bed, according to the probe manufacturer's mechanical installation guidance. Trigger height, X/Y offset and Z offset need measurement on the assembled machine.

![V6 mounting, cooling fan and probe](assembly-guide/head-v6.png)

**Check:** hotend supported at its designated cold mounting region, wires not pinched, probe/duct/bed clearances appropriate. Do not heat an unverified hotend to check fit.

### TH03. Sherpa Mini extruder

Follow the original [Sherpa Mini project](https://github.com/Annex-Engineering/Sherpa_Mini-Extruder) for gears, bearings, tension arm and motor. Use the ProosaXY C_ body parts where required. Select collet-specific body and fittings for actual hardware. Mount the extruder and mechanically check filament path alignment with the V6 inlet.

![Extruder motor, body and mount](assembly-guide/head-extruder.png)

Choose mounting screws and gear combination carefully; do not assume all NEMA14 motors/gear ratios have the same rating or rotation distance. Verify gears and tension mechanism move freely. Cold-check filament path only where unobstructed; never force material through a cold nozzle.

### TH04. Cooling fan and duct

Use the common back fan mount, spacers, duct spacer and matching EVA 2.3 duct. The standard CAD depicts the Straight variant. Select a different height or angle only after checking nozzle-to-duct spacing, fan output direction, probe clearance and full bed travel. Part cooling and heatsink cooling serve different functions; verify both actual voltage labels rather than assuming a single voltage. A low-voltage donor fan must not be connected to a higher-voltage output; verify the port voltage and fan control method using the actual controller and fan documentation.

![Part cooling fan, duct and cable mount](assembly-guide/head-cooling.png)

Secure wiring to the toolhead cable mount. Anchor the moving bundle at the rear frame strain relief, leaving sufficient bend radius and length for the actual XY range. Belt ends must not capture or stretch heater/sensor wires.

### TH05. Filament path and accessories

Use the matching Bear-derived filament sensor housing/cover, lever and compatible original sensing components. Fit at the intended frame position, then route the PTFE tube to the extruder with smooth bends. Select the corresponding collet style and spool holder. Check the sensor mechanically; do not assume the electrical pinout.

<a id="belts-and-mechanical-alignment"></a>
## 8. Belts and mechanical alignment

In this design, two independent CoreXY belt loops run in separate stacked planes. Drive pulleys and passive idlers must align within their respective planes. The inspected main CAD models pulleys and idlers but no complete, independently validated belt path. Figure below is an **idler-location/plane reference, not a belt routing diagram**.

![Lower and upper belt pulley locations, top view](assembly-guide/belt-levels.png)

Before cutting a belt, compare the selected configuration with same-revision [upstream photographs](img/) and the [main CAD](../src/MAIN-ASSEMBLY.step.zip). If complete loop routing, tooth engagement or holder attachment remains unclear, ask the project community and wait for a verified route. Do not run an invented crossing pattern.

1. Set the toolhead and both Y carriers to a supported neutral position. Check both belt planes using the belt-position jig.
2. Inspect idlers for free rotation and pulley alignment. Adjust axial pulley position only unpowered, preserving shaft support.
3. With a verified route, dry-route each belt without twisting, matching belt face to pulley/idler and keeping generous spare length until both holders engage. Use the holder's retention method.
4. Gently take up slack evenly using default or matching mod tensioners. Compare the loops over equal span lengths (for example, comparable vibration frequency); do not copy another printer’s target value or use excessive force. Secure the drive pulley screws to appropriate shaft flats.
5. With motors unpowered, move the toolhead and gantry across intended travel. Both loops must remain on their planes without climbing flanges, catching screws/walls, crossing the other plane or rubbing wires. Recheck holders and frame squareness.
6. Only after hardware commissioning, verify motion and use the chosen firmware's tuning tools. Another machine's resonance/speed figures do not establish safe limits for this one.

**Gate:** document route source, variant and final plane checks. No homing with an unverified route, motor direction, axis clearance, probe or endstop.

<a id="electronics-and-cable-management"></a>
## 9. Electronics and cable management

The standard reference provides DIN/display mounting pieces. No universal wiring diagram is supplied here: boards, drivers, thermistor circuits, fan rail and PSU revisions differ. Select a compliant enclosure and mounting method using actual component documentation and applicable electrical codes. Have a qualified person handle mains circuitry.

### E01. DIN rails and electronics mounting

The [historical BOM](BOM/readme-backup.md) lists two 329 mm DIN rails and one 430 mm DIN rail; the inspected CAD places these at the rear and bottom, with matching printed mounts. Plan electronics, connector locations, fuses, airflow, wire routes, electrical clearances, protective covers and service access before fitting. Use rated standoffs, strain relief and verified compatible adapters. Never assume the sample PCB mount fits another board.

![DIN rail mounting locations](assembly-guide/din.png)

Do not block moving bed or belt lanes with PSU, wiring or controller. Do not power a heater or fan until its output rating and load are matched. Board wiring and electrical values remain hardware-dependent.

### E02. Display and panels

Mount the original display with the two adapter arms and spacers if retained. Use actual pinout documentation and cable mapping; never energize an uncertain ribbon cable. Alternate mini12864 display has its own housing, connection and firmware requirements.

![Donor display and adapter geometry](assembly-guide/lcd.png)

Back, bottom and axis-cover panels offer a cleaner build. Leave access open until wiring and movement checked. No panel may obstruct cooling or emergency access. See [panel STLs](../STLs/panels/).

### E03. Board-independent wiring worksheet

Before powering, record exact board revision and manufacturer's connector identification, actual wiring diagram, rating and sensor family per endpoint. Do not infer wire order by color alone. Check continuity and polarity unpowered.

| Circuit | Record and verify |
|---|---|
| Main supply | Model; AC/DC rating; fuse, earth, enclosure; actual wiring diagram |
| Controller | Model/revision, supply rating, pinout, firmware target |
| Drivers/motors | Coil pairing, physical motor position, rating, driver compatibility, measured motion parameters |
| Heated bed | Heater voltage/load, switching/terminal/wire ratings, thermal sensor identity, strain relief |
| Hotend | Heater voltage/load, hot/cold region, verified sensor curve, insulation, rated cold-end fan |
| Part/aux fan | Voltage/current label, port voltage/polarity, control mode |
| Probe/endstops | Signal/supply levels, pinout, trigger state, target and clearance |
| Display/sensor | Voltage/connector orientation and cable movement |
| Moving wiring | Full Z and XY travel, bend radius, abrasion protection and strain relief |

A reused heater, thermistor or fan must be verified by actual part number. The correct sensor model must be known **before energizing a heater**; similar room-temperature resistance does not identify the full resistance curve. Never bypass thermal protection, cold-extrusion safeguards, current limits or other protective features.

### E04. Cable routes

Secure bed cable at moving plate mount and stationary end without flex concentration at terminals. Check entire intended Z travel. Attach toolhead strain relief only after checking all four XY corners. Keep wires clear of belt faces, flanges, lead screws and rods. Use rated insulated terminals, protected power connections, appropriate fuse protection and covers.

**Electrical gate:** unresolved circuits remain disconnected. Verify accessible emergency disconnect before energization. Do not leave the machine unattended during initial checks.

<a id="commissioning-gates"></a>
## 10. Commissioning gates

These are **prerequisites and pass criteria**, not a universal set of commands, pins, currents or temperatures. Supervise each check and stop if uncertain. The [upstream Klipper examples](../fw/klipper/sample_skr_pro/) are board-specific sample files, not verified settings for other hardware. Follow the actual firmware and manufacturer documentation.

### Gate A: mechanical complete, unpowered

- [ ] Frame square in all planes; feet stable; fasteners have appropriate engagement.
- [ ] X/Y move freely without interference; belt route verified for this revision.
- [ ] Z supports aligned, bed secure and unable to drop; intended travel clear.
- [ ] Nozzle, probe, duct and bed clearances verified.
- [ ] Pulley planes aligned, shaft supports and belt holders secure.
- [ ] Metal debris removed; cables and connectors clear throughout travel; emergency disconnect accessible.

### Gate B: electrical and sensor prerequisites

- [ ] Exact PSU, board revision, driver and motor ratings known.
- [ ] Heater loads, output ratings, wire/connectors, insulation, earthing, fuses and enclosure inspected.
- [ ] Both heater sensor types and resistance/temperature curves matched to firmware/manufacturer specifications; sensors correctly installed.
- [ ] Fans, probe, endstops and filament sensor ratings/polarity known.
- [ ] Board-specific firmware configuration reviewed; pin/resource conflicts resolved.
- [ ] Heaters remain disconnected until electrical/sensor review and cold commissioning pass. Do not use a heater to identify an unknown sensor.

Never connect or disconnect motor, heater, fan, probe or display cables with the controller powered.

### Gate C: controller and cold checks

With heaters disconnected and hardware inspected, a competent builder follows the controller's documented cold commissioning procedure. Check communication, realistic sensor readings, state transitions and driver availability. Stop on unexpected activity, resets or errors.

Defer all heater checks in Klipper’s configuration checks to Gate E.

Klipper references: [Configuration checks](https://www.klipper3d.org/Config_checks.html), [Configuration Reference](https://www.klipper3d.org/Config_Reference.html), [TMC drivers](https://www.klipper3d.org/TMC_Drivers.html) and [G-code commands](https://www.klipper3d.org/G-Codes.html). In particular, homing overrides may turn an apparently single-axis request into multi-axis movement. Review the entire macro and actual travel, never casually execute another builder's G-code.

- [ ] Controller communicates and temperature feedback credible/stable.
- [ ] Every motor/driver mapping and rotation/lead matches mechanism; endstop/probe reports expected states.
- [ ] All macros that cause motion/heating/extrusion reviewed; no unverified heater energized by startup/idle macro.
- [ ] Native stop/cancel, firmware errors and physical emergency disconnect understood and available.

### Gate D: supervised movement and homing

Only after Gate C inspect movement configuration for actual controller/mechanism. Use a conservative monitored commissioning method from chosen firmware docs, with physical limits and clearance understood. A CoreXY motor's motion alone is not a pure X or Y translation. Verify physical directions and stopping conditions, not motor names.

- [ ] Motor direction and motion units verified at conservative settings with clearance.
- [ ] Probe trigger and endstop behavior independently verified before homing.
- [ ] Homing order and safe probe location checked; untested overrides not used.
- [ ] Each axis range/margin physically measured; Z motor order/support coordinates verified. Before powered Z movement, level the supported bed approximately with power removed according to the chosen mechanism’s documentation.
- [ ] No collision, belt rub, cable snag, slip or unexpected stall. No high-speed motion/acceleration until validated.

Sensorless homing requires the selected driver/firmware documentation and mechanically verified endpoints. It is not universal across drivers, currents, or belt arrangements.

### Gate E: supervised thermal verification and calibration

Do not proceed until Gates A–D pass, installed sensor identity, heating system, switching output, cold-end cooling and ratings are independently confirmed, and the manufacturer’s thermal safety and heater-verification safeguards are enabled and verified. Any heater reconnection is performed with power disconnected by a qualified person. Any initial heating verification must follow manufacturer/firmware instructions under supervision. Keep emergency disconnect accessible; stop on unintended output, implausible readings, lost feedback or excessive heat. Do not heat further to diagnose an unknown sensor; seek qualified assistance.

After independent heater verification and all applicable physical checks have passed, follow the selected manufacturer/firmware procedures for PID, probe Z offset, tram/mesh, extrusion calibration and tuning. If a V6 was disassembled, follow the hotend manufacturer’s assembly and nozzle-tightening procedure before extrusion. Values are not portable across builds. The original MK52-style bed has magnets that can influence probe readings. If the upstream sample configuration fixes probe points for the same bed/probe geometry, retain them only after confirming their suitability; reassess safe positions if the probe or its offset changes; do not substitute an unverified adaptive region. Independent three-Z adjustment requires actual motor positions and measured probe offset. Keep safeguards enabled.

### Gate F: first supervised print

Select a small single-layer patch, then low-speed dimensional test, using measured configured machine. Review generated start/end macros, bounds, filament and actual heater setup. Use measured process limits rather than another machine's benchmark. CAD inspection, offline template checks and successful slicing do **not** establish safe physical behavior.

- [ ] First layer examined without nozzle collision.
- [ ] Small dimensional sample inspected; motion, extrusion and thermal feedback stable.
- [ ] Belt/cables observed during representative travel; no abnormal heat, smell or sound.
- [ ] Stop/cancel prevents continued heating; no unintended movement or unexpected restart.
- [ ] Document actual measured settings, tested limits and issues before routine operation.

<a id="optional-modifications"></a>
## 11. Optional modifications (not required for the default build)

Choose a complete documented variant before ordering its parts. Optional mods may change mounts, belt geometry, travel limits, insulation or electronics. These summaries are not substitute instructions.

| Modification | What changes | Required verification |
|---|---|---|
| [Dragon face](../STLs/toolhead/hotend-mount/dragon/) / [Volcano-style mount](../STLs/toolhead/hotend-mount/voron-style-volcano/) | Alternative hotend mounting parts. | Match heater, sensor, fan, duct, nozzle clearance and mount geometry; these are not drop-in electrical equivalents. |
| [Alternate toothed idlers](../STLs/XY-axis/) | 16- or 20-tooth pockets/variants listed in the STL tree. | Match bearing/axle, tooth engagement, clearance and pulley planes; no universal stack count. |
| [AUX cooling fan](../STLs/Other/aux-fan/) / [mini12864 display](../STLs/Other/retro-mini12864-lcd/) | Optional cooling or display hardware. | Check mounting clearance, board pin mapping, voltage and connector order; no assumed electrical compatibility. |
| Donor controller or alternative controller | Driver count and board setup may change. | Independently driven triple Z requires one driver per Z motor in addition to XY and extruder; a four-driver board without expansion cannot provide independent triple Z. |
| [Front belt tensioners](../Mods/Front%20belt%20tensioners/) | Replaces default front arrangement with guide-pin tensioner; match the 8 mm or 10 mm smooth-guide-rod diameter specified by the selected variant. | Author reports possible 5 mm Y-travel change with default 8 mm rods. Measure actual clearance and safe homing before changing travel. No universal endstop value. |
| [Bambulab hotend support](../Mods/Bambulab%20hotend%20support/) | Alternate carrier, front tensioners, hotend mount/insulation. | Confirm exact supported heater/nozzle, sensor curve, output/load rating, fan voltage and specified insulator; mod states ABS/ASA unsuitable for insulator. No heating before checks. |
| [MGN9H X carrier](../Mods/MGN9H%20X%20carrier/) / [axis upgrade](../Mods/MGN9H%20X-axis%20%28Only%20the%20axis%20upgrade%29/) | Rail and matching carrier. | Match guide dimensions and carrier; verify offset and belt planes, not default shaft lengths blindly. |
| [Rear live idlers](../Mods/Rear%20Live%20idlers/) | Alternate pulley/support geometry. | Verify both tracks, axle support, placement and fasteners against mod CAD. |
| [Tradrack MMU support](../Mods/tradrack_mmu_support/) | Multi-material feed components. | Separate integration: verify path, sensor/control and spool clearance after base machine works. |
| [ProosaXY Mini](../Mods/ProosaXY%20Mini/) | Different frame/dimensions/electronics. | Use Mini assembly docs; never use full-size cut lengths or limits. |

The upstream README identifies triple Z, single V6 and semi-enclosure as the default, with developmental features noted separately. WIP or TESTING features are not assumed fully validated.

<a id="troubleshooting-and-review"></a>
## 12. Troubleshooting, review items and sources

| Symptom | Verification focus |
|---|---|
| Frame diagonals differ | Check joints, upright heights and bracket seating. Remove load from front plate, square cage, then refit. |
| Slot nut inaccessible | Safely reopen correct unpowered joint, preload before closing. Do not improvise insecure connection. |
| Bed binds | Rod/screw alignment, forced nut, bracket, damaged bearing or wrong length. Do not increase current to overcome binding. |
| Gantry binds before belt installation | Y mounts not parallel, pocket debris, X rod alignment or excessive cap pressure. |
| Belt rubs/climbs flange | Inspect verified route, planes, spacers, pulley alignment, free idlers, passages. |
| Toolhead or probe contacts another part | Wrong variant, duct height, nozzle/probe mount, unverified motion range. Stop, remeasure. |
| Abnormal temperature or fan behavior | Disconnect power safely; inspect ratings, wiring and sensor identity. Seek qualified help; never override protection. |
| Controller not detected | Confirm board/firmware target, connection and documented power requirements with heaters disconnected; do not continuously reflash arbitrary images. |

### Items requiring maintainer or builder confirmation

| Evidence / question | Current treatment |
|---|---|
| H 240 mm quantity | Inspected main/bed CAD models two, 2023 drawing and frame BOM explicitly list three. Where was the third H attached? Maintainer confirmation requested; revision-specific. |
| 1515 brackets | The frame BOM lists six; none appear in the inspected modeled four-member rectangle. Confirm actual selected joint design, including whether the third H was attached using these brackets. |
| 2020 brackets | Fourteen modeled in standard CAD; stages F09–F11 show positions. |
| F623RS count | Historical BOM lists 30; do not infer an updated total from partial stack counts. Count each position in the selected CAD. |
| Shortened rod/lead-screw lengths | No universal dimension established in the linked upstream README. Verify actual rod length and leadscrew protrusion separately before irreversible machining. |
| Complete belt path | Idler-level figure is not routing. Require verified variant-specific path/photos. |
| Fasteners | BOM says quantities generated from CAD; some labeled lengths and variants differ. Measure thread engagement and actual stack. |
| Alternate controller mounts/cables | Board-, PSU- and enclosure-dependent; follow actual manufacturer documents. |
| Mod thermal compatibility | Not established by this guide; see mod and component documentation. |

### Build record template

| Checkpoint | Evidence to record | Complete |
|---|---|---|
| Revision | Commit/download date, CAD, BOM, variants | □ |
| Printed parts | Test-tool dimensions, fit, materials | □ |
| Metalwork | Verified drawing, measured hole/shaft dimensions | □ |
| Frame | Base/top diagonals, squareness, final joints | □ |
| Mechanical | Free travel, bed support locations, belt path/alignment | □ |
| Electronics | Actual manufacturer diagrams/ratings, inspection date | □ |
| Controller | Firmware version, board mapping, backup and offline review | □ |
| Thermal | Verified component identity/rating, supervised check records | □ |
| First print | Material/settings, dimensions and observed issues | □ |

Photographs, motor maps, exact component part numbers and measurements make useful bug reports. If reporting a discrepancy, state the source revision, printed part filename, hardware variant and affected step.

### Sources and attribution

Primary sources: [SnakeOilXY/ProosaXY](https://github.com/SnakeOilXY/ProosaXY), [README](../README.md), [BOM entry point](BOM/readme.md), [frame BOM](BOM/bom-frame.md), [historical BOM](BOM/readme-backup.md), [fabrication drawings](frame/), [main CAD STEP archive](../src/MAIN-ASSEMBLY.step.zip), [FreeCAD main assembly](../src/freecad/component-assembly/MAIN.FCStd), [bed assembly](../src/freecad/component-assembly/bed-assembly.FCStd), [STL printing notes](../STLs/readme.md), [calibration tool](snakeoil_test_tool.md), [drill jig](../STLs/tools/drill%20jig/readme.md), [Mini documentation](../Mods/ProosaXY%20Mini/doc/) and [upstream SKR Pro example configuration](../fw/klipper/sample_skr_pro/).

Illustrations are explanatory, color-highlighted CAD renders with English labels and deliberate exploded offsets, drawn from the upstream geometry. They are not fabrication drawings or new hardware designs. The original source geometry remains in the repository. Revision evidence (local inspected archive; exact upstream commit not established): MAIN.FCStd metadata modified 2025-02-01; bed-assembly.FCStd metadata modified 2024-02-08; extrusion PDF title block dated 2023-06-03. These dates identify inspected source material, not a particular release tag. See [asset provenance](assembly-guide/PROVENANCE.md).

ProosaXY design, documentation and software are released under GNU GPL v3 as stated in the upstream [license notice](../README.md#5-copyright-notice) and [LICENSE](../LICENSE). This proposed guide and its explanatory diagram annotations are offered under the same license, with original source references. Respect separate third-party contributions and license statements as attributed by the upstream README: Sherpa Mini by Annex Engineering under its [ANNEX Engineering License](https://github.com/Annex-Engineering/ANNEX-Engineering-License-Agreement/blob/main/LICENSE.md); EVA by EVA-3D under GPL v3; BearExxa by Grégoire Saunier under GPL v3; Voron-derived DIN mounting design under GPL v3; modified Prusa MK3 design/source contributions under GPL v2, as attributed by upstream (not a blanket license claim for donor hardware). Their original licenses, notices and source references continue to apply; this guide does not relicense third-party designs.

**Community review status:** documentation draft, CAD-based observations and explicit open questions. No claim of complete physical assembly, electrical verification, print results or maintainer endorsement. Please review before merging.

