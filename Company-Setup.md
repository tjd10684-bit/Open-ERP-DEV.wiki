# Company Setup

Use this guide to start your own business database and personalize its reports. For installation
and the fictional example shop, start with [Getting Started](Getting-Started).

## 1. Create your business database

1. In the startup database window, choose **Create Database...**.
2. Choose a folder you can write to and a recognizable filename, such as `Shop.sqlite3`.
   This is the location of your business records; it is not the program's installation folder.
3. Open the new database. Use **Database > Current Database...** to check which file you are using.

If you already have a business database, choose **Browse...** instead. Creating another file starts
a separate set of records; it does not connect to or merge your existing business.

Keep the example database for practice. Changing its Company Profile does not remove its example
customers, orders or other records.

## 2. Choose the document folder

1. Open **Database > Document Folder...**.
2. If it is not set up, enter or browse to the folder where you want the business's documents.
3. Choose **Set Up Document Folder** and confirm the location.
4. Use **Open Folder** to see it in File Explorer.

The document folder holds ordinary files such as drawings, certificates, inspection workbooks and
generated reports. It is separate from the database file and needs its own backup.

If the database already has a document folder but this computer cannot find it, choose **Locate...**
and select the existing folder rather than creating a second, empty one.

See [Files and Folders](Files-and-Folders) for the layout and how to find each location.

## 3. Set your business details

Open **Database > Company Profile...** and fill in:

- **Company Name**
- **Mailing Address** (multiple lines are supported)
- **Main Phone**
- **Email**

Click **Save**. These details belong to the selected database and appear on its report letterhead.
A new database has no company letterhead until you fill it in. Other databases keep their own
profiles.

## 4. Set your logo

1. In **Database > Company Profile...**, use **Choose...** in the **Logo** row.
2. Select a PNG or JPEG image, up to 5 MB.
3. Check the preview and click **Save**.

Open ERP imports the image into the database; it does not depend on the original image's file path.
Keep your original artwork separately for future editing. **Clear**, then **Save**, removes the logo.
**Cancel** leaves the saved profile unchanged.

The logo appears on quotes, invoices, packing slips, job travelers, inspection reports and packing
labels. It is not a label-only setting.

### Logo considerations

- **Use a clean original.** Avoid screenshots and small web thumbnails. Roughly 300 pixels per
  printed inch is a useful target: artwork printed 2 inches wide should be about 600 pixels wide
  after cropping. Enlarging a blurry image does not restore detail.
- **Crop unnecessary outer margins.** White and transparent borders count toward the image's size.
  Reports fit the whole image proportionally into a fixed area, so excess space makes the actual
  logo look small. More pixels alone will not make it print larger.
- **Consider its shape.** A wide wordmark and a tall emblem use the available space differently.
  Open ERP preserves proportions rather than stretching the image.
- **PNG is useful for transparency and sharp lettering.** JPEG has no transparency. Renaming a
  `.jpg` file to `.png` does not remove its background. Export SVG or PDF artwork to PNG/JPEG first.
- **Packing labels trim outer white/transparent margins when rendering.** Other reports do not.
  This does not change the stored artwork or the label's 62 x 62 mm size.
- **Test the actual printer.** A full-color PDF is not a promise of full-color output. The Brother
  QL-800 with DK-2251 media prints black and red, not arbitrary colors. See
  [Hardware and Accessories](Hardware-and-Accessories#label-printer-brother-ql-800).

The dialog preview is proportional on a white background, not an exact preview of every report.
Right-click the Logo area for **Help: Company Logo**.

## 5. Choose report colors

In **Database > Company Profile...**, use **Company Color > Choose...**.

- The color controls accent bars and colored table headers on quotes, travelers, invoices,
  packing slips, signature pages and inspection reports.
- Header lettering automatically becomes black or white for contrast.
- The **Sample Report Header** bar updates immediately so you can compare it with your logo.
- Your logo's original colors and neutral gray shading do not change.
- Inspection Pass/Fail/Skip/Incomplete/Pending colors stay fixed.

Click **Save**, then generate a fresh report. Company Color is a database setting; it is separate
from **View > Dark Mode**, which changes the application interface.

### Report examples

These are cropped images of actual Open ERP invoice PDFs generated with fictional business and
customer data. They show the same report with two Company Color choices; the logo stays unchanged.

**Default red (`#D71920`):**

![Example invoice with red accent bar and white text on red table headers](https://raw.githubusercontent.com/wiki/tjd10684-bit/Open-ERP-DEV/images/company-report-red.png)

**Light gold (`#FFD966`), showing automatic black header lettering:**

![The same fictional invoice with a gold accent bar and black text on gold table headers](https://raw.githubusercontent.com/wiki/tjd10684-bit/Open-ERP-DEV/images/company-report-gold.png)

These are static examples, not live controls. Use the in-app sample header to try your own color.
Screens and printers may reproduce colors differently.

### Packing-label color or monochrome

The separate **Packing labels** setting offers:

| Mode | Output |
| --- | --- |
| **Color** | Company Color for the customer heading, black detail text/grid and the original logo colors |
| **Monochrome** | Black text/grid and a grayscale logo |

This setting applies to packing-label PDFs and PNGs, including their Downloads copies.
It does **not** make the other reports monochrome or change the stored logo.

**Our label printer is not a full-color printer.** The **Brother QL-800** uses thermal media, and
its printed colors depend on the compatible roll installed. We use **DK-2251 black/red-on-white
thermal paper**, so our labels print **black and red on a white background**. Open ERP's **Color**
setting cannot add colors that the printer and media do not support; other image colors may be
converted or lost. See the [printer color settings](Hardware-and-Accessories#color) for matching
P-touch Editor to the roll.

| Color packing label | Monochrome packing label |
| --- | --- |
| ![Fictional packing label with a red customer heading and a red and black logo](https://raw.githubusercontent.com/wiki/tjd10684-bit/Open-ERP-DEV/images/packing-label-color.png) | ![The same fictional packing label with black text and a grayscale logo](https://raw.githubusercontent.com/wiki/tjd10684-bit/Open-ERP-DEV/images/packing-label-monochrome.png) |

Choose a color visible on white for label headings. A pale color that works behind black table
header text may be difficult to read as colored text on a white label.

## 6. Check a sample and protect your work

1. Save the Company Profile.
2. Regenerate a representative report and packing label.
3. Print samples and check size, sharpness, color and margins before producing a batch.
4. Set up [Backups and Google Drive](Backups-and-Google-Drive), including a separate backup of the
   document folder.

**Existing PDFs and PNGs do not change when you edit the profile.** Generate them again to use the
new name, logo or colors.
