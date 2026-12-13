---
name: pcb-assembly-and-part-selection
description: How to choose components, packages, and footprints for a PCB based on how the board will be assembled, either by hand or by JLCPCB. Use when selecting or substituting any part, assigning footprints, filling a BOM, searching the JLCPCB parts library, or deciding between package sizes such as 0402, 0603, 0805, SOIC, QFN, or BGA.
inclusion: auto
---
# Assembly-Driven Part Selection
Every part is chosen with the assembly method in mind. A part that is perfect on paper is a bad choice if it cannot be built reliably, or if it costs extra to build. Choose the assembly method first, then choose parts.
## Step 1: Establish the Assembly Method
There are two supported methods. Ask the user which one applies before selecting any part. If the user has not said, ask. Do not assume.
1. **Hand assembly.** The user builds the board at a bench.
2. **JLCPCB assembly (PCBA).** JLCPCB places and solders the parts. Parts come from the JLCPCB parts library, which is sourced from LCSC.
Record the answer in the project (for example in the schematic title block comment or a `README.md` in the project folder) so that later sessions do not need to ask again. If a project already records a method, follow it.
A board may also be mixed: JLCPCB assembles most parts and the user hand-solders a few (for example a connector or a module). Treat each part under the rules for the way it will be built, and mark hand-built parts DNP for the JLCPCB BOM.
## Hand Assembly
### Assumed equipment
- Hot plate (for reflowing solder paste on a board)
- Hot air rework station
- A moderately high-end soldering iron with fine tips
- Visual aids: magnifying lamp or headset, and a microscope
- Solder paste, flux, fine tweezers, and optionally a stencil
This equipment handles small surface-mount parts well. It does not handle parts whose joints are hidden or that need controlled reflow profiles at volume.
### Package guidance
| Part type | Preferred | Acceptable | Avoid |
| --- | --- | --- | --- |
| Resistors, capacitors, inductors | 0805, 0603 | 0402 when space forces it | 0201 and smaller |
| Diodes, LEDs | SOD-123, SMA/SMB, 0603 or 0805 LEDs | SOD-323 | SOD-882, 01005 |
| Transistors, regulators | SOT-23, SOT-223, SOT-89, TO-252 (DPAK) | SOT-23-5, SOT-23-6 | Tiny leadless packages (DFN 1x1 mm) |
| ICs with leads | SOIC, SSOP, TSSOP, 0.65 mm pitch or larger | QFP at 0.5 mm pitch | QFP at 0.4 mm pitch or finer |
| Leadless ICs | QFN or DFN at 0.5 mm pitch or larger, with a side-wettable or extended pad | QFN with an exposed pad, reflowed with a hot plate or hot air | QFN at 0.4 mm pitch or finer, LGA |
| Grid-array ICs | None | None | BGA, WLCSP, and any package with joints that cannot be seen |
| Connectors | Through-hole headers, USB-C with through-hole shell tabs | Surface-mount connectors with exposed pins | FFC connectors with 0.3 mm to 0.5 mm pitch, and connectors whose pins are hidden under the body |
| Wireless | Pre-certified modules with castellated or leaded pads | Modules with ground pads underneath | Bare RF chips with a custom antenna |
Rules of thumb:
- **Use the largest passive size the board can afford.** 0603 is the default. 0805 is better where space allows. Drop to 0402 only when needed. Do not use 0201.
- **Prefer a module over a bare chip** for Wi-Fi, Bluetooth, and other RF. Modules give a working antenna, and pre-certified modules avoid redoing radio compliance.
- **Keep every joint inspectable.** If the user cannot see a solder joint under a microscope, or reach it with hot air, the part is a poor choice.
- **Prefer through-hole for parts that take mechanical stress**, such as connectors, switches, and large electrolytic capacitors.
- **Keep one side populated if possible.** Hot plate reflow works best on a single side. On a two-sided board, place the heavier parts on the top.
- **Avoid thermal pads that cannot be reached.** A QFN with an exposed pad needs a via array or a hot-plate reflow. Say so in the design notes when one is used.
- **Choose parts with common, widely stocked footprints** so the user can substitute from a parts drawer.
### Footprint guidance
- Use KiCad's hand-solder footprint variants (names that contain `HandSolder`) when they exist. They extend the pads to give a soldering iron tip room.
- Leave at least 0.5 mm between neighboring component bodies for tweezers, and 1 mm or more around fine-pitch ICs.
- Keep parts at least 3 mm from the board edge where clamps or fixtures sit.
- Make pin 1 obvious on the silkscreen, and keep silkscreen away from pads.
- Label polarity for diodes, LEDs, electrolytic capacitors, and connectors.
- Add test points and a labeled programming header. See `pcb-design-standards`.
- Lay out the reference designators so that the user can read them while soldering.
### Sourcing
Parts for hand assembly can come from any distributor. Prefer parts that are in stock at a mainstream distributor (DigiKey, Mouser, LCSC) in small quantities. Record the manufacturer part number (MPN) and a distributor part number in the schematic fields. If JLCPCB parts are also acceptable, LCSC's catalog is a convenient source, and its Basic parts are inexpensive.
## JLCPCB Assembly
### Library rules
JLCPCB assembles parts from its own library. A part outside the library is not available for assembly. Pick every part from the library.
| Library class | Meaning | Guidance |
| --- | --- | --- |
| **Basic** | Common parts that JLCPCB keeps loaded on its machines. No per-part loading fee. | First choice. Use for resistors, capacitors, common diodes, LEDs, and transistors. |
| **Preferred Extended** | Extended parts that JLCPCB does not charge a loading fee for. | Good second choice. |
| **Extended** | Everything else in the library. Each unique Extended part adds a loading fee. | Use when no Basic or Preferred part meets the need. Minimize the number of unique Extended parts. |
JLCPCB's fees and library classes change. Check them with the MCP tools (below) or on the JLCPCB site instead of relying on remembered numbers. The KiCAD-MCP-Server documents a loading fee of about $3 per unique Extended part, but confirm the current value.
### Selection process
For each part:
1. **Find the part in the JLCPCB library.** Use the MCP tools `search_jlcpcb_parts` and `get_jlcpcb_part`. Run `download_jlcpcb_database` first if the local database is not present. Use `suggest_jlcpcb_alternatives` to find a cheaper or in-stock substitute.
2. **Prefer Basic parts**, then Preferred Extended, then Extended.
3. **Check stock.** Choose a part with enough stock for the planned build quantity, with a safety margin. The local database can lag by days or weeks, so confirm stock of key parts with `get_jlcpcb_part` and live credentials when they are available, or ask the user to confirm on the JLCPCB site.
4. **Reuse values.** Use as few unique part numbers as possible. Use one resistor value family (for example 1 kΩ, 4.7 kΩ, 10 kΩ, 100 kΩ) and a small number of capacitor values (100 nF, 1 µF, 10 µF, 22 pF) so that most of the BOM is Basic parts.
5. **Record the LCSC part number** (for example `C25804`) in an `LCSC` field on every symbol, along with the MPN and manufacturer. Use `set_schematic_component_property` or `edit_schematic_component`. JLCPCB matches the BOM to the library with this field.
6. **Match the footprint to the part.** Take the package from the JLCPCB part data and assign a KiCad footprint that matches the physical package and pad dimensions. Do not guess. If the stock KiCad library has no matching footprint, check the datasheet and create one with the footprint creator tools.
7. **Check electrical suitability.** A Basic part is useless if the voltage rating, tolerance, dielectric, or power rating is wrong. For capacitors, check the voltage rating and the dielectric (use X7R or X5R, not Y5V). For resistors, check the power rating.
### Package guidance
JLCPCB's machines place small parts reliably, so the hand-assembly limits do not apply. Still:
- **Prefer 0603 and 0402 for passives.** Both are plentiful among the Basic parts. 0805 is also common. Use 0201 only when density demands it.
- **Prefer parts with long-term availability.** Avoid parts with very low stock.
- **Avoid BGA unless needed.** JLCPCB can place BGA parts, but the board needs tighter design rules and the joints cannot be inspected at the bench. Use a BGA only when no other package exists.
- **Choose standard packages** (SOT-23, SOIC, QFN, TSSOP) so that footprints are correct and verified.
- **Prefer surface-mount over through-hole.** Through-hole parts add manual steps. JLCPCB can solder some through-hole parts, but a few connectors and headers are better left for the user to solder by hand. Mark these DNP in the JLCPCB BOM.
### Board design for JLCPCB
- **Assemble on one side if possible.** Single-sided assembly is cheaper and simpler. Use the second side only when needed.
- **Add fiducials.** Place at least three global fiducials on any side with parts, and local fiducials near fine-pitch parts.
- **Leave edge clearance.** Keep parts at least 3 mm from the board edges, or add a rail or tab if parts must be closer.
- **Check minimum spacing** between parts against JLCPCB's current assembly capabilities page.
- **Use the right rotation and origin.** JLCPCB reads the placement file (centroid, also called CPL). The footprint origin and rotation in KiCad often differ from JLCPCB's expectation for some parts, notably ICs and polarized parts. Check every polarized or directional part against JLCPCB's preview, and apply a rotation correction in the CPL when it is off.
- **Export the files JLCPCB needs:** Gerber and drill files, a BOM (with `Designator`, `Comment`, `Footprint`, and `LCSC Part #` columns), and a CPL (`Designator`, `Mid X`, `Mid Y`, `Layer`, `Rotation`). Use `export_gerbers`, `export_drill`, `export_bom`, and `export_pos`. Check column names against JLCPCB's current templates before uploading.
- **Mark parts that JLCPCB should not place** with DNP, or use KiCad 10 assembly variants (`create_variant`, `set_component_variant`, `export_variant_bom`).
### Design rules for JLCPCB
Start from conservative values and confirm them against JLCPCB's capabilities page for the layer count and copper weight chosen. See `pcb-design-standards` for the baseline values.
## When the Method Is Unclear or Changes
- If the user later changes from hand assembly to JLCPCB (or the reverse), review every part against the new rules and report which parts need to change.
- If a constraint pushes against these rules (for example a required BGA on a hand-assembled board), say so and offer alternatives before proceeding.
## Checklist Before Finishing a Schematic
- [ ] The assembly method is recorded.
- [ ] Every symbol has a footprint, and the footprint matches the physical part.
- [ ] Every symbol has an MPN and at least one distributor part number. For JLCPCB, every part has an `LCSC` field.
- [ ] For hand assembly, no part is smaller than the package limits above, and no part has hidden joints.
- [ ] For JLCPCB, every part is in the library and in stock, and the count of unique Extended parts is as low as possible.
- [ ] Values are reused wherever possible.
- [ ] Polarized and directional parts are checked for orientation.
