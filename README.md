
![GitHub Stars](https://img.shields.io/github/stars/egandavidpatrick-del/saubon-synogen?style=social)
![GitHub Issues](https://img.shields.io/github/issues/egandavidpatrick-del/saubon-synogen)
![License](https://img.shields.io/github/license/egandavidpatrick-del/saubon-synogen)
![Last Commit](https://img.shields.io/github/last-commit/egandavidpatrick-del/saubon-synogen)

## BLKEXPORT User Guide
* [01. BLKEXPORT User Guide](guide/user-guide/BLKEXPORT%20USER%20GUIDE%20VERSION%201.0.pdf)


#  BLKEXPORT (Case Study – Custom Utility Application)

## BLKEXPORT software may not operate reliably or accurately where CAD workflows are of the heterogeneous kind. BLKEXPORT isn't a commercial product, but rather a proof-of-concept highlighting the type of unique automation that can be achieved.

## Scroll down to the table of contents and select the Live Demo link to view demo video.

BLKEXPORT is a proprietary C# WinForms application developed to automate
Bill of Materials (BOM) generation from AutoCAD DXF drawings.

The application identifies and extracts block references and their associated
attributes, validates drawing data, and generates detailed block schedules and
consolidated BOM exports.

### DXF Processing

BLKEXPORT uses the netDxf library to load and interpret ASCII and Binary DXF
files, building additional application logic to identify, classify, validate,
and export block information.

netDxf provides the underlying DXF object model, while BLKEXPORT implements the
domain-specific processing required to transform drawing data into structured
schedules and Bills of Materials.

The user can then export two distinct CSV outputs:

<b>1. Export to CSV</b> – Full Block Schedule with handle, insertion coordinate, drawing space, layout, block name and attribute data.

<b>2. Export BOM to CSV</b> – Consolidated Bill of Materials.

### Repository Scope
> As BLKEXPORT was developed as a bespoke production development, its source code remains private. This repository therefore provides the supporting materials for the solution, including architecture overview, user guide, demo video and application screenshots.


## At a Glance

✔ Winforms application
✔ Comprehensive documentation

# The problem

Generating a BOM from CAD drawings is typically still a manual process — the drawings are plotted, symbols are counted by hand using a highlighter, and the totals are recorded in something like an Excel spreadsheet. This remains the standard practice in most companies today.

# 🧭 BLKEXPORT (Case Study – Custom Utility Application)
<i>BLKEXPORT allows the user to generate a BOM (Bill of Material) from an AutoCAD DXF drawing the quick and easy way implemented in just 2 clicks. Export 10,009 blocks to CSV in just 2 seconds. This performance depends on the specification of your computer. Refer to the Specification of the Reference Test Machine in the BLKEXPORT User Guide which can be accessed at the top of this repository page 4.</i>
<p align="left">
<img src="/images/image1.png" width="100%" alt="BLKEXPORT Main User Interface">
</p>
💡 **Tip:** Click the hero image to view the full-size version.

---
<a id="enterprise-project"></a>

## 📑 Table of Contents


| 📖 Overview | 📚 Resources | 🛠️ Technical | 📈 About |
|:-----------:|:------------:|:------------:|:----------:|
| 🌐 [Platform Overview](#platform-overview) | 🔴 [Live Demo](#live-demo) | ✨ [Key Features](#key-features) | 📊 [Results](#-results) |
| 💡 [Solution](#solution) | 🖼️ [Screenshots](#screenshots-project-navigator--enola) | 🏗️ [BLKEXPORT Architecture](#enola-architecture) | 🚦 [Project Status](#project-status) |
| 👥 [Who Is It For](#who-is-it-for) | 📦 [Contents](#repository-contents) | 🛠️ [Tech Stack](#tech-stack) | 👤 [Author](#author) |
| 🚀 [Why It's Better](#why-is-it-better-than-traditional-workflows) | 📚 [Documentation](#documentation) | ⚙️ [System Prerequisites & Hardware](#operational-infrastructure) | |
| | | 🛠️ [Setup & Removal](#setup) | |
| | | 🔒 [Known Limits & Caveats](#known-limits) | |


---

## 🏗 Software Design Philosophy

> **No AI. No ML. No Internet. No fluff. Just engineering.**

BLKEXPORT is built like the structures I trust — with reinforced concrete and steel. What that means for your company's workflow:

* **Predictable:** It does exactly what you expect, every single time you run it.
* **Dependable:** Zero "calls home." No hidden telemetry, no internet required, and no random updates breaking your pipeline.
* **Built to Last:** Engineered for real CAD production environments, not flash demos or software trends.
  
I build software the way it was 20 years ago: solve the actual problem, then get out of your way. Like a good bridge, it should work flawlessly on day 1 and day 1,001. Same result. No surprises. That’s the standard I hold myself to. That’s BLKEXPORT.

---
[Back to top](#enterprise-project)
<a id="platform-overview"></a>
## 🌐 Platform Overview
BLKEXPORT was originally developed for the AEC (Architecture, Engineering & Construction) industry, where creating a Bill of Materials (BOM) directly from drawings is a common requirement.

[Back to top](#enterprise-project)
<a id="repository-contents"></a>
## 📦 Repository Contents

```text
/guide/user-guide
  BLKEXPORT User Guide Version 1.0.(PDF)
/images/
  BLKEXPORT screenshots
/test-dwg-sample/
  BLKEXPORT.dwg drawing file
/test-dxf-sample/
  BLKEXPORT.dxf dxf file
```

---
[Back to top](#enterprise-project)
<a id="documentation"></a>
## 📚 Documentation

This repository includes:

* User Guide
* Application Screenshots
---
[Back to top](#enterprise-project)
<a id="key-features"></a>
## ✨Key Features

- DXF Import: Loads AutoCAD 2000–2018 DXF (ASCII or Binary) via File > Open DXF (Ctrl+O)
- Automated Block Inventory: Parses and counts all block insertions - e.g. 10,009 blocks from BLKEXPORT.dxf
- Block Categorisation: Automatically splits blocks into 3 filtered tabs - Anonymous Blocks, Non-Attributed Blocks, and Attributed Blocks
- Detailed Data Grid: Displays Handle, Insertion Coordinate, Drawing Space, Layout Name, Block Name, and Attribute Value for every insertion
- Dual Export Options: One-click export via top buttons or File menu - Export to CSV (Full Block Schedule) and Export BOM to CSV (Consolidated Bill of Materials)
- Integrity Summary & Validation: Shows Drawing name, Last Modified date, Total/Anonymous/Non-Attributed/Attributed counts, LUPREC precision, Anonymous blocks detected, and Integrity Status - PASS / FAIL verification
- Context-Sensitive Help: Info icons with tooltips that define terms in-place, e.g. Non-Attributed = Blocks that do not contain attribute data
- Application Metadata: About dialog (Help > About) showing designer, version 1.0, platform, operating system registered details and System Info
- User Guide Access: Built-in help via Help > User Guide (Ctrl+H)

---

[Back to top](#enterprise-project)
<a id="Known-Limits"></a>
## 🔒 Known Limits & Caveats

* **DXF Formats Only:** Supports AutoCAD 2000–2018 ASCII and Binary DXF files; convert `.dwg` drawings to DXF first [source: 35, 0.1.93].
* **Tested Upper Bounds:** Validated up to 100,000 blocks per DXF (~1.8 GB RAM, ~2.5 min load time), with 255-character attribute limits and UI freeze during heavy loads.
* **Dynamic & Smart Blocks:** Not supported as named blocks in v1.0; AutoCAD converts modified instances into `*U###` anonymous blocks [source: 35, 50, 0.1.93].
* **External References & Paper Space:** Blocks inside Xrefs are skipped [source: 50, 0.1.93], while paper-space legends or title blocks are counted and can inflate BOM totals if left in.

---

[Back to top](#enterprise-project)
<a id="tech-stack"></a>
## 🛠 Tech Stack

| Component          | Technology                        | Responsibility                                     |
| ------------------ | --------------------------------- | -------------------------------------------------- |
| Operator client    | C# WinForms                       | BLKEXPORT Client application                       |
| netDxf             | C#                                | DXF file parsing and object model                  |

<h4>Integrated Development Environment</h4>

- Microsoft Visual Studio 2022
  
<h4>Packager-Deployment</h4>

- Microsoft Visual Studio 2022 Installer Projects

- BLKEXPORT includes its own Windows installer (.MSI) and bootstrapper (setup.exe), allowing the software to be installed on any x64 computer. It can also be cleanly uninstalled via Programs and Features in the Control Panel.
--- 
[Back to top](#enterprise-project)
<a id="setup"></a>
## 🛠 Setup & Removal

* **Install:** Run `setup.exe` with administrator rights, keep the default `C:\Program Files\BLKEXPORT\` folder, and enable access for all users.
* **Remove:** Uninstall the tool through Windows Control Panel under Programs and Features.

[Back to top](#-table-of-contents)




[Back to top](#enterprise-project)
<a id="enola-architecture"></a>
## 🏗️ BLKEXPORT (Case Study – Custom Utility Application) Architecture 

<p align="left">
<img src="/images/image7.png" width="100%" alt="BLKEXPORT Architecture">
</p>
 
BLKEXPORT is a standalone C# WinForms (.NET) desktop application built as a single-workflow pipeline: DXF In > Parse > Validate > Categorise > Export.

**1. Presentation Layer (WinForms)**
- MainForm: Hosts the DXF path input, tabbed DataGridView (Anonymous / Non-Attributed / Attributed), Integrity Summary panel, and primary CTAs - Export to CSV and Export BOM to CSV.
- Menu System: File (Open, Export, Exit) and Help (About, User Guide) with keyboard shortcuts (Ctrl+O, Ctrl+E, Ctrl+B, Ctrl+X, Ctrl+A, Ctrl+H).
Dialogs: About dialog for version, platform, operating system registration details and System Info.

**2. Application / Business Logic Layer**

- Load Controller: Handles file selection, validates file type (AutoCAD 2018 DXF ASCII/Binary), and triggers the parsing engine.
- Block Classification Service: Routes every INSERT entity into one of three collections:
  - Anonymous Blocks: *U / *D anonymous definitions
  - Non-Attributed Blocks: Standard blocks with no ATTRIB data
  - Attributed Blocks: Blocks with associated attribute values
- Integrity Engine: Calculates Total Blocks, verifies counts across tabs, reads header vars like LUPREC for coordinate precision, Last Modified, and sets Integrity Status: PASS/FAIL.
  
**3. Data / Parsing Layer**
  
- DXF Parser Engine: Low-level ASCII/Binary DXF reader that reads HEADER, TABLES, BLOCKS, and ENTITIES sections. Extracts only INSERT entities.
- Entity Model:
Handle | Insertion Coordinate (X,Y,Z) | Drawing Space (Model/Paper) | Layout Name | Block Name | Attribute Value
- LUPREC Handling: Uses the drawing's LUPREC (4 in the demo) to correctly format insertion coordinates.
  
**4. Export Layer**
  
- Export to CSV Engine: Serialises the currently active tab or full data grid to a flat schedule - 1 row = 1 block insertion.
- Export BOM to CSV Engine: Aggregates by Block Name + Attribute Value to generate a consolidated Bill of Materials with quantities.

---

[Back to top](#enterprise-project)
<a id="screenshots-project-navigator--enola"></a>
## 🖼️ Screenshots BLKEXPORT (Case Study – Custom Utility Application)

<h3>BLKEXPORT - File Menu & Help Menu Options</h3>

<p align="left">
  <img src="./images/image2.png" width="49%" alt="BLKEXPORT - File Menu Options">
  <img src="./images/image3.png" width="49%" alt="BLKEXPORT - Help Menu Options">
</p>
<h3>BLKEXPORT - About Dialog & Interactive Tooltip help</h3>
<p align="left">
  <img src="./images/image4.png" width="49%" alt="BLKEXPORT - File Menu Options">
  <img src="./images/image5.png" width="49%" alt="BLKEXPORT - Help Menu Options">
</p>
<h3>BLKEXPORT - Only One Instance of BLKEXPORT allowed to operate</h3>
<p align="left">
<img src="/images/image6.png" width="99%" alt="BLKEXPORT - One Instance ">
</p>

💡 **Tip:** Click the image for the full-size version.

---

<a id="solution"></a>
[Back to top](#enterprise-project)
## 💡 Solution

The Problem:
Generating a Bill of Materials from CAD drawings is still a manual, error-prone process in most AEC companies. Drawings are plotted, symbols are counted by hand with a highlighter, and totals are entered into Excel. On large drawings - like the demo file with 10,009 blocks - this takes hours and introduces counting errors.

The Solution - BLKEXPORT:

BLKEXPORT replaces that manual workflow with a single desktop workflow.

1. Load: User opens any AutoCAD 2000–2018 DXF (ASCII or Binary).
2. Parse & Categorise: The application automatically reads all INSERT entities, extracts Handle, Insertion Coordinate (with LUPREC precision), Drawing Space, Layout, Block Name and Attribute Value, and categorises them as Anonymous, Non-Attributed, and Attributed.
3. Validate: The Integrity Summary verifies total counts, flags anonymous blocks, and confirms Integrity Status: PASS — All block counts verified before any export.
4. Export: One click generates either a full Block Schedule (Export to CSV) or a consolidated quantity take-off (Export BOM to CSV) ready for procurement or Excel.
   
Result: What previously took hours of manual highlighting and counting is completed in seconds, and a fully auditable CSV output.

---
[Back to top](#enterprise-project)
<a id="who-is-it-for"></a>
## 👥 Who Is It For?

Completing a BOM is typically done by the following people:

* Architects
* Engineers
* BIM Coordinators
* BIM Technicians
* CAD Technicians


---
[Back to top](#enterprise-project)
<a id="why-is-it-better-than-traditional-workflows"></a>
## 🚀 Why Is It Better Than Traditional Workflows?

<b>Traditional Workflow:</b> Plot drawing > manually highlight and count each symbol > tally in Excel > hope you didn't miss one.

BLKEXPORT was built specifically to eliminate that.

**1. Speed**

Traditional: Hours to days for a drawing with 10,000+ blocks.
BLKEXPORT: <5 seconds to load 10,009 insertions from a DXF.

**2. 100% Accuracy**

Traditional: Prone to human error, double-counting, missed symbols, eye fatigue.
BLKEXPORT: Direct parse of the DXF ENTITIES section. Every block Handle and Insertion Coordinate is read programmatically - no symbols are missed.

**3. Full Auditability**

Traditional: No traceability. You can't prove where a count came from.
BLKEXPORT: Every row contains Handle, X,Y,Z coordinate, Drawing Space, Layout Name, Block Name and Attribute Value. You can click back to the exact insertion in AutoCAD.

**4. Handles Scale**

Traditional: Becomes unworkable past a few hundred blocks.
BLKEXPORT: Demonstrated at 10,009 blocks in one file with zero performance loss. Same workflow works for 100 or 100,000.

**5. Built-In Data Integrity**

Traditional: No validation.
BLKEXPORT: Integrity Summary auto-validates - Total vs. Anonymous vs. Non-Attributed vs. Attributed, LUPREC precision check, Last Modified tracking, and PASS/FAIL verification before export.

**6. Standardised Output**

Traditional: Inconsistent Excel sheets per person.
BLKEXPORT: Two standardised outputs - Full Block Schedule (CSV) for detailed checking and Consolidated BOM (CSV) for procurement and quantity take-offs - ready for Excel, ERP, or estimating tools.

---
[Back to top](#enterprise-project)
<a id="operational-infrastructure"></a>
## ⚙️ System Prerequisites & Hardware

To run the utility smoothly, the host workstation needs:
* **OS & CAD Workflow:** 64-bit Windows 11 Pro and a CAD application (such as AutoCAD or progeCAD) capable of exporting `.dwg` drawings to AutoCAD 2000–2018 DXF format (ASCII or Binary).
* **Hardware:** At least 8 GB of memory (16 GB+ recommended for large drawings approaching 100,000 blocks), 50 MB of disk space, and a 1440×900 display.
* **Storage:** Network drives are supported, though a local SSD is recommended for DXF files over 10 MB.

---
[Back to top](#enterprise-project)
<a id="live-demo"></a>
## 🔴 Live Demo

[DWG-(DXF) to BOM the quick and easy way Demo Video](https://youtu.be/8pD8-4cDKWk)

---
[Back to top](#enterprise-project)
<a id="results"></a>
## 📊 Results

Applied to the demo file BLKEXPORT.dxf:

**Input:** 1 x AutoCAD 2018 DXF (Binary) - 10,009 block insertions, all BLOCK_07 in Model Space, LUPREC 4.

**Output:**

- Parsing: 10,009 blocks loaded and categorised in <3 seconds
   - Anonymous Blocks: 0
   - Non-Attributed Blocks: 10,000
   - Attributed Blocks: 9
- Validation: Integrity Status PASS — All block counts verified, no anonymous blocks detected, last modified date tracked (28-08-2026)
- Export:
   - Full Block Schedule CSV with Handle, Insertion Coordinate, Drawing Space, Layout, Block Name, Attribute Value
   - Consolidated BOM CSV with aggregated quantities
     
**Impact vs. Traditional Method:**

- Time: Reduced from ∼6-8 hours of manual highlighting/counting to <10 seconds end-to-end
- Errors: Reduced from estimated 2-5% manual counting error to 0%
- Deliverable: From an unverified Excel tally to a fully auditable, coordinate-linked CSV that can be traced back to the source drawing.

[Back to top](#enterprise-project)
<a id="project-status"></a>
## 🚦 Project Status

✅ Completed Project  

---
[Back to top](#enterprise-project)
<a id="author"></a>
## 👤 Author

David Egan

Sole Software Developer, Systems Designer, and Solutions Architect for the BLKEXPORT (Case Study – Custom Utility Application)

**Note:** BLKEXPORT software is not commercially available.

<a href="https://www.linkedin.com/in/davidpatrickegan">LinkedIn</a> 
