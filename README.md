<h1 align="center">Altium Designer - PCB Design and Schematic Capture Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-4c9a2a?style=flat" alt="Release 2026"></p>

<p align="center"><i>Altium Designer - PCB layout software, schematic capture, design rule checking, 3D PCB, ECAD tool</i></p>

<p align="center"><img src="./assets/cover.png" alt="Altium Designer on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Windows Install Guide</h2>

<p align="center">
  <a href="https://abenagunes.github.io/altium-designer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Altium Designer

Altium Designer is a commercial electronic design automation suite from Altium Limited for schematic capture, PCB layout, and 3D design rule checking. It targets electronics engineers building boards from single-sheet prototypes to multi-layer production assemblies on Windows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Intel Core i5 or equivalent | Intel Core i7 / Ryzen 7 or better |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable, 1 GB VRAM | Dedicated GPU, 4 GB VRAM |
| Storage | 10 GB free SSD space | 40 GB free NVMe SSD |
| Display | 1920x1080 | 2560x1440 dual monitor |

## Recipes

### Recipe 1: Create a new PCB project from a template

Start a project with the right schematic and PCB pair already linked.

1. Open **File > New > Project** and pick a **PCB Project** template.
2. Name the project and choose the target folder, then click **Create**.
3. Right-click the project in the Projects panel and select **Add New to Project > Schematic**.
4. Repeat with **Add New to Project > PCB**, then save all files with **File > Save All**.

**Gotcha:** A project saved without an explicit PCB document leaves the schematic disconnected from layout until you add one manually.

### Recipe 2: Run a design rule check on a routed board

Catch clearance, width, and via violations before fabrication.

1. Open the `.PcbDoc` and press **T** then **D** to open **Design > Rules**.
2. Confirm the Electrical, Routing, and Manufacturing categories have your intended values.
3. Use **Tools > Design Rule Check** and enable **Create Report File**.
4. Read the resulting HTML report and jump to each violation from the Messages panel.

**Gotcha:** Rules scoped to a net class are ignored for nets not assigned to that class, so verify class membership first.

### Recipe 3: Generate Gerber and NC drill output files

Produce the fabrication package your board house expects.

1. Open the PCB and go to **File > Fabrication Outputs > Gerber Files**.
2. On the **Layers** tab choose **Used On** and confirm units and format.
3. On the **Drill Drawing** tab enable the drill symbols you need.
4. Click **OK**, then run **File > Fabrication Outputs > NC Drill Files** to emit the Excellon files.

**Gotcha:** Gerbers without matching NC drill files are rejected by most fabs, so always export both in the same session.

### Recipe 4: Build and export a 3D STEP model of the board

Share a mechanical model with your enclosure designer.

1. Open the `.PcbDoc` and confirm every component has a 3D body attached.
2. Select **File > Export > STEP 3D**.
3. Choose output path and options, keep **Export as Single Part** if the enclosure team needs one solid.
4. Click **OK** and open the result in a STEP viewer to sanity check clearances.

**Gotcha:** Components with only 2D footprints export as flat outlines, so verify 3D bodies in the **Properties** panel before exporting.
​
### Recipe 5: Create a reusable schematic component

Add a part to your local library so it can be placed repeatedly.

1. Open or create an **Integrated Library** or **SchLib** document via **File > New > Library > Schematic Library**.
2. Draw the symbol body and pins under the **Place** menu, setting electrical type per pin.
3. Fill in the **Design Item ID**, **Comment**, and **Footprint** fields in the Properties panel.
4. Save, then use **Tools > Component Properties** to link the matching PCB footprint.

**Gotcha:** Pins with mismatched designators between symbol and footprint break the netlist at import, so cross check numbering.

### Recipe 6: Route a differential pair with interactive tuning

Lay out a matched impedance pair quickly on a high speed net class.

1. Assign both nets to a **Differential Pair** class and set the target impedance rule.
2. Use **Place > Interactive Differential Pair Routing** and click the first pad.
3. Route to the destination, then switch to **Interactive Diff Pair Length Tuning** to hit the target skew.
4. Verify length and phase in the **PCB** panel before committing the route.

**Gotcha:** Tuning only applies along the selected segment, so finish routing the full pair before running length tuning.

## FAQ
​
### How do I migrate an older Protel or P-CAD design into Altium Designer?
Use **File > Import Wizard** and select the legacy format. The wizard maps layers and libraries, then opens the converted project as a native `.PrjPcb` for review.

### Can I reuse a schematic sheet across multiple projects?
Yes. Save the sheet as a standalone `.SchDoc` and add it as a **Sheet Symbol** through **Design > Create Sheet Symbol From Sheet**. Reference the same file path in each project.

### Where does Altium Designer store my global preferences and licenses?
Preferences live under **DXP > Preferences** and are tied to your Altium account sign in. Offline seats store the license locally, so back up the roaming profile folder before reinstalling Windows.

### How do I check whether my board meets a specific clearance for a single net?
Open **Design > Rules**, add a new **Clearance** rule scoped to that net, and set the value. Run **Tools > Design Rule Check** to confirm only that net is flagged.

## Notes

Altium Designer and Altium are trademarks of Altium Limited. Windows is a trademark of Microsoft Corporation. This page is an independent reference and is not affiliated with or endorsed by Altium Limited.

<!-- m:46d450abc2 -->
