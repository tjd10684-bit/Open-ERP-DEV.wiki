# Files and Folders

Open ERP keeps your records and documents separate from the installed program. These instructions
describe the local SQLite workflow; the [PostgreSQL server plan](Roadmap#simultaneous-multi-user-database-support)
is separate.

## Where things are saved

| Item | Location | How to find it |
| --- | --- | --- |
| Installed program | `%LOCALAPPDATA%\Programs\Open ERP` for the standard Windows installer | This is application code, not your business data |
| Business database | The `.sqlite3` file you chose when creating or opening the database | **Database > Current Database...** |
| Documents | The folder chosen for this database; it does not have to be beside the database | **Database > Document Folder...** shows its resolved location; **Database > Open Document Folder** opens it |
| Local recovery snapshots | `<database-name>_backups` beside the database, without the database extension | **Database > Open Backup Folder** |
| Computer/user preferences | `%APPDATA%\Open ERP` | Paste that path into File Explorer's address bar |
| Example database | `Open ERP Example\Example.sqlite3` under your Windows Documents folder | **Example Database...** in the startup database window |
| Convenience copies of generated output | Category-specific folders in your Windows Downloads folder | Follow the Downloads link shown after generating a document |

`%APPDATA%` and `%LOCALAPPDATA%` are Windows shortcuts for the current user's application-data
folders, not names to create manually. Documents and Downloads may be redirected by Windows or
your organization's settings.

The preferences folder includes the recent database list (`databases.json`) and the local document
folder lookup (`document_roots.json`). It is not a substitute for backing up your business database.

Open ERP 0.2.23 and later can also write `Shop.open-erp-stamp.json` and
`Shop.open-erp-in-use.json` beside `Shop.sqlite3`. If you sync a working database between PCs,
leave these companion files beside it and let them sync. They help warn about a stale or open
copy; they are not backups or a network lock.

## A simple arrangement

You choose the locations. For example, a folder under your Windows Documents folder could contain:

```text
Example ERP\
  Shop.sqlite3
  Shop_backups\
    <timestamp>\
      Shop.sqlite3
      manifest.json
      suite.json
      company_profile.json
      <other module JSON exports>
  Open ERP Documents\
    <document folders shown below>
```

This is an illustration, not a mandatory location or an automatically created business folder.
The Document Folder dialog initially suggests `Open ERP Documents` at the root of the database's
drive, for example `C:\Open ERP Documents`; you can choose a different writable location.

Keep data outside the program installation folder. Store at least one backup somewhere other than
the drive used for daily work.

## Inside the document folder

The standard layout is:

```text
Open ERP Documents\
  100 CUSTOMERS\
    <CODE - Customer Name>\
      PARTS\
        <part number>\
          REV <revision>\
            DRAWINGS\
            PROGRAMS\
            INSPECTION PLAN\
            JOBS\
              PO <number> - <due date> - QTY <quantity>\
      ORDERS\
        <year>\
          PO <number>\
      QUOTES\
        <year>\
      INVOICES\
        <year>\
  200 MATERIAL CERTS\
    <year>\
  300 FINANCE\
    RECEIPTS\<year>\
    PAYMENTS\<year>\
    REPORTS\<year>\
  400 PRODUCTION\
    MATERIAL PLANS\
    TOOL BUILD SHEETS\
  800 TEMPLATES\
  900 INBOX\
```

- The initial setup creates `100 CUSTOMERS`, `200 MATERIAL CERTS`, `300 FINANCE`,
  `800 TEMPLATES` and `900 INBOX`. Record folders, year folders and `400 PRODUCTION` are created
  as their workflows need them, so a new folder will not contain this entire tree.
- A customer needs a **Customer Code** before its folder can be created. Example:
  `NWR - Northwind Robotics` (fictional).
- A part without a revision uses `NO REV`. Blanket releases have their own subfolders under
  the blanket order.
- Current managed Quality Builder plans, ballooned drawings and inspection workbooks can sit
  directly in the part's revision folder to keep paths shorter. Older nested layouts remain
  supported. Do not move files just to make them match this outline.
- Combined document packets use a `DOCUMENT PACKETS` subfolder at the applicable record location.
- `900 INBOX` is a staging area for unassigned files. Use **Database > Document Inbox...** to file
  them against the right record.

Many completed reports and labels have a retained ERP copy and a convenient Downloads copy.
There are exceptions: stock labels and temporary blanket travelers are Downloads-only, and some
exports ask where to save. Keep important files saved outside the document folder in your backup
plan too.

## Files remain ordinary files

Drawings, PDFs, workbooks, certificates and other documents can be opened and backed up in File
Explorer without Open ERP. Use a record's **Documents...** or **Open Folder** action to get to the
right folder instead of guessing its path.

Open ERP stores links to files, not all of their contents inside the database. Managed links are
relative to the document folder so they can work with different drive letters on different
computers. Files linked outside that folder may still depend on their original absolute path.

The hidden `.open-erp-root` file identifies the document folder, and `.open-erp-id` files identify
record folders. Preserve these files when copying or backing up the tree; do not delete them as
clutter. Avoid manually rearranging folders while the app or another document editor is using them.

## Moving or restoring to another computer

1. Close Open ERP and finish saving external documents.
2. Copy or restore both the database and the complete document folder, including hidden markers.
   Keep the original and a backup until you have verified the new location.
3. Open the intended database with **Browse...** in the startup database window.
4. If the documents are not found, use **Database > Document Folder... > Locate...** and select
   the existing document root, not an individual customer's folder.
5. Check a few records and open their linked drawings, workbooks and certificates.

**The local SQLite database is one computer at a time.** Cloud synchronization is not simultaneous
multi-user access. Close the app and allow synchronization to finish before changing computers.

For protection and recovery, see [Backups and Google Drive](Backups-and-Google-Drive).
