# pcbAnalizer – web version

(formerly PCB Analyzer)

Reverse engineer one- and two-sided printed circuit boards from photos, in the browser: put the top and bottom photo on
top of each other, draw the copper and the parts over them, and get a netlist or a KiCad board / schematic out.

### ▶ Open the app: https://adamszumut.github.io/pcb-analyzer-web/

Nothing to install, no account. Everything runs in your browser; **your photos and projects are not uploaded anywhere**.

**Contents:** [Quick start](#quick-start) · [Browsers](#which-browser) · [Where projects are stored](#where-your-projects-are-stored) ·
[Your own board, step by step](#your-own-board-step-by-step) · [Features](#what-you-can-do) ·
[**What does not work here**](#what-does-not-work-in-the-web-version) · [Shortcuts](#keyboard-and-mouse) ·
[Problems](#if-something-goes-wrong) · [License](#license)

## Quick start

1. Open the app and press **Open project…**
2. Choose a sample:
   - **Demo board** – a small synthetic board, good for trying the tools;
   - **Sample: nyak1** – a real scanned board with 232 parts (about 8 MB, loads once). Only to look at and try things on: it has no ZIP
     download and no exports.
3. Look around: **wheel** = zoom, **right-button drag** = pan, **Tab** = other side of the board, **H** = whole board.
4. Click a pad or a trace. Everything with the same colour is one net; tick **Highlight net** to follow it.

The samples are copied into your browser, so you can change anything in them.

**On your first visit a guided tour starts by itself**: everything goes dark except the part it explains. **Enter** = next, **←** = back, **Esc** = end.
Start it again any time with **File → Guided tour…**.

## Which browser

Use a computer with a mouse and keyboard; the app is not made for touch screens.

| | Chrome / Edge (desktop) | Other browsers |
| --- | --- | --- |
| Projects in the browser's storage | yes | yes, in a recent version |
| Projects in a folder on your disk | **yes** | no |

**Chrome or Edge is recommended**, because only there can you keep the project as normal files.

## Where your projects are stored

You choose this in **File → New project… → Save**:

- **In a folder on this computer** (Chrome / Edge, recommended): the photos, `project.json` and the exports are normal
  files. You can back them up, copy them to another computer and open them with **Open project… → Open folder…**.
  The browser may ask for permission to the folder again after a restart.
- **In this browser**: no folder is needed, but the project exists only in this browser on this computer.

**Open project…** shows two buttons next to each project kept in the browser:

- **⬇ ZIP** downloads the whole project (`project.json`, photos, exports). Unpack it and open the folder with
  **Open folder…** in Chrome / Edge to continue there;
- **Delete** removes it from the browser for good. For a sample the button is called **Reset**: your copy is deleted and
  the sample is loaded fresh the next time you open it.

> ⚠ **Clearing the browser's site data deletes the projects stored in the browser**, and the browser may also remove them
> by itself when the disk is nearly full. Download the ZIP now and then, or use a folder for work you want to keep.

Changes are saved automatically about 2 seconds after you stop editing; the state is shown under the project name.

## Your own board, step by step

1. **Make the photos.** One of the top and one of the bottom, as straight and evenly lit as possible; a flatbed scanner
   works very well. Crop both to the board edge. Use **JPG or PNG**.
2. **File → New project…** – name, where to save, copper layers (1 = single sided, 2 = double sided), the photos, and
   the board width or height in mm. The size sets the scale if the photo is cropped exactly to the board edge.
3. **Align the bottom photo.** It is mirrored for you, but in the web version you line it up by hand:
   **Layers → Align by points…**, click a hole on the top photo, then the same hole on the bottom photo; 3–4 holes near the
   corners are enough. **Apply** keeps the result. The Photo editor (**I**) can also move, rotate and scale it.
4. **Check the scale** (if you gave no size): **Measure (M)**, click two points with a known distance – for example the
   outer pins of a 10-pin 2.54 mm header are 22.86 mm apart – and enter the real value in the **Scale** section.
5. **Draw the copper**: vias (**V**), through-hole pads (**T**), SMD pads (**P**), traces (**W**), copper fills (**K**).
   For ICs and connectors use **Place component… (E)** or the generator (**A**) instead of single pads.
6. **Make the parts**: Shift+click the pads in pin order, then type, reference and value → **Make component**.
7. **Export ▾ → Design check** lists pads that connect to nothing, trace ends in the air, one net with two names, and so on. Click a line to see the place.
   **Rule check before ordering** tells whether a factory can make the board: clearances, trace widths, drills, copper rings, distance to the edge.
8. **Export ▾** – choose a format; the file is downloaded. Draw the board outline (**U**) first for a complete KiCad board.

## What you can do

- **Draw and edit**: vias, THT / SMD / test pads, traces with 45° and 90° bends, copper fills with arcs, holes and
  cut-outs, spark gaps, silkscreen text and lines, board outline. Undo / redo, grid and snapping, size presets.
- **Guided tour** through the program on the demo board.
- **Design check** and **rule check before ordering** as clickable lists (limits in **⚙ → Design rules**), and **board links**: join the connectors of two boards and follow a net across.
- **Parts**: built-in footprint library with search and filters (chip parts, SOT, SOIC, SOP, QFP, QFN, LGA, DIP, headers, connectors … about 940) plus your own saved footprints (kept in this browser),
  generators for rows, matrices, DIP / SOIC, QFP / QFN and BGA, and pin names for common ICs.
- **Follow the circuit**: nets coloured automatically, net highlight, layer focus (**D**), and a search (**Ctrl+F**) for
  parts, pins, nets, vias … e.g. `U2.5`, `GND`, `10k`.
- **Schematic view (Y)**: the parts as symbols connected by net names – arrange them, set symbol types and values, make parts
  from loose pads, jump between symbol and board.
- **Blocks**: save a group of parts as a named sub-circuit with a note and show its frame on the board.
- **Photo editor (I)**: move, rotate, scale, mirror, level and crop the photos, or turn the whole board.
- **Resistor codes (J)**: colour bands and SMD markings ↔ value.
- **Panels** (**File → Panels…**): choose what is shown on the right, in a left panel, or not at all; the arrows at the ends of the top bar
  (`N`, `Shift+N`) show and hide them.
- **Export**: netlist as text or JSON, KiCad netlist (`.net`), KiCad board (`.kicad_pcb`), KiCad schematic (`.kicad_sch`), parts list (CSV),
  and **production files**: Gerber + drill (ZIP) and the placement list. Look at them in a Gerber viewer before ordering.
- **Import**: new top / bottom photos, net names and pin names from a KiCad netlist.
- Several projects open at once in tabs.

## What does not work in the web version

The full pcbAnalizer has a Python / OpenCV part for image recognition and a local server. A static web page has neither,
so these are missing here:

| Not available here | What to do instead |
| --- | --- |
| **Automatic alignment** of the bottom photo from the drill holes, and the correction of scanner distortion | **Align by points…** (click the same holes on both photos) |
| **AutoGen** – automatic detection of vias, pads, traces and copper fills | Draw them; the generator (**A**) and footprints (**E**) save the most time |
| **History / versions** – going back to earlier saved states | Ctrl+Z while the project is open; keep copies: **⬇ ZIP**, or `project.json` of a folder project |
| **Block netlist** export (ports and internal nets of a block) | The Blocks panel itself works; export the whole netlist |
| **Readable KiCad drawing** (a sheet per block), comparing netlists and KiCad drawings, net names as a table | Export the KiCad schematic; compare it by eye |
| **Copy to modify** – changing a board with its circuit kept | – |
| **Your own device library** (*＋ My library*) | The built-in devices work, and pin names can be typed for each part |
| The **`pcba` command line** and working on the board with Claude Code from inside the page | – |

The full version is not public at the moment, so the menu items for these are greyed out or say that they need it.

Other limits:

- **Inner layers** of multilayer boards cannot be drawn (the number of layers is only stored).
- **EasyEDA** import / export is planned; the menu entry does nothing yet.
- No accounts, no sync between computers and no working together on one project.
- A project folder that another program changes is reloaded within about 2 seconds, but do not edit it in two places at
  the same time: here the last save wins.
- A downloaded ZIP cannot be loaded back directly: unpack it and open it as a folder (Chrome / Edge).

## Keyboard and mouse

| | |
| --- | --- |
| `S` select · `M` measure · `V` via · `T` THT pad · `P` SMD pad · `O` test pad | `W` trace · `K` copper fill · `G` spark gap · `X` text · `L` silk line · `U` outline |
| `A` generator · `E` place component · `I` photo editor · `J` resistor codes · `Y` board / schematic | `Tab` other side · `1` / `2` show / hide photos · `[` / `]` photo opacity · `D` layer focus |
| `R` rotate · `Del` delete · `Enter` finish · `Esc` cancel · `Backspace` last point | `Q` grid · `Shift+Q` grid snap · hold `Alt` no snapping · `B` bend mode · `C` arcs in fills |
| `Ctrl+Z` / `Ctrl+Y` undo / redo · `Ctrl+F` search · `Ctrl+O` open | `H` whole board · `N` / `Shift+N` hide the right / left panel · `,` settings |

**Wheel** zoom · **middle or right button drag**, or **Space + drag** pan · **Shift+wheel** size of the current tool ·
**Shift+click** select more · **Alt+click** a single pad of a part · **double-click** properties of an item.

## If something goes wrong

- **“Could not open it”** for a folder project: the folder was moved, or the browser was not given permission. Use
  *Open folder…* and allow access.
- **No “Open folder…” button**: this browser cannot work with folders; use Chrome or Edge on a computer.
- **Sizes are only in px**: the scale is not set yet – see step 4 above.
- **The photo does not appear**: save it as JPG or PNG; most browsers cannot show TIFF.
- **A sample is messed up**: undo with Ctrl+Z, or press **Reset** next to it in *Open project…*.

Found a bug? Open an [issue](https://github.com/adamszumut/pcb-analyzer-web/issues).

## License

This repository contains only the built web app. **PolyForm Strict 1.0.0** – noncommercial use only, no changes or
redistribution (see [LICENSE.md](LICENSE.md) and [NOTICE.md](NOTICE.md)). Based on cirdis by Matti Eiden (MIT, see
[NOTICE.md](NOTICE.md)).
