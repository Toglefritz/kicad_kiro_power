# KiCad PCB Design Power
A [Kiro power](https://kiro.dev/docs/powers/create/) for designing custom printed circuit boards in KiCad 10 with an AI agent. It bundles an MCP server for KiCad and steering documents that set how the agent chooses parts, designs the board, and checks its work. It follows the open [Agent Plugins](https://agent-plugins.org) layout.
## What's in the Power
**An MCP server** connects the agent to KiCad through the [KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server) (MIT license). Its tools cover project creation, schematic capture, board layout, routing and autorouting, ERC and DRC, symbol and footprint search, JLCPCB parts search, assembly variants, and fabrication exports.
**Steering documents** are standing instructions the agent follows.
- `pcb-assembly-and-part-selection`: parts are chosen for how the board will be assembled. The agent asks which method applies.
  - *By hand*: parts and packages that suit a hot plate, a hot air rework station, a moderately high-end soldering iron, and magnifiers or a microscope. 0603 and 0805 passives, leaded and 0.5 mm or coarser packages, modules for radios, and no BGA.
  - *By JLCPCB*: parts from the JLCPCB library, favoring Basic and Preferred parts, with few unique Extended parts, an `LCSC` number on every symbol, and BOM and placement files for upload.
- `pcb-mcu-selection`: how to choose an MCU. It prefers chips that PlatformIO can program, and values community support, documentation, examples, and tutorials. It also covers programming, boot, and debug paths on the board.
- `pcb-design-standards`: requirements, schematic conventions, power, protection, layout, design-rule baselines, silkscreen, and the checks that run before manufacturing.
- `kicad-mcp-workflow`: server setup checks, toolboxes that keep the tool list small, and working habits such as reading results back instead of trusting a success message.
## Requirements
- KiCad 10, including its Python module. The server also supports KiCad 9.
- Node.js 18 or later.
- A clone of the server, built once. The server is not published to npm under this name.
- Optional: Java for the Freerouting autorouter, and JLCPCB Open Platform credentials for live stock and prices.
- Optional: [PlatformIO](https://platformio.org) for firmware on boards with an MCU.
## Installation
### 1. Install the MCP server
```bash
git clone --branch stable https://github.com/mixelpixx/KiCAD-MCP-Server.git
cd KiCAD-MCP-Server
```
Then follow the server's README for your platform. On macOS, the steps create a virtual environment from KiCad's bundled Python, install the Python requirements into it, and run `npm install` and `npm run build`:
```bash
/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/Current/bin/python3 -m venv venv --system-site-packages
source venv/bin/activate
npm install
pip install -r requirements.txt
npm run build
```
### 2. Point the power at the server
Set `KICAD_MCP_SERVER_DIR` to the clone's path in the environment that starts Kiro, for example in `~/.zshenv`:
```bash
export KICAD_MCP_SERVER_DIR="$HOME/MCP/KiCAD-MCP-Server"
```
Restart Kiro after setting it. `mcp.json` reads `${KICAD_MCP_SERVER_DIR}/dist/index.js`. If your Kiro version does not expand variables in `args`, replace that value in `mcp.json` with the absolute path.
### 3. Add the power to Kiro
In Kiro, open the Powers panel, choose **Add Custom Power**, and then either **Import power from GitHub** with this repository's URL, or **Import power from a folder** with a local clone. Mention a topic such as `kicad`, `pcb`, `schematic`, or `jlcpcb` in a conversation to activate it.
### Optional settings
Set these in the `env` block of `mcp.json`.
| Variable | Purpose |
| --- | --- |
| `KICAD_MCP_TOOLBOXES` | Which tool groups load at start. The power sets `core`. Use a list such as `schematic,drc,jlcpcb` to open groups from the start, or remove it to load every tool (about 250). |
| `KICAD_MCP_OPERATING_MODE` | `readonly` for design review with no edits, or `manufacturing` for read access plus exports. |
| `KICAD_PYTHON` | Path to the Python interpreter that can import `pcbnew`, when auto-detection picks the wrong one. |
| `JLCPCB_APP_ID`, `JLCPCB_API_KEY`, `JLCPCB_API_SECRET` | JLCPCB Open Platform credentials for live stock and pricing. |
## Layout
```
kicad_kiro_power/
├── plugin.json                  # Manifest: name, version, activation keywords
├── mcp.json                     # KiCAD-MCP-Server
└── dev.kiro/
    ├── INSTRUCTIONS.md          # Overview shown when the power activates
    └── steering/                # Design, part selection, MCU selection, and MCP workflow
```
The `dev.kiro/` folder is read only by Kiro. `plugin.json` and `mcp.json` follow the Agent Plugins format and can be used by other clients that support it.
## Notes
- The agent will not assume an assembly method. It asks, and records the answer in the project.
- Part availability, JLCPCB fees and library classes, manufacturer capabilities, and PlatformIO platform support change over time. The steering tells the agent to check them with the tools and the current documentation instead of relying on remembered values.
- The agent can misread a datasheet. The design standards require a datasheet review of every IC, and the final check is yours.
