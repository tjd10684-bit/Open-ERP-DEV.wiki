# Backups and Google Drive

These instructions cover Open ERP's local SQLite database. Future PostgreSQL server deployments
will need their own server-side backup plan; see the [Roadmap](Roadmap#simultaneous-multi-user-database-support).

## Why backups matter

A saved record is not a backup. A mistake, damaged database, failed drive, stolen computer or
unwanted synchronized change can affect the files you use every day.

Use both:

- **Recovery snapshots** to return to an earlier database state.
- **Independent copies** on another device and offsite, so a problem with one drive or computer
  does not take every copy.

The usual **3-2-1** goal is at least three copies, on two different media/devices, with one offsite.
A second folder on the same physical disk does not protect against that disk failing. A network
share is only truly offsite if it is in a separate location.

## What a recovery snapshot includes

Open ERP saves snapshots beside the database in `<database-name>_backups`.
For `Shop.sqlite3`, that is `Shop_backups`.

Each timestamped snapshot contains:

- A consistent SQLite copy of the database.
- Readable JSON exports of its supported module records, including the saved Company Profile.
- A `manifest.json` describing the exports.

**It does not contain your external documents.** Back up the entire document folder separately:
drawings, inspection workbooks/results, certificates, receipts, reports and any other supporting
files. Also account for files linked outside that folder.

See [Files and Folders](Files-and-Folders) to find both locations.

## Set up automatic backups

1. Open **Database > Backup Settings...**.
   If employee sign-in is enabled, this menu requires administrator permission.
2. Keep **Automatically back up this database (hourly, on close, and before big changes)**
   enabled.
3. Review the **Keep backups** settings.
4. Under **Extra copies (3-2-1 backup)**, optionally choose:
   - **Second drive:** a folder on a different drive from the database. Use a genuinely separate
     device, not just another partition of the same disk.
   - **Offsite:** enable the checkbox and select an accepted network/cloud destination.
5. Click **Save**.
6. Choose **Database > Create Recovery Snapshot Now**, then **Database > Open Backup Folder**.
   Check that the new snapshot and any configured extra copies exist.

Automatic backups are enabled by default. Hourly snapshots run while Open ERP is open, and another
is made on a normal close; this is not a Windows backup service running while the app is closed.
Let the shutdown backup finish rather than ending the process in Task Manager.

### Default retention

| Age/tier | Default |
| --- | --- |
| Recent snapshots | Keep every snapshot from the last 48 hours |
| Older snapshots within the last 14 days | Keep one per day |
| Older snapshots within the last 8 weeks | Keep one per week |
| Beyond those tiers | Keep one per month indefinitely |

These are age windows measured from now, not durations added together. Older timestamped snapshots
outside the selected tiers are pruned after new backups. The same retention rules apply to the
configured extra-copy folders. Manually named snapshot folders are retained.

Use a dedicated backup folder for each database at each destination. Do not mix unrelated files
into it. **Clean Up Now** saves the displayed policy and immediately prunes the local and configured
extra-copy folders; review the settings before using it.

### Check the extra copies

Settings are stored in the database, but the chosen destinations must be reachable from the
computer currently running Open ERP. An unavailable extra-copy destination does not prevent the
local snapshot; the next snapshot tries the destination again. A successful local snapshot is
not proof that an offsite copy reached the cloud.

The Offsite selector rejects paths Windows reports as local drives. Some locally mirrored or
cloud-synced folders can therefore be rejected even though another application syncs them.
You can have Google Drive sync the local snapshot folder directly instead, as described below.
Do not assume that a folder is remote or safely backed up just because of its name.

## Google Drive for desktop

Google Drive is optional. Open ERP does not sign in to Google or upload files itself: Google's
desktop application synchronizes folders you select.

### Official setup guides

- [Install and sign in to Google Drive for desktop](https://support.google.com/drive/answer/10838124?hl=en)
- [Stream or mirror files](https://support.google.com/drive/answer/13401938?hl=en)
- [Advanced setup and offline access](https://support.google.com/drive/answer/16631477?hl=en)

Google may change the screens and labels. Follow its current instructions, and check with your
administrator before uploading business documents to a managed account.

### A straightforward backup arrangement

Keep the working database on a local disk and synchronize its **completed recovery snapshots**
rather than relying on synchronization of the live SQLite file.

1. Install Drive for desktop from Google's official guide and sign in to the intended account.
2. In Open ERP, create a recovery snapshot and use **Database > Open Backup Folder** to find
   the actual `<database-name>_backups` folder.
3. In Drive for desktop's preferences, add that folder from your computer for synchronization
   with Google Drive. Add the business's **document folder** separately.
   Choose the individual folders, not their parent if that would also include the live database.
4. Let synchronization finish. Check Drive's sync status and errors, then verify that a new
   snapshot and representative documents are visible in Drive on the web.
5. Keep another independent backup, preferably one that is disconnected between backups, and
   periodically test recovery.

With this arrangement, Open ERP writes snapshots locally and Google Drive handles their cloud
copy. You do not have to enter the same local folder in Open ERP's **Offsite** field.
Use completed, fully synchronized snapshots for recovery, not a folder that is still being written
or uploaded.

### Mirroring, streaming and limitations

- **Mirroring** keeps a full local copy. Folders added from your computer use mirroring.
- **Streaming** normally keeps files in the cloud and uses a local cache. Mark documents needed
  without an internet connection **Available offline**; on Windows, Drive for desktop still needs
  to be running and signed in for streamed files.
- Google Drive must finish uploading before a cloud copy can protect you from losing the computer.
  Monitor quota, connection and sync errors.
- Synchronization propagates changes and deletions. Retention cleanup in a synced snapshot folder
  also syncs, so this is not an immutable archive or a replacement for independent backups.
- Do not use a synced SQLite file from two computers at once. If switching computers, close Open
  ERP and wait for synchronization to finish on both computers before opening it elsewhere.
  The [database copy warnings](Getting-Started#one-computer-at-a-time) in 0.2.23 and later are
  an additional check, not a way to share a live database.

## Test recovery before you need it

1. Close your normal working database.
2. At the startup database window, choose **Recover Database...**.
3. Choose an intact SQLite backup when available (the preferred route), or JSON exports from one
   complete snapshot if the SQLite copy is unusable.
4. Restore to a **new filename**. Keep the original database and backup untouched.
5. Check the restored records and Company Profile. If needed, use
   **Database > Document Folder... > Locate...** to reconnect the restored document folder.
6. Open sample drawings, inspection workbooks and certificates as well as checking database
   records. A successful database restore alone does not prove that the documents are safe.

For a recovery drill, use a copy of the document folder too, so testing does not change the files
used by your working business. Only switch real work to a recovered database after verifying it.
