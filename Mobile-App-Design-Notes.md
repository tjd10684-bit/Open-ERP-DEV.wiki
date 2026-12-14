# Mobile App Design Notes

> **Status: Exploring.** Nothing on this page has been built. These are design notes for a future
> phone workflow and may change substantially. Work will not start until the
> [Open ERP API](Roadmap#simultaneous-multi-user-database-support) is further along.

## Goal

Let shop-floor employees use a phone to scan Open ERP QR codes and look up or fill in records
without walking to a computer.

The first workflow is attaching a material certificate to a job at the **saw step**, when the
material is cut, rather than waiting until the job is finished:

1. Sign in on the phone.
2. Scan the job traveler's QR code to open the job.
3. Scan the material tag's QR code.
4. Review the supplier, heat/lot and material shown, then confirm.
5. The certificate is attached to the job, recording who scanned it and when.

## What already exists

- **Job travelers** print a QR code that identifies the traveler.
- **Material tags** print a QR code that identifies one material certificate record. See
  [Hardware and Accessories](Hardware-and-Accessories).
- **Quality Builder** can already attach a certificate by scanning a material tag with a handheld
  scanner at a computer. It rejects unknown tags and material marked Used / Finished.

The phone workflow should follow the same rules as Quality Builder, not introduce a separate one.

## Current direction

- **A mobile web page first, not an app-store app.** The shop has reliable Wi-Fi, so the phone can
  use a page served by the Open ERP API on the shop server and scan with the phone camera. This
  avoids app stores and separate Android and iOS builds. A native or cross-platform app (for example
  React Native or Flutter) could be reconsidered later if offline use or notifications are needed.
- **The phone talks to the API, never directly to the database or job files.** The API checks the
  tag, confirms the material is still available and records the scan. Inspection workbooks are
  updated through Quality Builder, not edited by the server.
- **Multi-user server installations only.** Phones need the shop server. Single-user installations
  keep their API reachable only from the same computer.
- **One certificate per job to start.** Jobs that use material from more than one certificate or
  heat do not have a standard workflow yet. The design should leave room to add one later.

## Permissions come first

Phone access requires **working per-user permissions in the API** before it is built. Each scan
must be tied to the signed-in employee, and the API must check what that employee is allowed to do,
not just record a name.

Questions to settle first:

- Who can attach a certificate to a job?
- Who can replace or remove a certificate that is already attached, for example after scanning the
  wrong tag?
- Who can mark material Used / Finished?
- Who manages employee sign-in and phone access?
- Should phones sign in with a username and password, or a shorter PIN?

## Open questions

- How should jobs that use several certificates or heats be handled?
- Should the phone show the attached certificate PDF, or only its details?
- Which other shop-floor scans would be worth adding later?

Suggestions can be raised in [Open-ERP-DEV issues](https://github.com/tjd10684-bit/Open-ERP-DEV/issues).
