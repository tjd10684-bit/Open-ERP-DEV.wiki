# Measurement Modules

Gauges that type readings like a keyboard work in Quality Builder without any setup. Measurement
modules are optional programs that let Open ERP request readings from connected or wireless measuring
devices instead.

Each module supports one family of devices and runs separately from Open ERP. Open ERP starts the
installed modules, requests readings from them, and stops them when it closes. The standard Open ERP
installer does not include device modules.

## Available modules

| Module | Status | Download |
| --- | --- | --- |
| Mitutoyo U-WAVE | 0.2.1, experimental Windows tester preview | [Latest release](https://github.com/tjd10684-bit/U-wave-module/releases/latest) |

The U-WAVE module has been tested with a USB U-WAVE-R receiver and the U-WAVEPAK-BW Bluetooth bridge
on one Windows 11 workstation. A **Simulator (demo)** port lets you try its setup and capture workflow
without hardware. It was built only from Mitutoyo's publicly available manuals and our own testing;
no Mitutoyo software was decompiled. The manuals and the Mitutoyo software it needs are listed under
[Mitutoyo reference documents](#mitutoyo-reference-documents).

Hardware testing has been limited. Treat results as a preview, not a guarantee of hardware
compatibility or production-inspection suitability. See the
[U-WAVE Setup and Troubleshooting](U-WAVE-Setup-and-Troubleshooting) guide and the module's
[validation plan](https://github.com/tjd10684-bit/U-wave-module/blob/main/VALIDATION_PLAN.md).

## Install a module

Measurement modules require Open ERP 0.2.11 or later.

1. Download the module's `.zip` file and `SHA256SUMS.txt` from its release page.
2. Optionally, verify the zip in PowerShell and compare the result with `SHA256SUMS.txt`:

   ```powershell
   Get-FileHash .\<module-file>.zip -Algorithm SHA256
   ```

3. In Quality Builder, choose **Settings > Measurement Devices...**.
4. Choose **Add Module...** and select the zip.
5. Confirm the publisher only if you trust it. Modules run as programs on your computer, and
   current module packages are not code-signed.

Modules are installed for the current Windows user. Install them on every computer that takes
readings.

## Link instruments and capture readings

1. In **Settings > Measurement Devices...**, select the module and choose **Open Setup...**.
2. Link transmitters or channels to the matching Metrology Library assets, then save.
3. During inspection, make sure **Input** is set to **Capture**. Capture is selected each time Open
   ERP starts.
4. Choose **Capture (Ctrl+M)** or press **Ctrl+M** to request a reading from the current
   characteristic's assigned instrument.

A [foot pedal](Hardware-and-Accessories#foot-pedal-3-key-usb-programmable-pedal) can send Ctrl+M. The
captured value is checked in the same way as a typed reading.

## Module updates

A module can declare where its updates are published. Open ERP 0.2.12 and later check those
locations during the normal update check and when you choose **Help > Check for Updates...**.

Open ERP always asks before downloading a module update and verifies it against the release checksum.
Updating the U-WAVE module keeps its links. U-WAVE 0.1.0 must be replaced manually once.

U-WAVE 0.2.1 changes the setup window's light and dark appearance, not its capture behavior.
If you are upgrading from 0.1.1 and might roll back, back up
`%LOCALAPPDATA%\Open ERP\module-data\mitutoyo-u-wave\links.json` before saving the new setup.
The older module cannot read the rewritten settings. See the
[0.2.1 release notes](https://github.com/tjd10684-bit/U-wave-module/releases/tag/v0.2.1).

## Build a module

Use the [Open ERP Module SDK](https://github.com/tjd10684-bit/Open-ERP-Module-SDK) to connect another
brand or type of measuring device.

- A module can be written in any language.
- The SDK includes a Python library, protocol documentation, a protocol checker and a packaging tool.
- The simulated gauge example runs without hardware.
- The SDK is MIT-licensed, and a module may use any license, including a proprietary one.

Start with the SDK's [README](https://github.com/tjd10684-bit/Open-ERP-Module-SDK#readme), which
uses the [v1.2.0 source tag](https://github.com/tjd10684-bit/Open-ERP-Module-SDK/tree/v1.2.0), and its
[simulated gauge example](https://github.com/tjd10684-bit/Open-ERP-Module-SDK/tree/main/examples/simulated-gauge).

## Mitutoyo reference documents

The U-WAVE module was built only from information Mitutoyo makes publicly available: the manuals and
software pages listed below, plus testing on our own hardware. We did not decompile, disassemble or
modify any Mitutoyo software, driver or firmware, and we did not capture or copy the communication of
Mitutoyo programs. The module connects through the virtual COM ports that Mitutoyo's manuals describe
for other programs to use.

Download the manuals and software from Mitutoyo; Open ERP and the U-WAVE module do not include them,
and Mitutoyo's own terms apply. We are not affiliated with Mitutoyo.

| Manual | What the module uses from it |
| --- | --- |
| [U-WAVEPAK User's Manual](https://manual.mitutoyo.co.jp/download/pdf?id=78247&type=inc), No. 99MAL216A10 (PDF) | USB U-WAVE-R receiver: the virtual COM port settings and the receiver's communication packets (Appendix 6.1) |
| [U-WAVEPAK-BW Setup Manual](https://mitutoyo.eu/application/files/7417/5267/2586/99MAL128A4_U-WAVEPAK-BW_Setupmanual.pdf), No. 99MAL128A4 (PDF) | Bluetooth U-WAVE modules: installing U-WAVEPAK-BW, Event driven readings held for other programs, and matching COM port and channel settings |

Mitutoyo software:

- [U-WAVEPAK](https://www2.mitutoyo.co.jp/eng/contact/products/u-wave/thanks2.cgi?action=comp), for
  the USB U-WAVE-R receiver. The module needs the receiver's virtual COM driver; the User's Manual
  explains how to install it. Close U-WAVEPAK while using the module, because only one program can
  use the receiver's port at a time.
- [U-WAVEPAK-BW](https://www.mitutoyo.co.jp/downloads/software-drivers/u-wavepak-bw/) (page in
  Japanese), for Bluetooth U-WAVE modules. Keep it running; the module reads through it.

Notes:

- The Bluetooth setup manual explains how other programs connect to U-WAVEPAK-BW but does not list
  the commands they send. The module sends U-WAVEPAK-BW the same information and measurement
  requests that the User's Manual documents for the USB receiver, and testing on our own Bluetooth
  hardware confirmed that U-WAVEPAK-BW answers them.
- This edition of the U-WAVEPAK User's Manual lists Windows versions up to Windows 10. Our testing on
  Windows 11 is not a statement of Mitutoyo support.
- Mitutoyo may move or revise these documents. The module's
  [REFERENCES.md](https://github.com/tjd10684-bit/U-wave-module/blob/main/REFERENCES.md) lists the
  manual sections it relies on, and
  [PROTOCOL_NOTES.md](https://github.com/tjd10684-bit/U-wave-module/blob/main/PROTOCOL_NOTES.md)
  summarizes them.
