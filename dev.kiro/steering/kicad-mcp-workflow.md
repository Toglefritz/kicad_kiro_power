---
name: kicad-mcp-workflow
description: How to use the KiCAD-MCP-Server (the kicad MCP server) to create and edit KiCad 10 projects. Use when calling any KiCad MCP tool, creating a project, editing a schematic or board, syncing a schematic to a board, running ERC or DRC, searching parts, exporting Gerbers, or when the kicad MCP server is missing, not starting, or showing too few tools.
inclusion: auto
---
# Using the KiCad MCP Server
This power bundles the [KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server) (MIT license) as the `kicad` MCP server. It drives KiCad through its Python API, with an optional live connection to the KiCad window through the IPC API. Its tool names and options change between releases, so list the tools the connected server offers before relying on a name from this document.
## Requirements
- KiCad 10 (the server supports 9 and 10). The KiCad installation must include its Python module (`pcbnew`).
- Node.js 18 or later.
- A clone of the server, built once. It is not published to npm under this name. The `kicad-mcp` package on npm is a different project.
- The environment variable `KICAD_MCP_SERVER_DIR` set to that clone's path, so that `mcp.json` can find `dist/index.js`.
Optional, for more features:
- Java, for the Freerouting autorouter.
- JLCPCB Open Platform credentials (`JLCPCB_APP_ID`, `JLCPCB_API_KEY`, `JLCPCB_API_SECRET`) for live stock and price lookups. The server runs without them and searches a local database.
## Setup Check
If the `kicad` server's tools are missing or the server does not start, check in this order, and report what you find:
1. `node --version` is 18 or later.
2. `echo $KICAD_MCP_SERVER_DIR` is set, and `$KICAD_MCP_SERVER_DIR/dist/index.js` exists. If `dist/` is missing, the server was not built. Run `npm install` and `npm run build` in that directory.
3. KiCad's Python can import `pcbnew`. On macOS, the interpreter is `/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/Current/bin/python3`. Run it with `-c "import pcbnew; print(pcbnew.GetBuildVersion())"`.
4. The Python requirements are installed **for that interpreter**, not the system Python. On macOS, the server's README creates a virtual environment from KiCad's Python with `--system-site-packages` and installs `requirements.txt` into it. A server that cannot find its dependencies fails to start silently, and the client times out after about 30 seconds.
5. If the server finds the wrong Python, set `KICAD_PYTHON` to the right interpreter in the server's `env`.
Do not install software or change the user's configuration without asking. The server's README has current, platform-specific steps. Follow them, and use `scripts` and setup scripts only after the user agrees.
## Keeping the Tool List Small
The server has more than 250 tools, and each tool definition costs context. `mcp.json` sets `KICAD_MCP_TOOLBOXES=core`, which starts a smaller set of core tools plus `search_tools`, `list_toolboxes`, `open_toolbox`, and `close_toolbox`.
- Use `list_toolboxes` to see the groups, and `open_toolbox` to open those that the task needs (for example `schematic`, `routing`, `drc`, `export`, `jlcpcb`, `variants`). Close them again when done.
- Some clients do not re-read the tool list until a new message or a restart. If an opened tool is not available, tell the user and ask them to send another message. If it is still missing, ask the user to name the toolboxes in `KICAD_MCP_TOOLBOXES` (for example `schematic,drc,jlcpcb`) and restart the server.
- Use `search_tools` to find a tool by keyword instead of guessing its name.
- For design review without edits, the user can set `KICAD_MCP_OPERATING_MODE=readonly`. `manufacturing` adds the export tools.
## Working Habits
- **Confirm the project path before writing.** Create projects in the folder the user names. Do not write into the KiCad install, the server clone, or an unrelated project.
- **Do not edit a file that is open in KiCad.** The server refuses schematic edits while KiCad has the schematic open, because KiCad would overwrite them. Ask the user to close the schematic window, or work through the live (IPC) connection if it is active. After edits, ask the user to reopen or reload the file.
- **Back up before large edits.** Commit to git first, or copy the project.
- **Do not trust a success message alone.** After a change, read the result back: list components, nets, or the DRC report, and export an image when the change affects the layout. The server has had cases where a call reported success while the data was unchanged.
- **Work in the order of the design.** Requirements, project, schematic, ERC, footprints and sync to the board, outline and constraints, placement, routing, zones, DRC, review, exports. See the verification list in `pcb-design-standards`.
- **Prefer batch tools** (such as `batch_connect`, `batch_edit_schematic_components`) for many similar edits, and check the result after each batch.
- **Use the dynamic symbol and footprint search** (`search_symbols`, `search_footprints`) rather than inventing library names. Confirm a footprint's pad layout with `get_footprint_info` or an exported image.
- **Verify pin numbers and names** against the datasheet and the symbol. A wrong pin on an IC is a common failure.
- **Place the schematic legibly.** Use `check_schematic_legibility` after drawing, and fix overlaps.
- **Autorouting is a tool, not a finish.** If `autoroute` is used, set design rules and net classes first, route power and critical nets by hand where it matters, and review every result with DRC.
## Part Search and BOM Fields
- Use `download_jlcpcb_database` once, then `search_jlcpcb_parts`, `get_jlcpcb_part`, and `suggest_jlcpcb_alternatives`. See `pcb-assembly-and-part-selection` for how to choose.
- Write sourcing data into symbol fields with `set_schematic_component_property` or `edit_schematic_component`: `MPN`, `Manufacturer`, `LCSC`, and a distributor field if used.
- For boards with optional parts, use KiCad 10 assembly variants (`create_variant`, `set_component_variant`, `export_variant_bom`).
## Exports
- Fabrication: `export_gerbers`, `export_drill`, `export_bom`, `export_pos`. Confirm each tool's parameters from its schema. Several older and newer tools overlap (for example `export_gerber` and `export_gerbers`).
- Review: `export_pdf` or `export_pcb_pdf`, and `export_3d` for a STEP model.
- Check that each tool wrote files in the folder you expect, and list them. A tool can report a layer list without writing a file.
## When a Tool Fails
- Read the error. Do not retry the same call unchanged more than once.
- Check whether the file is open in KiCad, whether the path is right, and whether the arguments match the tool's schema.
- Report a tool bug to the user plainly, with the tool name, the arguments, and the result. The server's issue tracker is at https://github.com/mixelpixx/KiCAD-MCP-Server/issues.
- If a task cannot be done through the tools, say what the user can do in KiCad's window, instead of editing KiCad files by hand.
