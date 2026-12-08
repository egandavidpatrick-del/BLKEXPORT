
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
<img src="/images/image1.png" width="100%" alt="Auto Document Issue Updater Main User Interface">
</p>
💡 **Tip:** Click the hero image to view the full-size version.

---
<a id="enterprise-project"></a>

## 📑 Table of Contents

| 📖 Overview | 🛠️ Technical | 📚 Resources | 📈 About |
|:-----------:|:------------:|:------------:|:----------:|
| 🌐 [Platform Overview](#platform-overview) | ✨ [Key Features](#key-features) | 📦 [Contents](#repository-contents) | 📊 [Results](#results) |
| 💡 [Solution](#solution) | 🛠️ [Tech Stack](#tech-stack) | 📚 [Documentation](#documentation) | 🚦 [Project Status](#project-status) |
| 👥 [Who Is It For](#who-is-it-for) |🏗️ [BLKEXPORT Architecture](#enola-architecture) | 🖼️ [Screenshots](#screenshots-project-navigator--enola) | 👤 [Author](#author) |
| 🚀 [Why It's Better](#why-is-it-better-than-traditional-workflows)  | ⚙️ [Infrastructure](#operational-infrastructure) | 🔴 [Live Demo](#live-demo) | |
 | | |

---

## 🏗 Software Design Philosophy

> **No AI. No fluff. Just engineering.**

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

- DXF Import: Loads AutoCAD 2018 DXF (ASCII or Binary) via File > Open DXF (Ctrl+O)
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

- 
![GitHub Stars](https://img.shields.io/github/stars/egandavidpatrick-del/saubon-synogen?style=social)
![GitHub Issues](https://img.shields.io/github/issues/egandavidpatrick-del/saubon-synogen)
![License](https://img.shields.io/github/license/egandavidpatrick-del/saubon-synogen)
![Last Commit](https://img.shields.io/github/last-commit/egandavidpatrick-del/saubon-synogen)

## Auto Document Issue Register Updater User Guide
* [01. Auto Document Issue Register Updater User Guide](guide/user-guide/AUTO%20DOCUMENT%20ISSUE%20REGISTER%20UPDATER%20USER%20GUIDE%20VERSION%201.0.pdf)


#  Auto Document Issue Register Updater (Case Study – Custom Utility Application)

##  Because Document Issue Registers are heterogenous in companies the Auto Document Issue Register Updater is not a one-size-fits-all solution. The Auto Document Issue Register Updater isn't a commercial product, but rather a proof-of-concept highlighting the type of unique automation that can be achieved.

## Scroll down to the table of contents and select the Live Demo link to view demo video.

A bespoke **C# WinForms desktop application** developed as a case study to showcase how a Document Issue Registers can be automatically completed within the AEC (Architecture, Engineering & Construction) industry.

Document Issue Registers are commonly maintained as bespoke Excel workbooks, with each organisation using its own structure, formatting, document requirements and issue workflows. This makes a universal solution impractical.

The Auto Document Issue Register Updater demonstrates this approach by combining **PDF drawing discovery and validation, Excel register integration, document revision management, recipient management, issue controls and automated PDF generation** into a single desktop workflow. 

### Repository Scope

> The production application was developed as a bespoke production development, its source code remains private. This repository provides the application screenshots, user guide, demo video material for the solution.


## At a Glance

✔ Winforms application
✔ Comprehensive documentation

# The problem

Completing a Document Issue register typically is a time consuming, tedious and error intensive task completed manually. This manual approach is how most organisations complete a Document Issue Register even today.

# 🧭 Auto Document Issue Register Updater (Case Study – Custom Utility Application)

<i>Auto Document Issue Register Updater allows the user to complete a Document Issue Register the quick and easy way implemented in just 4 clicks. Import 400 drawings into blank register in just 9 seconds. This performance depends on the specification of your computer. Refer to the Specification of the Reference Test Machine in the Auto Document Register Updater User Guide which can be accessed at the top of this repository page 5.</i>
<p align="left">
<img src="/images/image1.png" width="100%" alt="Auto Document Issue Updater Main User Interface">
</p>
💡 **Tip:** Click the hero image to view the full-size version.

---
<a id="enterprise-project"></a>

## 📑 Table of Contents

| 📖 Overview | 🛠️ Technical | 📚 Resources | 📈 About |
|:-----------:|:------------:|:------------:|:----------:|
| 🌐 [Platform Overview](#platform-overview) | ✨ [Key Features](#key-features) | 📦 [Contents](#repository-contents) | 📊 [Results](#results) |
| 💡 [Solution](#solution) | 🛠️ [Tech Stack](#tech-stack) | 📚 [Documentation](#documentation) | 🚦 [Project Status](#project-status) |
| 👥 [Who Is It For](#who-is-it-for) |🏗️ [Updater Architecture](#enola-architecture) | 🖼️ [Screenshots](#screenshots-project-navigator--enola) | 👤 [Author](#author) |
| 🚀 [Why It's Better](#why-is-it-better-than-traditional-workflows)  | ⚙️ [Infrastructure](#operational-infrastructure) | 🔴 [Live Demo](#live-demo) | |
|  |  🔒 [File Locking](#File-Locking) |  | |
 | | |

---
## 🏗 Software Design Philosophy

> **No AI. No fluff. Just engineering.**

Auto Document Issue Register Updater is built like the structures I trust — with reinforced concrete and steel. What that means for your company's workflow:

* **Predictable:** It does exactly what you expect, every single time you run it.
* **Dependable:** Zero "calls home." No hidden telemetry, no internet required, and no random updates breaking your pipeline.
* **Built to Last:** Engineered for real CAD production environments, not flash demos or software trends.

I build software the way it was 20 years ago: solve the actual problem, then get out of your way. Like a good bridge, it should work flawlessly on day 1 and day 1,001. Same result. No surprises. That’s the standard I hold myself to. That’s Auto Document Issue Register Updater.

---

[Back to top](#enterprise-project)
<a id="platform-overview"></a>
## 🌐 Platform Overview
The Auto Document Issue Register Updater was originally developed for the AEC (Architecture, Engineering & Construction) industry, where organisations commonly update and maintain document issue registers.

[Back to top](#enterprise-project)
<a id="repository-contents"></a>
## 📦 Repository Contents

```text

/guide/user-guide
  Auto Document Issue Register Updater User Guide Version 1.0.(PDF)

/images/
  Auto Document Issue Register Updater screenshots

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

- Auto-detects PDF drawings in selected directory - shows [ 10 Drawing(s) ] count in title bar
- Implements aggressive drawing filename validation prior to updated in Excel register See section 23.1 in the Auto Document Register Updater User Guide in this repository
- Browse and link to Document Issue Register Excel file - Document Issue Register.xls or Document Issue Register.xlsx
- Sets Document Issue Register Directory - P:\2019 Projects\...\_Standards\
- Sets Mechanical / Electrical Drawings Directory containing PDFs
- Auto-generates Document Issue Register PDF File Name - Document Issue Register 02-09-26.pdf
- Sets Document Issue Register Output PDF Directory
- Manages Recipients List - Client, Architect, Project Manager, Quantity Surveyor, Main Contractor, Mechanical Contractor, Electrical Contractor, Structural Engineer with Initials + Name fields
- Issue Date picker - 02-09-26
- Clear controls - Clear Recipients List, Clear Issue Register Fields, Clear Drawing Fields, Clear All Revisions Fields
- Open in Excel / Open Drawing Directory / Open Register Directory / View Register PDF
- Optional Contract Specification Documents with Revision - Electrical Contract Specification, Electrical Pricing Document, Mechanical Contract Specification, Mechanical Pricing Document
- Optional Additional Supporting Documentation with Revision - Design Risk Assessment, Preliminary Inspection Plan, BCAR M&E Submittal Schedule
- Issued For - Mandatory - Preliminary, Tender, Information, Scheme, Planning, Construction
- Document Delivery - Mandatory - Prints, Shared Folder, WeTransfer, Email
- PDF Output Sheet Size - A4 / A3
- One-click <b>Update Register</b> - updates Excel and generates PDF register

---
[Back to top](#enterprise-project)
<a id="File-Locking"></a>
## 🔒 Document Issue Register File Locking Important!

The Auto Document Issue Register Updater software is designed as an on-premise application and is intended to be installed on a Windows 11 Pro 64-bit computer.

It is important to consider where the Document Issue Register spreadsheet is stored. The spreadsheet may be located either on the local hard drive of the host computer or on a shared network file server accessible to authorised users.

The software incorporates a file-locking mechanism designed to prevent multiple users from simultaneously accessing and modifying the Document Issue Register. This safeguard is effective when the spreadsheet is stored locally or on a conventional network file server.

However, it is important to note that the built-in file-locking mechanism is not effective when the Document Issue Register is accessed through a cloud-based storage solution. Cloud storage and synchronisation services may not support or recognise the application's file-locking mechanism in the same way as a local or network-based file system.

Therefore, if the Document Issue Register is stored on a cloud drive, the file-locking functionality within the Auto Document Issue Register Updater software cannot be relied upon. In this scenario, there are no guaranteed safeguards to prevent multiple users or processes from accessing and modifying the spreadsheet simultaneously.

For reliable operation of the software's file-locking and file-in-use safeguards, it is recommended that the Document Issue Register be stored either on the local hard drive of the host computer or on a conventional communal network file server.

---

[Back to top](#enterprise-project)
<a id="tech-stack"></a>
## 🛠 Tech Stack

| Component                           | Technology                                                                                               | Responsibility                                                                                   |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Operator client                     | C# WinForms                                                                                              | Auto Document Issue Register Client application                                                  |
| Microsoft Interop Excel Assembly    | C# WinForms desktop application using Microsoft Office Interop for Excel automation.                     | A .NET interoperability layer that provides programmatic access to Excel.                        |

<h4>Integrated Development Environment</h4>

- Microsoft Visual Studio 2022
  
<h4>Packager-Deployment</h4>

- Microsoft Visual Studio 2022 Installer Projects

- BLKEXPORT includes its own Windows installer (.MSI) and bootstrapper (setup.exe), allowing the software to be installed on any x64 computer. It can also be cleanly uninstalled via Programs and Features in the Control Panel.
--- 

[Back to top](#enterprise-project)
<a id="enola-architecture"></a>
## 🏗️ Auto Document Issue Register Updater (Case Study – Custom Utility Application) Architecture 

This is a standalone on-premises WinForms C# desktop application.

**1. Presentation Layer - WinForms UI**

- Single-form UI shown above hero image
- Grouped panels: Register File, Register Directory, Drawings Directory, PDF Output, Recipients List, Contract Specs, Supporting Docs, Issued For, Delivery, Sheet Size
- Browse dialogs, date picker 02-09-26, checkboxes with revision textboxes, radio groups, action buttons - Clear, Open, View, Update Register

**2. File System Layer**

- Input: Scans Mechanical or Electrical Drawings Directory Containing PDF Files - C:\...\Drawings PDF\P2\ - counts [ 10 Drawing(s) ]
- Input: Reads P:\2019 Projects\19L233 Oaklands School Fire Alarm Installation\05_RESOURCES\01_Standards\
- Output: Writes to Document Issue Register Output PDF Directory & Updates Excel Document Issue Register

**3. Data Processing Layer**

- Excel Interop: Opens Document Issue Register.xls or Document Issue Register.xlsx, populates drawing list, revision, date, recipients, issued for, delivery
- PDF Generation: Creates Document Issue Register [Date].pdf - A4/A3 selectable
- Revision Manager: Handles T1 / X revision values for 7 optional documents - Electrical/Mechanical Spec/Pricing + Design Risk Assessment, Inspection Plan, BCAR Schedule

**4. Integration Layer**

- Open Register in Excel - Process.Start Excel
- Open Drawing Directory / Open Register Directory - File Explorer
- View Register PDF - Default PDF viewer
- No database - operates directly on file system and Excel

**5. Deployment**

- Built with Microsoft Visual Studio 2022
- Packaged as x64 executable via Microsoft Visual Studio 2022 Installer Projects
- Runs on Windows 11 Pro x64-bit
- All data stays local/on-prem user computer

---

[Back to top](#enterprise-project)
<a id="screenshots-project-navigator--enola"></a>
## 🖼️ Screenshots Auto Document Issue Register Updater (Case Study – Custom Utility Application)

<h3>Auto Document Issue Register Updater - File Menu & Help Menu Options</h3>

<p align="left">
  <img src="./images/image2.png" width="49%" alt="alt="Auto Document Issue Register  - File Menu Options">
  <img src="./images/image3.png" width="49%" alt="Auto Document Issue Register - Help Menu Options">
</p>
<h3>Auto Document Issue Register Updater - About Dialog & Interactive Tooltip help</h3>
<p align="left">
  <img src="./images/image4.png" width="49%" alt="alt="Auto Document Issue Register  - File Menu Options">
  <img src="./images/image5.png" width="49%" alt="Auto Document Issue Register - Help Menu Options">
</p>
<h3>Auto Document Issue Register Updater - Only one Instance of Auto Document Issue Register Updater allowed to operate</h3>
<p align="left">
<img src="/images/image6.png" width="99%" alt="Auto Document Issue Updater Main User Interface">
</p>

💡 **Tip:** Click the image for the full-size version.

---

<a id="solution"></a>
[Back to top](#enterprise-project)
## 💡 Solution

The application solves the manual, time-consuming, tedious and error-prone process of completing a Document Issue Register for AEC projects.

How it works:

1. User selects the master Excel register - Document Issue Register.xls or Document Issue Register.xlsx
2. User points to a folder containing Mechanical or Electrical PDF drawings - app auto-detects [ 10 Drawing(s) ]
3. User confirms Recipients List - Client, Architect, PM, QS, Contractors with initials
4. User selects optional contract docs - Electrical / Mechanical Spec & Pricing with revision, plus supporting docs - Design Risk Assessment, Inspection Plan, BCAR Schedule
4. User sets mandatory issue data - Issue Date, Issued For - Information, Delivery Method - WeTransfer, Sheet Size - A4
6. Clicks <b>Update Register</b> - app automatically populates the Excel register with drawing numbers, drawing names, sheet sizes, revisions, recipients and generates the dated PDF Document Issue Register [Date].pdf in the output directory

Replaces manual copying of drawing names, dates and recipient details with an automated WinForms C# workflow that ensures consistency, accuracy across document issues.

---
[Back to top](#enterprise-project)
<a id="who-is-it-for"></a>
## 👥 Who Is It For?

Completing a Document Issue Register can be done by the following people:

* Architects
* Engineers
* BIM Coordinators
* BIM Technicians
* CAD Technicians
* Document Controllers

---
[Back to top](#enterprise-project)
<a id="why-is-it-better-than-traditional-workflows"></a>
## 🚀 Why Is It Better Than Traditional Workflows?

Auto Document Issue Register Updater is better than the traditional manual workflow because it replaces a tedious, time-consuming and error-intensive task that typically takes hours with a single-click process that completes a register in seconds. 

The software imposes aggressive drawing file import validation rules, only accepting valid PDF drawings from the selected directory and auto-detecting the drawing count in the title bar before any update can proceed. 

Instead of manually typing drawing numbers, drawing names, sheet sizes, revisions dates and recipient details, it auto-generates the dated PDF register and locks input and output to the correct project standards location. 

It enforces mandatory completion of Issued For, Document Delivery and Sheet Size, maintains consistent revision control for electrical and mechanical specifications and supporting documents, centralises the eight AEC recipient roles with initials, and simultaneously generates both the Excel register and PDF output with instant access via Open in Excel and View PDF, eliminating copy and paste errors, inconsistent file locations and missing fields while keeping all data on-premises.

---
[Back to top](#enterprise-project)
<a id="operational-infrastructure"></a>
## ⚙️ Operational Infrastructure

**Development and Test Environment**

- Developed and tested on Windows 11 Pro x64-bit Computer.

**Software Requirements**
- Microsoft Office 365 is Installed on the users computer ensuring Microsoft Excel is installed.

---
[Back to top](#enterprise-project)
<a id="live-demo"></a>
## 🔴 Live Demo

[Complete a Document Issue Register the quick and easy way Demo video](https://youtu.be/whuJu3gynh4)

---
[Back to top](#enterprise-project)
<a id="results"></a>
## 📊 Results

- Completes Document Issue Register in seconds vs hours manually
- Eliminates manual data entry for 10+ drawings - auto-detected from drawings directory
- Eliminates file naming errors - auto-generates Document Issue Register [Date].pdf
- Eliminates directory navigation errors - fixed input/output paths to P:\2019 Projects\...01_Standards\
- Ensures consistent recipient information for the current issue
- Ensures consistent revision control for contract specs - T1, X tracking for the current issue
- Ensures mandatory fields are completed - Issued For, Document Delivery, Sheet Size for the current issue
- Generates both Excel Document Issue Register.xls or Document Issue Register.xlsx and PDF output simultaneously
- Provides one-click access to register, drawing folder, and PDF via Open buttons

[Back to top](#enterprise-project)
<a id="project-status"></a>
## 🚦 Project Status

✅ Completed Project  

---
[Back to top](#enterprise-project)
<a id="author"></a>
## 👤 Author

David Egan

Sole Software Developer, Systems Designer, and Solutions Architect for the Auto Document Issue Register Updater (Case Study – Custom Utility Application)

**Note:** The Auto Document Issue Register Updater software is not commercially available.

<a href="https://www.linkedin.com/in/davidpatrickegan">LinkedIn</a> 
 
--- 

[Back to top](#enterprise-project)
<a id="enola-architecture"></a>
## 🏗️ BLKEXPORT (Case Study – Custom Utility Application) Architecture 

<p align="left">
<img src="/images/image7.png" width="100%" alt="BLKEXPORT Architecture">
</p>
 
BLKEXPORT is a standalone C# WinForms (.NET) desktop application built as a single-workflow pipeline: DXF In > Parse > Validate > Categorise > Export.

**1. Presentation Layer (WinForms)**
- MainForm: Hosts the DXF path input, tabbed DataGridView (Anonymous / Non-Attributed / Attributed), Integrity Summary panel, and primary CTAs - -Export to CSV and Export BOM to CSV.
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

1. Load: User opens any AutoCAD 2018 DXF (ASCII or Binary).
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
## ⚙️ Operational Infrastructure

**Development and Test Environment**

- Developed and tested on Windows 11 Pro x64-bit computer.

**Software Requirements**
- Computer Aided Design CAD Application required to generate AutoCAD 2018 (Binary ASCII) DXF file. Ideally AutoCAD to AutoCAD workflow.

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
