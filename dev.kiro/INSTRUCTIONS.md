# KiCad PCB Design
Conventions and tooling for designing custom PCBs in KiCad 10 with an AI agent.
## What it covers
- Steering
  - `pcb-design-standards`: requirements, schematic and layout rules, design-rule baselines, silkscreen, and the checks that must pass before manufacturing.
  - `pcb-assembly-and-part-selection`: how to choose parts and packages for the assembly method, either by hand (hot plate, hot air, soldering iron, and magnification) or by JLCPCB (parts from its library).
  - `pcb-mcu-selection`: how to choose an MCU or MCU module, preferring chips that PlatformIO supports and that have strong community support, and how to design in the programming path.
  - `kicad-mcp-workflow`: setup, toolboxes, and working habits for the KiCAD-MCP-Server.
- MCP server `kicad` (KiCAD-MCP-Server): schematic capture, board layout, routing, ERC and DRC, library and JLCPCB part search, and fabrication exports. The server is cloned and built separately, and `KICAD_MCP_SERVER_DIR` must point to the clone.
## Which guide to use
- Starting a board, drawing a schematic, placing or routing: `pcb-design-standards`.
- Choosing any part, package, or footprint, or searching the JLCPCB library: `pcb-assembly-and-part-selection`. Ask whether the board is hand assembled or built by JLCPCB first.
- A board with a microcontroller: `pcb-mcu-selection`, together with `pcb-assembly-and-part-selection`.
- Calling KiCad MCP tools, or fixing a server that will not start: `kicad-mcp-workflow`.
