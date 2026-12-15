# Getting Started

This page covers installing Open ERP, exploring the example shop and preparing to use your own
records. To run Open ERP from source, see the
[developer README](https://github.com/tjd10684-bit/Open-ERP-DEV#readme).

## Before you install

- Open ERP requires a 64-bit Windows PC.
- Python and administrator rights are not required.
- Open ERP is in pre-1.0 testing. Keep independent backups of important records and documents.

## Download and install

1. Open the
   [latest Open ERP release](https://github.com/tjd10684-bit/Open-ERP-Downloads/releases/latest).
2. Download `OpenERP-Setup-<version>.exe`. Optionally, download `SHA256SUMS.txt` as well.
3. Optionally, verify the installer in PowerShell and compare the result with `SHA256SUMS.txt`:

   ```powershell
   Get-FileHash .\OpenERP-Setup-<version>.exe -Algorithm SHA256
   ```

4. Run the installer.

The installer is not code-signed, so Windows SmartScreen may show an unknown-publisher warning. Only
download Open ERP from the official release page. If you choose to continue, select **More info**,
then **Run anyway**.

Open ERP installs for the current Windows user in `%LOCALAPPDATA%\Programs\Open ERP`.

## Explore the example shop

The first time Open ERP starts on a computer with no saved databases, it creates and selects an
example database:

`Documents\Open ERP Example\Example.sqlite3`

It contains a made-up shop, Example Precision Machining, with linked records you can change freely.
Choose **Example Database...** in the database window to reopen it or replace it with a fresh copy.
The example contains records only; it does not create supporting documents.

Help is built in:

- **Help > Guided Tour...** opens an offline, picture-based tour of the modules.
- **Help > User Guide...** opens the searchable user guide.
- Right-click help opens the guide at the relevant topic where available.

## Use your own records

In the database window:

- Choose **Create Database...** to start a new set of records.
- Choose **Browse...** to open an existing Open ERP database.

Do not create a new database unless you intend to start a separate set of records.

Open ERP also uses a document folder for drawings, certificates, inspection workbooks and other files.
If it cannot find the folder, use **Database > Document Folder... > Locate...**.

Follow [Company Setup](Company-Setup) to create your business database, set the document folder,
add a logo and choose report colors. [Files and Folders](Files-and-Folders) explains the layout
and where each type of file is saved.

## Backups and recovery

With automatic backups enabled, Open ERP creates a recovery snapshot hourly and when it closes.
Snapshots are saved beside the database in `<database-name>_backups`.

- **Database > Create Recovery Snapshot Now** creates one immediately.
- **Database > Backup Settings...** controls automatic backups, retention and optional extra copies.
- **Recover Database...** in the database window rebuilds a database from a backup or snapshot.

**Database snapshots do not include external documents.** Back up the document folder separately, and
keep at least one backup outside the folder used for daily work.

See [Backups and Google Drive](Backups-and-Google-Drive) for retention, extra copies, recovery checks
and official Google Drive for desktop setup links.

## One computer at a time

The released Open ERP installer uses a single-user SQLite database. Do not open the same database
from two computers at once, including through a cloud-synced folder.

When moving between computers, close Open ERP and let synchronization finish on both computers
before opening the database elsewhere. Open ERP 0.2.23 and later can warn that a synced copy is
out of date or in use, but those warnings depend on synchronization and do not prevent concurrent
access. If you see **Database Copy Is Out of Date**, wait for the newer copy and choose **Retry**,
or exit and check the sync status.

Simultaneous multi-user support is
[in development and not yet released](Roadmap#simultaneous-multi-user-database-support).

## Idle timeout

By default, Open ERP closes after 60 idle minutes. It saves unsaved work first, or keeps it as a draft
under **Database > Unsaved Drafts...**. Change the time under **Database > Session Timeout...**.

## Updates

Open ERP checks for a new release at most once a day. Choose **Help > Check for Updates...** to
check immediately.

Updates are never installed automatically: you choose whether to download and install them. Open ERP
verifies a downloaded installer against the release checksum before running it.

Before updating, read the release's update instructions. Some releases require every computer
using the database to be updated before anyone uses their new features.

**Upgrading to 0.2.23 on a shared or synced database:** Create a recovery snapshot, back up the
document folder and close Open ERP on every PC. Follow the
[0.2.23 release instructions](https://github.com/tjd10684-bit/Open-ERP-Downloads/releases/tag/v0.2.23)
to run the downloaded installer directly on each PC before reopening the database. Older versions
do not participate in the database copy checks.

## Optional label and tag files

The [label and tag support files](https://github.com/tjd10684-bit/Open-ERP-Downloads/blob/main/support-files/Open-ERP-Label-and-Tag-Support-Files.zip)
contain Brother P-touch Editor layouts and 3D-printable material tag models. They are not required to
install or use Open ERP. See [Hardware and Accessories](Hardware-and-Accessories) for label printer
settings, material tags and tag ties.
