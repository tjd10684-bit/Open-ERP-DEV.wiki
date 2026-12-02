# Hardware and Accessories

Open ERP runs on an ordinary 64-bit Windows PC and needs no special hardware. Reports, travelers and
invoices are PDF files that print on any printer.

The table below lists the accessories we use in our shop. The sections explain their setup and
identify untested alternatives separately. We are not affiliated with these manufacturers or
sellers; links are provided only to identify the products.

| Accessory | What we use | Used for |
| --- | --- | --- |
| Label printer | [Brother QL-800](https://www.brother-usa.com/products/ql800) | Material labels, packing labels and stock labels |
| Label roll | [Brother DK-2251](https://www.brother-usa.com/products/dk2251), 62 mm continuous, black and red on white | All Open ERP labels |
| Material tags | 3D-printed tags from the support files, sized to fit a material label | Tagging bar stock and other material |
| Tag ties | [McMaster-Carr 2010T14](https://www.mcmaster.com/2010T14/), 7-1/2 in galvanized steel wire | Tying material tags to material |
| Barcode scanner | [Tera D5100Y](https://tera-digital.com/products/2d-usb-barcode-scanner-d5100y) 2D USB wired scanner | Travelers, material labels and tool asset tags |
| Foot pedal | [3-key USB programmable foot pedal](https://www.amazon.com/dp/B0BRZ9W3JQ) | Hands-free Remeasure, Capture and Next Part during inspection |
| Measurement devices | Mitutoyo U-WAVE | See [Measurement Modules](Measurement-Modules) |

## Label printer: Brother QL-800

Open ERP creates label images; it does not send them to the printer. Print them from Brother's
**P-touch Editor**.

| Label | Where to create it | Size |
| --- | --- | --- |
| Material label | Material Certificates: select a saved certificate, then **Material Label...** | 62 x 88 mm |
| Packing labels, one per invoice line | Invoice Builder: **Packing Labels...** | 62 x 62 mm |
| Stock label | Crystal Ball, Projections table: right-click a part, then **Print Stock Label...** | 62 x 25 mm |

Each label is saved as a PNG image. You can also find it in your Windows **Downloads** folder under
**Open ERP - Material Labels**, **Open ERP - Packing Slips** or **Open ERP - Stock Labels**.

### Printing a label

1. Load a **DK-2251** 62 mm continuous roll.
2. In P-touch Editor, import the **PNG image**, not the PDF.
3. Set the image to the size in the table above, with a matching label length, or use a
   [ready-made layout](#ready-made-p-touch-layouts).
4. Print at **Actual Size / 100%**, not Fit to Page.
5. Print and scan one test label before printing a batch.

### Color

The QL-800 uses direct thermal printing, not ink cartridges. The available printed colors depend
on the compatible label roll installed. We use **DK-2251 black/red-on-white thermal paper**, which
produces **black and red on a white background**, not full-color output.

In **Database > Company Profile**, **Packing labels** can be set to:

- **Color:** headings use the company color. Colors other than red may be converted or lost.
- **Monochrome:** black text and a grayscale logo.

These options change the generated artwork, not the printer's media capabilities. With DK-2251
loaded, keep the **Black/Red** media setting in P-touch Editor/the printer driver even when the
artwork is monochrome, as described in
[Brother's two-color printing instructions](https://support.brother.com/g/b/faqend.aspx?c=us&lang=en&prod=lpql800eus&faqid=faqp00100320_000).
Print a test label after changing the roll or print settings.

### Ready-made P-touch layouts

The optional
[label and tag support files](https://github.com/tjd10684-bit/Open-ERP-Downloads/blob/main/support-files/Open-ERP-Label-and-Tag-Support-Files.zip)
contain P-touch Editor layouts for the QL-800 and 62 mm continuous tape:

- `OPENERP=PACKING.lbx` for packing labels
- `OPENERP=MATERIAL.lbx` for material labels

Open the matching layout in P-touch Editor and place the generated PNG on it before printing. The
same zip contains the [3D-printable material tags](#material-tags-and-tag-ties). The support files are
not required to use Open ERP.

## Full-color alternative: Brother VC-500W

If you need full-color labels, the
[Brother VC-500W](https://www.brother-usa.com/p/desktop-label-printers/VC500W) is an option to
consider. It uses ZINK paper to produce full-color output without ink cartridges and works with
P-touch Editor. It takes CZ-series rolls, not the DK rolls used by our QL-800.

**We have not tested this printer with Open ERP.** Its maximum roll width is **50 mm**, using
the [CZ-1005 roll](https://www.brother-usa.com/p/label-printer-rolls/CZ1005), while Open ERP's
current material, packing and stock label outputs are **62 mm wide**.

Users must **resize or rework the exported label images/layouts to fit the narrower media**.
For example, size an imported PNG to fit the chosen roll's printable area in P-touch Editor;
selecting a different printer does not resize Open ERP's generated files. The supplied 62 mm
QL-800 layouts are not ready-to-use VC-500W layouts.

Preserve the artwork's proportions and check text size, margins and barcode/QR readability.
Print and scan a sample before producing a batch: shrinking a label also shrinks its lettering
and codes. This is an alternative to evaluate, not a tested drop-in replacement for our setup.

## Material tags and tag ties

The [support files](https://github.com/tjd10684-bit/Open-ERP-Downloads/blob/main/support-files/Open-ERP-Label-and-Tag-Support-Files.zip)
include models for 3D-printing material tags, in STEP format. The tags are sized so a 62 x 88 mm
material label fits with no trimming. Each tag is about 2.6 x 4.4 in (66 x 111 mm), with the tie
hole at one end:

- `TRADE SIZE 3 TAG.step`: one 1/4 in tie hole
- `TRADE SIZE 3 TAG DOUBLE HOLE.step`: two 1/4 in tie holes

The files are named after trade size 3 shipping tags, but the tags are larger than a standard #3 tag
(3-3/4 x 1-7/8 in) so that the label fits.

Open them in a CAD program or a slicer that accepts STEP files, or export them to STL for printing.

We tie the tags to bar stock and other material with
[McMaster-Carr 2010T14](https://www.mcmaster.com/2010T14/) tag ties: 7-1/2 in galvanized steel wire,
0.018 in diameter, sold in packs of 1,000. Wrap a tie through the tag's hole and twist it to secure
the tag.

## Barcode scanner: Tera D5100Y

Open ERP reads scans typed by a handheld scanner. It has no camera scanning. A suitable scanner:

- reads **QR codes** (travelers and material labels) and **Code 128** barcodes (stock labels);
- works as a **USB keyboard**, so it needs no driver;
- adds an **Enter** after each scan, so Open ERP looks up the code automatically.

Click in the scan field before scanning; Open ERP does not capture scans in the background.

| Scan | Where |
| --- | --- |
| Traveler QR code | Quality Builder > Job Info > **Scan Traveler**, or Invoice Builder > **Scan Traveler** |
| Material label QR code | Quality Builder > Job Info > **Scan Material Tag** |
| Tool asset tag | Metrology Library > **Find by Asset Tag** |

If a scanner does not add Enter, click **Use Traveler**, **Use Tag** or **Find & Edit** after
scanning. A stock label's barcode types the part number, without its revision, into whichever field
is selected.

## Foot pedal: 3-key USB programmable pedal

A programmable foot pedal sends keyboard shortcuts, so your hands can stay on the part and gauge during
inspection. Program each pedal with the pedal's own setup software. We use this layout:

| Pedal | Sends | Action in Quality Builder |
| --- | --- | --- |
| Left | Ctrl+R | **Remeasure:** retry the current reading |
| Middle | Ctrl+M | **Capture:** request a reading from a measurement module |
| Right | Ctrl+N | **Next Part:** move on after the current part is Complete |

When programming the pedal:

- Make each pedal send one complete key press and release.
- Do not add Enter or Space, a repeat or a macro.
- Do not assign Enter or Space to a pedal: they can submit a reading or press the focused button.

When using it:

- The shortcuts work in Quality Builder's **Inspection** and **In Process** views. After clicking the
  drawing window to zoom or pan, click back into the inspection view.
- **Capture** needs a [measurement module](Measurement-Modules) and **Input** set to **Capture**.
- **Next Part** does nothing until the current part is Complete. If pressed too early, release the
  pedal and press it again once the part is Complete.
- In other programs these keys do other things. For example, Ctrl+R may refresh a web browser.

The **Keyboard Shortcuts and Foot Pedals** section of **Help > User Guide...** lists every shortcut.
