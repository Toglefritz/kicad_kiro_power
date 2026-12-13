---
name: pcb-design-standards
description: Overall design standards for custom PCBs in KiCad 10. Use when starting a PCB project, drawing a schematic, placing parts, routing, setting design rules, choosing a layer count, adding connectors, power, protection, test points, or silkscreen, or preparing a board for review and manufacturing.
inclusion: auto
---
# PCB Design Standards
These standards apply to every board. Where a rule depends on the assembly method (hand or JLCPCB), see `pcb-assembly-and-part-selection`. For MCU boards, see `pcb-mcu-selection`. For the MCP tools, see `kicad-mcp-workflow`.
## Start With Requirements
Before creating a project, establish and record:
- What the board does, and its inputs, outputs, and power source.
- The assembly method (hand or JLCPCB).
- Board size limits, mounting, and enclosure constraints.
- Voltage and current for each rail.
- The environment: indoor, outdoor, battery, mains-connected.
- The quantity and the cost target.
If the user did not say, ask. Summarize the answers in a short requirements note in the project folder, and keep it up to date.
## Project Conventions
- **Units:** millimeters.
- **Names:** lowercase with underscores for project and file names (for example `led_driver`).
- **One project per board.** Keep project files, libraries, outputs, and notes in one folder. Put generated manufacturing files in an `output/` folder, separate from the sources.
- **Version control:** keep the project in git. Commit KiCad source files (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`, `.kicad_dru`, and project library files). Do not commit backup folders, `fp-info-cache`, or generated fabrication outputs unless the user wants them as release artifacts.
- **Revisions:** put the revision and date in the schematic title block and on the board silkscreen. Increment the revision whenever a board is ordered.
- **Libraries:** use the KiCad standard libraries first. Create project libraries only for parts that are not in them. Verify each custom footprint against the datasheet's land pattern.
## Schematic Standards
- Draw the schematic for a reader, in functional blocks: power, MCU, interfaces, and so on. Use hierarchical sheets for larger designs.
- Place power inputs at the top and grounds at the bottom, and signal flow from left to right.
- Use net labels and power symbols. Name nets for their function (`USB_DP`, `I2C_SDA`, `+3V3`). Avoid default names like `Net-(R1-Pad1)` on important nets.
- Give every symbol a value, a footprint, an MPN, and a manufacturer. Add an `LCSC` field for JLCPCB builds.
- Annotate all reference designators with the standard prefixes: `R`, `C`, `L`, `D`, `LED`, `Q`, `U`, `J`, `SW`, `TP`, `F`, `Y`.
- Add notes for anything that the layout must respect (for example "keep this loop short").
- Mark intentionally unconnected pins with no-connect flags, and tie unused inputs to a defined level.
- Add `PWR_FLAG` only where ERC requires it, because a supply comes from a connector.
- The schematic must pass ERC with no errors. Warnings are either fixed or explained.
## Power
- Draw the power tree first: source, protection, conversion, rails, and loads. Check each regulator's current, dropout, and thermal limits against the load.
- Add **reverse polarity protection** and a **fuse or resettable fuse** on external power inputs.
- Add **bulk and bypass capacitors**: a 100 nF capacitor on each supply pin of every IC, placed as close to the pin as possible, and bulk capacitance at each regulator output and at the board's power entry. Follow each datasheet's recommendations, including capacitor type and ESR for regulators.
- Use **LDOs for low noise and small drops**, and **switching regulators for efficiency** when the drop or the current is large. Mention the trade-off.
- Provide **test points** on each power rail and on ground.
- Add a **power LED** when the board has no other power indication.
## Interfaces and Protection
- **USB:** add ESD protection on the data lines, `5.1 kΩ` resistors on the `CC1` and `CC2` pins of a USB-C receptacle for a device, 90 Ω differential routing, and a `VBUS` fuse or protection as needed.
- **External connectors:** add ESD and overvoltage protection on lines that leave the board.
- **I2C:** add pull-up resistors once per bus, sized for the bus speed and capacitance.
- **Buttons and switches:** add debounce in hardware or firmware, and a pull-up or pull-down on each input.
- **Analog inputs:** add an RC filter and a divider where the signal range exceeds the ADC range.
- **Inductive loads** (relays, motors): add flyback diodes and a driver sized for the current.
- **High current paths:** size the traces and connectors for the current and the temperature rise.
## Layout Standards
- **Start with the outline, mounting holes, and connectors.** Place parts that have fixed positions first (connectors, switches, LEDs, mounting holes), then the parts that must be near them.
- **Group by function** and follow the schematic's blocks.
- **Place decoupling capacitors first** next to their IC pins, with the shortest path to the pin and to ground.
- **Keep high-current loops, switching nodes, and noisy parts away from analog and sensitive signals.**
- **Keep the crystal** close to the MCU, with short traces and a solid ground beneath it, and no other signals routed through the crystal area.
- **Keep antenna areas clear.** For a module with a PCB antenna, leave the manufacturer's keep-out area free of copper and traces on all layers, and put the antenna at a board edge.
- **Keep mounting holes** away from traces and parts, with copper keepouts around them.
- **Rounded board corners** (for example a 1 mm radius) reduce damage.
- **Courtyards must not overlap**, and parts must stay inside the board outline.
### Layers and Stackup
- **Two layers** are the default for simple boards with a continuous ground pour on the bottom.
- **Four layers** (signal, ground, power, signal) are justified by USB high-speed or fast interfaces, dense MCUs, RF, or when two layers cannot be routed cleanly. A four-layer board costs more.
- Use a **solid, unbroken ground plane** under signals. Avoid splitting ground planes. Do not route signals across plane gaps.
- Stitch ground planes with vias, especially near board edges, under thermal pads, and where signals change layers.
### Tracks, Vias, and Clearance
The baseline values below are conservative and work for most low-cost manufacturers. Confirm them against the chosen manufacturer's capabilities (see JLCPCB notes in `pcb-assembly-and-part-selection`) before setting design rules, and loosen them for hand-built boards.
| Item | Baseline |
| --- | --- |
| Signal track width | 0.25 mm (10 mil) or wider. Narrower only when needed. |
| Minimum track width | 0.2 mm (8 mil) |
| Minimum clearance | 0.2 mm (8 mil), 0.3 mm or more where space allows |
| Power track width | Sized for the current. Start with 0.5 mm for 1 A on 1 oz outer copper, and verify with a trace-width calculator. |
| Via | 0.6 mm pad and 0.3 mm drill at minimum. Larger when space allows. |
| Pad-to-edge and track-to-edge | 0.3 mm or more |
| Annular ring | 0.13 mm or more |
- Prefer 45° corners or arcs. Avoid 90° corners and acute angles.
- Use **net classes** for power and signal nets (`create_netclass`, `assign_net_to_class`) so rules apply consistently.
- Do not place vias in pads unless the manufacturer supports it and the pad is designed for it.
- Use **thermal relief** on pads connected to large copper areas, so that hand soldering and reflow work.
- For differential pairs (USB), route the pair together, matched in length, with consistent spacing.
## Silkscreen and Documentation
- Label connectors, jumpers, switches, LEDs, and test points with their function.
- Show pin 1 and polarity on every polarized part.
- Print the board name, revision, and date.
- Keep silkscreen off pads, and use a legible size (about 1 mm text height or larger, 0.15 mm line width).
- Add a short note in the project folder with the pinout of any connector and the intended use.
## Verification Before Manufacturing
All of these must pass before any output is made. Do not skip checks, and do not call a board done if a check was not run.
1. **ERC** passes on the schematic (`run_erc`).
2. **Schematic and board are in sync.** Every symbol is on the board, every net is correct, and no footprints are stale (`sync_schematic_to_board` with `dryRun` first).
3. **DRC** passes with no errors, and with no unconnected items or schematic parity problems (`run_drc`). Unresolved warnings are explained.
4. **Courtyard check** has no overlaps (`check_courtyard_overlaps`).
5. **Copper zones are refilled** and the result is rechecked (`refill_zones`, then `run_drc`).
6. **Visual review.** Export a board image or PDF and review it. Check polarity, pin 1, connectors' orientation, and the silkscreen.
7. **Part review.** Re-check every part against `pcb-assembly-and-part-selection`.
8. **Datasheet review.** For every IC, confirm the pinout, supply, and recommended circuit against the datasheet, because the agent can misread a pin.
9. **Output review.** After export, open the Gerbers in a viewer (KiCad's Gerber viewer, or the manufacturer's online viewer) and compare with the layout.
Tell the user what was checked, and what was not.
## Manufacturing Outputs
Create these in `output/`:
- Gerber files and drill files.
- BOM and component placement (position) files, if the board is assembled by a service.
- A PDF of the schematic and of the board layers.
- A STEP model of the board, when the user needs the enclosure design.
Make the output for the chosen manufacturer, and follow its current file requirements.
