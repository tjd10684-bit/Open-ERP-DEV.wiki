# Open ERP

Open ERP is a free, open-source Windows desktop suite for small machine shops. It brings part
costing, quotes, customer orders, jobs, inspection, scheduling, invoicing and business records into
one application.

> **Project status:** The [latest Windows installer](https://github.com/tjd10684-bit/Open-ERP-Downloads/releases/latest)
> is a pre-1.0 tester release. The application API and PostgreSQL multi-user support are still in
> development, not part of that installer. Expect changes and keep independent backups of important
> data. "Open ERP" is a working name.

## Your business. Your data. Your files.

Open ERP organizes your information; it does not own it.

- In the released desktop app, records are stored in an ordinary SQLite database file that you
  choose and control. Use it from only one computer at a time.
- Recovery snapshots include readable JSON exports of those records.
- Drawings, certificates, inspection workbooks and other documents remain ordinary files in your
  document folder.

## What it covers

| Area | Modules |
| --- | --- |
| **Job Pipeline** | Part Builder, Quote Builder, PO Builder, Job Builder, Quality Builder, Invoice Builder |
| **Planning & Reports** | Master Schedule, Crystal Ball, Material Planner |
| **Business Operations** | Employee Registry, Time Tracker, Contact Registry, Sales, Expense Tracker, Finance |
| **Quality & Tooling** | Metrology Library, Material Certificates, Tooling Library |

Optional [measurement modules](Measurement-Modules) can request readings from supported gauges during
inspection.

## Start here

- **[Getting Started](Getting-Started):** download, install and explore the example shop.
- **[Company Setup](Company-Setup):** start your business database, add a logo and choose report colors.
- **[Files and Folders](Files-and-Folders):** where your database, documents and other files are saved.
- **[Backups and Google Drive](Backups-and-Google-Drive):** protect your records and documents, with
  links to Google's desktop setup guides.
- **[Roadmap](Roadmap):** what is available for testing, the unreleased 0.3.0 API and PostgreSQL
  milestone, and what's planned or being explored.
- **[Architecture and API Progress](Architecture-and-API-Progress):** diagrams of how Open ERP's
  parts connect, and which modules use the in-development application API so far.
- **[Mobile App Design Notes](Mobile-App-Design-Notes):** early design notes for scanning travelers
  and material tags from a phone.
- **[Measurement Modules](Measurement-Modules):** connect supported gauges or build your own module.
- **[U-WAVE Setup and Troubleshooting](U-WAVE-Setup-and-Troubleshooting):** connect a Mitutoyo
  receiver or Bluetooth bridge and check common connection problems.
- **[Hardware and Accessories](Hardware-and-Accessories):** the label printer, material tags, barcode
  scanner and foot pedal we use, and how to set them up.

## Project repositories

| Repository | Purpose |
| --- | --- |
| [Open-ERP-DEV](https://github.com/tjd10684-bit/Open-ERP-DEV) | Source code, tests, developer documentation and issues. Development features can be ahead of the installer. |
| [Open-ERP-Downloads](https://github.com/tjd10684-bit/Open-ERP-Downloads/releases) | Published Windows installers, release notes, checksums and matching source archives. |
| [Open-ERP-Module-SDK](https://github.com/tjd10684-bit/Open-ERP-Module-SDK) | MIT-licensed developer toolkit for measurement-device modules; not needed to install a packaged module. |
| [U-wave-module](https://github.com/tjd10684-bit/U-wave-module) | Separately downloadable Mitutoyo U-WAVE module. An experimental Windows tester preview with limited hardware validation. |
| [Agent-Edgar](https://github.com/tjd10684-bit/Agent-Edgar) | Experimental assistant from source, with a VS Code extension and a desktop chat prototype. Not bundled with Open ERP; use only with disposable training data. |
| [Open-ERP-Agent-SDK](https://github.com/tjd10684-bit/Open-ERP-Agent-SDK) | MIT-licensed protocol and Python client for the opt-in training-only Agent API. Separate from the measurement SDK and the application API pilot. |

## Questions, problems and ideas

Use [Open-ERP-DEV issues](https://github.com/tjd10684-bit/Open-ERP-DEV/issues). Include the version
shown in the Open ERP window title, what you expected and the steps that led to the problem.

**Do not post real customer, supplier, employee, financial or part information.** Use the example
database or made-up details in descriptions and screenshots.

## License

Open ERP is licensed under the
[GNU Affero General Public License v3.0 or later](https://github.com/tjd10684-bit/Open-ERP-DEV/blob/main/LICENSE).
Copyright © 2026 TD Manufacturing. Each release includes the matching source archive.
