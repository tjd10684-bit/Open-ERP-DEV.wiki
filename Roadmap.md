# Roadmap

This page shows the direction of Open ERP. It is not a release schedule: items are listed without
promised dates, and plans may change as testing and feedback come in.

Most updates are driven by feedback from people testing Open ERP or by friction points we encounter
while using it in our own shop. Those practical fixes and workflow improvements shape priorities
alongside the longer-term plans below.

| Status | Meaning |
| --- | --- |
| **Available for testing** | Available in a published Open ERP or companion release and needs real-world feedback |
| **In development** | In the source tree, but not included in a published tester release |
| **Planned** | Expected work whose broad direction has been agreed |
| **Exploring** | An idea being evaluated; it may change substantially or not be built |

Released changes are described in the
[release notes](https://github.com/tjd10684-bit/Open-ERP-Downloads/releases). Questions and
suggestions can be raised in [Open-ERP-DEV issues](https://github.com/tjd10684-bit/Open-ERP-DEV/issues).

## Available for testing

### Recent desktop releases

- **[0.2.23](https://github.com/tjd10684-bit/Open-ERP-Downloads/releases/tag/v0.2.23), current Windows
  tester release:** Finance added a general ledger, cash-basis reports, accounts payable, opening
  balances and month close. Blanket closeouts now create a linked job and traveler with the
  invoice. The release also adds warnings for out-of-date and in-use SQLite copies, but
  [still requires one computer at a time](Getting-Started#one-computer-at-a-time). Start with an
  example or training database to try the new Finance workflows.
- **[0.2.22](https://github.com/tjd10684-bit/Open-ERP-Downloads/releases/tag/v0.2.22):** Crystal Ball
  Pricing compares historical selling prices, saved build costs and proposed margins without
  changing quotes or orders. Quote Builder shows tier margins with shop-wide color thresholds.
- **[0.2.21](https://github.com/tjd10684-bit/Open-ERP-Downloads/releases/tag/v0.2.21):** Master
  Schedule added closeout invoices for unreleased blanket quantities and a click-to-select
  **Finish through...** action on the Shop Board.

### Assemblies

Assemblies were introduced in Open ERP 0.2.16:

- Part Builder can include saved parts as Sub Components, with a quantity per assembly.
- Quote Builder compares assembly pricing methods and shows a cost breakdown.
- Job Builder can create jobs for manufactured components and track purchased components.
- Component jobs have their own travelers, scanning and Shop Board cards.
- Master Schedule shows assemblies with their component jobs.

Component jobs do not add invoices, revenue or customer-order progress.

### Quality Builder visual and two-gauge checks

Quality Builder supports visual Accept/Reject checks and two-gauge height/indicator measurements, with
calibration evidence for both instruments. The software workflow is released; physical two-gauge
hardware operation still needs further checking.

### Measurement modules

The experimental Mitutoyo U-WAVE module can request readings during inspection. Further testing is
needed with more hardware, including in-app module updates and wireless connection behavior. See
[Measurement Modules](Measurement-Modules).

### Optional assistant integration

[Open ERP 0.2.20](https://github.com/tjd10684-bit/Open-ERP-Downloads/releases/tag/v0.2.20) added an
opt-in **Agent API**. A separately installed assistant such as
[Edgar](https://github.com/tjd10684-bit/Agent-Edgar) can answer questions from a training database,
open modules and saved records, and propose build-step edits for review in Part Builder. Adding
open PO lines to a weekly Material Planner plan saves after approval in the assistant's chat.
Edgar's VS Code extension and desktop chat prototype are available from its source repository, not
the ERP installer. The [Agent SDK](https://github.com/tjd10684-bit/Open-ERP-Agent-SDK) documents
the pairing protocol and provides a Python client for developers.

The Agent API is off by default and checks the signed-in employee's module permissions. Use it only
with a disposable training database, not live shop data: Open ERP cannot verify that the database
you select is a training copy. A paired assistant may send returned data to its selected AI model.
This is not the application API being developed for multi-user access.

## In development

### Simultaneous multi-user database support

Allow several computers to work in the same company database at the same time using PostgreSQL, while
keeping SQLite available for single-user installations.

**0.3.0 development milestone (not released to testers):** The opt-in application API pilot in
the source tree covers core workflows in Part Builder, Quote Builder, PO Builder, Job Builder,
Invoice Builder, Contact Registry, Employee Registry, Time Tracker and Material Certificates, most
of Master Schedule including the Shop Board, and part of Quality Builder. It is off by default.
The released Windows app continues to use SQLite. See
[Architecture and API Progress](Architecture-and-API-Progress) for diagrams and a module-by-module list.

Selected API workflows and PO backup and restore have been tested with disposable PostgreSQL
databases. That does not make the server ready for live use. Some workflows still access the
database directly or handle documents locally. Server-side user permissions, simultaneous-edit
testing, and deployment and recovery validation are still needed.

In the planned server setup, desktop and future phone clients will connect to the Open ERP API,
not directly to PostgreSQL. See the
[API architecture](https://github.com/tjd10684-bit/Open-ERP-DEV/blob/main/docs/adr/0025-application-api-for-every-client.md),
[pilot coverage](https://github.com/tjd10684-bit/Open-ERP-DEV/tree/main/packages/erp-api) and
[server setup draft](https://github.com/tjd10684-bit/Open-ERP-DEV/blob/main/docs/postgresql-server.md).

## Planned

### Wired Mitutoyo measurement module

Plan to add a measurement module for wired Mitutoyo instruments, complementing the experimental
U-WAVE wireless module. The supported instrument models and connection method have not yet been
selected; compatibility and hardware will need testing.

### Open ERP on Linux, with a Linux installer

Open ERP is written in Python with Tkinter screens, and much of its code already allows for Linux,
but it has not yet been run or tested there. The shop server may also be used as a shop-floor Open
ERP terminal, so we plan to test Open ERP on it once the hardware is in place.

Work we expect before Linux is supported:

- Open PDFs and folders with the desktop's default applications.
- Offer Linux updates in the update check, instead of the Windows installer.
- Start the optional assistant from Open ERP on Linux.
- Publish a Linux installer with checksums and the matching source archive, like the Windows
  releases. The package format has not been chosen.

Expected limitations:

- Google Drive for desktop is not available on Linux. Linux computers would use the PostgreSQL
  server and a local or network document folder, not a Drive-synced database file.
- The U-WAVE measurement module relies on Mitutoyo's Windows software, so it is expected to remain
  Windows-only.

### A local AI model on the shop server

The [assistant integration](#optional-assistant-integration) works with a separately installed
assistant such as Edgar, which can already use an OpenAI-compatible model server such as Ollama. We
plan to run its language model on a GPU in the same Linux server as PostgreSQL, so questions and
business information stay on our own hardware.

The current direction is:

- Use an existing open-weight language model; we will not train one from scratch.
- Get live facts from Open ERP rather than relying on the model's memory.
- Use it with live shop data only after the PostgreSQL server is in place and the Agent API has
  been reviewed for live data. Today it is limited to training databases.
- Keep Open ERP's own permission and safety checks in charge, show proposed changes for approval,
  and never give the assistant unrestricted database access.
- Later uses could include reading drawings, PDFs and images, and answering spoken questions.

A separate monitoring service would watch the server's cooling. If cooling fails, the assistant
would go offline with a notice to users and stop taking new work, and we would be alerted. Open ERP
would stay available while temperatures remain safe, and the server would shut down cleanly if they
keep rising.

No model has been chosen.

### A shop-wide default for assembly pricing

Allow a shop to choose its normal assembly pricing method. Today, the method is selected for each part.

### A permanent project name

Choose a new project name before a wider public release, while preserving upgrades for existing
installations.

## Exploring

### Guided practice with a shop mascot

An optional in-app guide could walk new users through a complete job using made-up example records:
part, quote, customer order, scheduling, traveler, production, inspection, invoice and document
gathering.

The guide could highlight the relevant controls, advance when a task is completed, and offer Back,
Skip, Explain and End. Its information would come from reviewed help content. Any mascot would be an
original character; its design has not been chosen.

### Shop-floor terminal with the assistant

A shared shop-floor computer where employees sign in with their own employee number, ask the
assistant questions such as a part's cut length, send messages to coworkers and request changes.

- A new Agent Terminal role would show the same screens as Shop Floor. The assistant could read
  production details such as routing and cut lengths for these employees, but not prices, costs,
  billing, pay or contact details.
- The assistant would not save changes from the terminal. It would file a change request that the
  appropriate supervisor approves or rejects in Open ERP on their own computer, and the requester
  would be told the result.
- Messages sent through the assistant would be marked as sent on the employee's behalf.
- When the session times out or the employee signs out, the assistant would close and its chat
  would be cleared for the next person.

This depends on the PostgreSQL server and Linux support. Who approves which changes, and whether
terminal sign-in needs a PIN, are still open questions. The proposed design is recorded in
[ADR 0024](https://github.com/tjd10684-bit/Open-ERP-DEV/blob/main/docs/adr/0024-agent-terminal-role.md).

### Phone scanning on the shop floor

Employees could use a phone to scan a job traveler and then a material tag, attaching the material
certificate at the saw step instead of after the job is finished. The current direction is a mobile
web page served by the Open ERP API, not an app-store app.

This depends on the PostgreSQL server and on per-user permissions in the API. See
[Mobile App Design Notes](Mobile-App-Design-Notes).

### Preparing invoice emails in the customer's order thread

An assistant could help find the email conversation for a customer's purchase order, attach the
saved invoice, and prepare a reply draft for review.

When several conversations could match, it should ask the user to choose. Sending would remain a
separate, explicit user action.

### Agreements and documents for customers and suppliers

Keep records such as non-disclosure agreements, quality agreements, terms and insurance certificates,
including signed and expiry dates, renewal reminders and optional warnings in related workflows.

Documents would remain ordinary files in the Open ERP document folder.

### Filling orders from shelf stock

Job Builder already shows whether Crystal Ball's shelf count covers an order line. A later option
could fill an order from stock without creating a production traveler.
