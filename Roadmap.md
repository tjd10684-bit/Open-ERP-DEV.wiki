# Roadmap

This page shows the direction of Open ERP. It is not a release schedule: items are listed without
promised dates, and plans may change as testing and feedback come in.

Most updates are driven by feedback from people testing Open ERP or by friction points we encounter
while using it in our own shop. Those practical fixes and workflow improvements shape priorities
alongside the longer-term plans below.

| Status | Meaning |
| --- | --- |
| **Available for testing** | Included in a published release and needs real-world feedback |
| **Planned** | Expected work whose broad direction has been agreed |
| **Exploring** | An idea being evaluated; it may change substantially or not be built |

Released changes are described in the
[release notes](https://github.com/tjd10684-bit/Open-ERP-Downloads/releases). Questions and
suggestions can be raised in [Open-ERP-DEV issues](https://github.com/tjd10684-bit/Open-ERP-DEV/issues).

## Available for testing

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

## Planned

### Wired Mitutoyo measurement module

Plan to add a measurement module for wired Mitutoyo instruments, complementing the experimental
U-WAVE wireless module. The supported instrument models and connection method have not yet been
selected; compatibility and hardware will need testing.

### Simultaneous multi-user database support

Allow several computers to work in the same company database at the same time using PostgreSQL, while
keeping SQLite available for single-user installations.

The proposed design has each Open ERP computer connect directly to a PostgreSQL server. Before this is
considered ready, it must handle simultaneous edits, transactions, database updates, user access and
reliable backups, and include an approachable server setup guide.

This is a pre-1.0 milestone. To test it in practice, we plan to build a small-scale server to host
PostgreSQL and connect multiple Open ERP computers to it. **We have not purchased the server hardware
yet.**

We will document the hardware we use for the implementation, together with the setup and testing
results. This is a plan for testing, not a tested server recommendation.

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

### Optional AI assistant

An optional assistant could answer questions about Open ERP and its records in plain language.

The current direction is:

- Use an existing language model rather than train one from scratch.
- Support a locally hosted model, so business information can remain on the shop's own hardware.
- Get live facts from Open ERP rather than relying on the model's memory.
- Follow the signed-in employee's module permissions, with safety checks enforced by Open ERP itself.
- Show proposed changes for approval; never use unrestricted database access.

No model or release has been chosen.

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
