# Architecture and API Progress

> **Development status, December 15, 2026 (source commit `0c20693`):** The application API and
> PostgreSQL support exist only in the [source code](https://github.com/tjd10684-bit/Open-ERP-DEV).
> They are not part of the [released Windows installer](https://github.com/tjd10684-bit/Open-ERP-Downloads/releases/latest),
> which still keeps records in a SQLite file. When running from source, API mode is off by default
> and is turned on with `OPEN_ERP_API=1`.

Open ERP is one Windows desktop app with 18 modules in four groups. They all share **one database**
and **one document folder**. Today every screen uses the database directly by default. In API mode,
the screens instead go through the Open ERP API, which runs inside the app on the same computer.
The plan is to move that API, together with PostgreSQL, onto a shop server so several people can
work at once.

## System overview

![Open ERP system overview: office PCs, shop hardware and the Edgar assistant connect to the desktop app; its modules reach data directly or through the Open ERP API; both use the shared qms_common library and store data in a SQLite file or PostgreSQL, the shared document folder and recovery snapshots](https://raw.githubusercontent.com/wiki/tjd10684-bit/Open-ERP-DEV/images/open-erp-system-overview.svg)

- **People and devices:** office PCs and inspection stations run the desktop app. Gauges, the
  Mitutoyo software, label printers and scanners stay connected to each station. The optional Edgar
  assistant talks to its own Agent API, on the same PC, and should be used with training databases only.
- **Desktop app:** the shell provides the sidebar and ribbon, sign-in and permissions, the To Do
  window, unsaved-draft recovery, backups, the guided tour and update checks. Measurement-device
  modules run as separate helper programs.
- **Data access:** by default each module's own code reads and writes the database. With
  `OPEN_ERP_API=1`, screens send requests to the Open ERP API, which applies the same module rules.
- **Shared code and storage:** the `qms_common` library opens connections, takes write locks, sets
  up tables, finds the document folder and makes recovery snapshots. Records live in a SQLite file
  today, with PostgreSQL planned for multi-user use.

## How the modules share data

![The job pipeline runs Part Builder, Quote Builder, PO Builder, Job Builder, Quality Builder, then Invoice Builder. Contact Registry, Employee Registry, Tooling Library, Material Certificates and Metrology Library supply reference data. Master Schedule, Crystal Ball, Material Planner and Finance read pipeline records, and Expense Tracker feeds Finance.](https://raw.githubusercontent.com/wiki/tjd10684-bit/Open-ERP-DEV/images/open-erp-module-data-flow.svg)

Each step of the job pipeline builds on the one before it. Shared reference records feed the
pipeline, and the planning, reporting and money modules are built from its records. Every link goes
through the shared database, or through the API in API mode.

## API progress by module

In API mode, **9 modules** use the API for their core work, **2** use it partly, and **7** don't use
it yet. In the default mode, all 18 still use the database directly.

| Module | Group | API mode | Still handled on the PC |
| --- | --- | --- | --- |
| Part Builder | Job Pipeline | ✓ On the API | Drawings and documents, Tooling Churn profiles |
| Quote Builder | Job Pipeline | ✓ On the API | PDFs, follow-up notes, Quote History chart, margin limits |
| PO Builder | Job Pipeline | ✓ On the API | Customer documents and PO folders |
| Job Builder | Job Pipeline | ✓ On the API | Stock controls, printing, document folders, inspection sync |
| Quality Builder | Job Pipeline | ◐ Partly | Inspection workbooks, plans, drawings and reports |
| Invoice Builder | Job Pipeline | ✓ On the API | Traveler scans, invoice PDFs and labels, document gathering |
| Master Schedule | Planning & Reports | ◐ Mostly | Stock counts, blanket travelers and closeout, documents, follow-up notes |
| Crystal Ball | Planning & Reports | Not yet | Everything |
| Material Planner | Planning & Reports | Not yet | Everything |
| Employee Registry | Business Operations | ✓ On the API | Employee documents |
| Time Tracker | Business Operations | ✓ On the API | The own-time-only rule is enforced by the screen |
| Contact Registry | Business Operations | ✓ On the API | Contact document folders |
| Sales | Business Operations | Not yet | Everything |
| Expense Tracker | Business Operations | Not yet | Everything |
| Finance | Business Operations | Not yet | Everything |
| Metrology Library | Quality & Tooling | Not yet | Everything (Quality Builder reads its gauge lookups through the API) |
| Material Certificates | Quality & Tooling | ✓ On the API | Opening certificate PDFs, printing labels |
| Tooling Library | Quality & Tooling | Not yet | Everything |

## Toward multi-user

**Planned shop-server setup**

- The Open ERP API runs as a service on the shop server, next to PostgreSQL. PostgreSQL listens
  only on the server itself.
- Shop PCs and stations reach the API over the shop network. Approved phones and laptops away from
  the shop connect over Tailscale.
- Gauges, printers, scanners and the Mitutoyo software stay on each station, which sends its results
  to the API.
- Still needed first: per-user logins and permissions in the API (for example, employee pay details
  and the own-time-only rule), encrypted connections, PostgreSQL-ready tables for the remaining
  modules, and moving Edgar's Agent API onto the main API.

**How the API is protected today (one PC)**

- It listens only on `127.0.0.1`, so other computers can't reach it.
- Every request needs a random token that changes each time Open ERP starts.
- Requests addressed to any other host name are refused, and the interactive API documentation
  page is turned off.

## More detail

- [Application API design (ADR 0025)](https://github.com/tjd10684-bit/Open-ERP-DEV/blob/main/docs/adr/0025-application-api-for-every-client.md)
- [API pilot coverage and endpoints](https://github.com/tjd10684-bit/Open-ERP-DEV/tree/main/packages/erp-api)
- [PostgreSQL server setup draft](https://github.com/tjd10684-bit/Open-ERP-DEV/blob/main/docs/postgresql-server.md)
- [Shop server hardware guide](https://github.com/tjd10684-bit/Open-ERP-DEV/blob/main/docs/shop-server-hardware.md)
- [Roadmap](Roadmap)
