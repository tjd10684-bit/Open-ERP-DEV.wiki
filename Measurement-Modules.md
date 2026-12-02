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
| Mitutoyo U-WAVE | Experimental tester preview | [Latest release](https://github.com/tjd10684-bit/U-wave-module/releases/latest) |

The U-WAVE module has been tested with a USB U-WAVE-R receiver and the U-WAVEPAK-BW Bluetooth bridge
on one Windows 11 workstation. A **Simulator (demo)** port lets you try its setup and capture workflow
without hardware.

Hardware testing has been limited. Treat results as a preview, not a guarantee of hardware
compatibility or production-inspection suitability. See the module's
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

## Build a module

Use the [Open ERP Module SDK](https://github.com/tjd10684-bit/Open-ERP-Module-SDK) to connect another
brand or type of measuring device.

- A module can be written in any language.
- The SDK includes a Python library, protocol documentation, a protocol checker and a packaging tool.
- The simulated gauge example runs without hardware.
- The SDK is MIT-licensed, and a module may use any license, including a proprietary one.

Start with the SDK's [README](https://github.com/tjd10684-bit/Open-ERP-Module-SDK#readme) and its
[simulated gauge example](https://github.com/tjd10684-bit/Open-ERP-Module-SDK/tree/main/examples/simulated-gauge).
