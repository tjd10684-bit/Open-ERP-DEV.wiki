# U-WAVE Setup and Troubleshooting

This quick guide covers the experimental Mitutoyo U-WAVE measurement module for Open ERP. It
assumes a Windows computer and an installed U-WAVE module. Start with the
[Measurement Modules](Measurement-Modules) guide for installing the module and capturing during
inspection.

The module is a tester preview, not a guarantee of production-inspection suitability or support
for every U-WAVE model. Hardware testing has been limited to one Windows 11 workstation with a
USB U-WAVE-R and a U-WAVEPAK-BW Bluetooth bridge. See the module's
[validation plan](https://github.com/tjd10684-bit/U-wave-module/blob/main/VALIDATION_PLAN.md).

## Choose your connection

The USB receiver and Bluetooth bridge are different connection routes. Use the one that matches
your hardware.

### USB U-WAVE-R receiver

1. Install the Mitutoyo virtual COM port driver using Mitutoyo's
   [U-WAVEPAK documentation and downloads](https://www2.mitutoyo.co.jp/eng/contact/products/u-wave/thanks2.cgi?action=comp).
   The module needs this virtual COM driver; direct USB support in U-WAVEPAK alone is not enough.
2. Connect the U-WAVE-R receiver and confirm its COM port in Windows Device Manager.
3. Before scanning in Open ERP, close U-WAVEPAK Setup, Data I/F and any other program using that
   COM port. Only one program can hold the USB receiver's port at a time.
4. Open **Settings > Measurement Devices...**, select **Mitutoyo U-WAVE**, and choose
   **Open Setup...**.
5. Select the receiver's actual COM port, set its known Group ID (or choose **Auto** if unknown),
   and check **Use this receiver**. Turn **Simulator** off for a hardware test.
6. Choose **Scan Receivers**.

### Bluetooth U-WAVE module through U-WAVEPAK-BW

1. Install and configure Mitutoyo's
   [U-WAVEPAK-BW software](https://www.mitutoyo.co.jp/downloads/software-drivers/u-wavepak-bw/)
   and the virtual COM driver as described in its
   [setup manual](https://mitutoyo.eu/application/files/7417/5267/2586/99MAL128A4_U-WAVEPAK-BW_Setupmanual.pdf).
2. Confirm the transmitter is connected in U-WAVEPAK-BW and note the virtual COM port shown
   there. The setup manual notes that pressing the connection unit's DATA button can re-establish
   a disconnected connection.
3. Keep U-WAVEPAK-BW running while Open ERP uses the connection. It is the Bluetooth-to-COM
   bridge; do not close it like the competing legacy USB U-WAVEPAK application.
4. In Open ERP's **Open Setup...**, select the **same COM port shown by U-WAVEPAK-BW**, set the
   known Group ID (or **Auto**), and check **Use this receiver**. Turn **Simulator** off.
5. Choose **Scan Receivers**.

## Check the connection and link an instrument

1. After scanning, compare the discovered transmitter IDs and channels against the U-WAVE setup
   you expect. Do not link an instrument based only on a matching channel number.
2. For Event driven transmitters, choose **Read Values** to ask the enabled receiver for the
   latest value it has stored. This is a connection/value check, not a promise of a fresh
   simultaneous measurement at the instant you click.
3. Link each transmitter to its matching Open ERP Metrology asset by dragging its card onto the
   asset or selecting the transmitter and then the asset. Save the setup.
4. During inspection, make sure **Input** is set to **Capture**, then choose
   **Capture (Ctrl+M)** or press **Ctrl+M** for the characteristic's assigned asset.

For a first try without hardware, select **Simulator (demo)** in Open Setup, enable it, link a
simulated transmitter to an eligible asset, and save. Use the demo instruments window to change a
reading, then capture it. See [Measurement Modules](Measurement-Modules#link-instruments-and-capture-readings).

## If it does not connect

### The port is missing or cannot be opened

- For USB, check that the Mitutoyo virtual COM driver is installed and the receiver appears in
  Device Manager.
- For Bluetooth, check that U-WAVEPAK-BW is running and shows its virtual COM port.
- Choose that exact port in Open Setup; do not guess from the order of COM ports in the list.
- Close other programs that may own the USB receiver's port. For Bluetooth, keep U-WAVEPAK-BW
  open and close other applications that might use its bridge.
- Disconnect and reconnect the receiver/bridge as appropriate, confirm the COM port again, and
  choose **Scan Receivers**.

### The scan finds no transmitter

- Check the transmitter's power, connection indicator, group and channel in the vendor setup.
- Choose the known Group ID in Open Setup if **Auto** does not find it, then scan again.
- On the Bluetooth route, check that the transmitter is connected in U-WAVEPAK-BW. If the bridge
  shows it disconnected, try the DATA-button reconnection procedure in Mitutoyo's setup manual.
- Do not change Group ID, Band ID, initialization or other vendor registrations just to make a
  scan succeed. Record the current settings first and consult the vendor manual.

### The value is absent or not what you expected

- **Read Values** checks the receiver's latest stored value for Event driven transmitters. Move
  the instrument to a known value and compare it with the displayed value and units.
- A value retrieved by the module may be cached; pressing **Ctrl+M** does not guarantee that the
  instrument took a new physical measurement at that exact moment.
- Confirm that the transmitter is linked to the correct Metrology asset, receiver and channel.
  Correct the link and **Save** if hardware has moved.
- In Button driven mode, the transmitter sends a value when its DATA button is pressed. Forwarding
  that press through every receiver route and using it for **Identify** are not guaranteed by this
  tester preview; verify reception before relying on it.

### Open ERP shows a module error

1. Open **Settings > Measurement Devices...** and check the module status.
2. Select the module and choose **View Log** to see its reported error.
3. Check that the selected port and vendor software match the connection route above. Reopen
   **Open Setup...** and scan again.
4. If the module has stopped, use **Start** or **Restart** if shown. If it still fails, save the
   log and note the module version, Windows version, connection route and exact message when
   asking for help.

Do not post serial numbers, Device IDs, customer information or unredacted logs publicly.

## Before asking for help

Record:

- Open ERP and U-WAVE module versions;
- USB U-WAVE-R or Bluetooth/U-WAVEPAK-BW connection route;
- whether the expected COM port appears and whether another program is open on it;
- whether **Scan Receivers** finds the expected transmitter;
- the exact module status and error text.

Keep actual serial numbers, private device identities and customer records out of public issues.
The [Mitutoyo reference documents](Measurement-Modules#mitutoyo-reference-documents) explain the
documented connection routes and where behavior has only been confirmed by hardware testing.
