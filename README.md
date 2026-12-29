# iPhone Security Check

A local Windows desktop app and command-line tool for checking an iPhone or iPad you own. It performs **read-only triage**, not a full-device malware scan. Results stay on the computer and are not saved by the app.

## Start on Windows

1. Extract the entire ZIP to a local folder. Install [Python 3.12](https://www.python.org/downloads/windows/) with Tcl/Tk if you do not already have it. Python 3.10 or newer works for the backup and report modes.
2. Double-click **Start iPhone Security Check.cmd**. You can also run `py -3.12 iphone_check.py` in a terminal opened in the extracted folder.
3. Start with **Open backup Info.plist** if you already have a backup. To read an iPhone directly, set up USB first.

No installer, administrator rights, or third-party Python packages are needed for backup metadata or MVT report review. If your managed computer blocks software installation or scripts, use a trusted personal computer rather than changing its security settings. To run on macOS or Linux, use `python3 iphone_check.py` with Tkinter installed; CLI commands do not require Tk.

## Scan a connected iPhone

Install or open [Apple Devices for Windows](https://apps.microsoft.com/detail/9NP83LWLPZ9K). In PowerShell, from the extracted folder, run:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-usb.txt
```

Connect the unlocked iPhone using a cable that transfers data. Make sure it appears in Apple Devices and complete Apple’s **Trust This Computer** prompt if needed. Only trust a computer you control. Then launch the app and click **Check USB device**. The scanner uses the existing pairing; it does not pair the device, enable Developer Mode, install anything on the iPhone, or use a network tunnel. Only one iPhone or iPad should be connected by USB.

If USB is unavailable, check the cable, that the phone is unlocked, and that Apple Devices can see it. Use backup mode if the direct read still fails. On macOS use Finder for the initial trust step; on Linux you need a running local `usbmuxd` and existing pairing. The app deliberately ignores custom or remote `USBMUXD_SOCKET_ADDRESS` settings.

## Scan an existing backup’s app inventory

Open **Apple Devices → General → Manage Backups**, right-click the backup and choose **Show in Explorer**. Select the `Info.plist` in that backup’s folder in the scanner. The app reads only this metadata file, not the backed-up files. Some metadata contains private device identifiers that the scanner does not display. The result reflects the backup date, not the live device. If the backup lacks an inventory, use USB or inspect **Settings → General → iPhone Storage** on the device.

The built-in, non-exhaustive catalog includes verified iOS app IDs for tools such as TeamViewer, AnyDesk, Splashtop, Zoho Assist, BeyondTrust, LogMeIn, RustDesk, and Windows App. It distinguishes apps used for screen sharing or support from apps typically used to control another computer. An installed app is **not** evidence that anyone accessed the phone. Apps outside the catalog still appear in the inventory when iOS exposes them.

## Check for known spyware indicators

- For an **app bundle-ID check**, choose an indicator file from a source you trust. The scanner compares exact case-insensitive IDs against the app inventory. It does not include its own malware signatures or read STIX files in this mode. [example-indicators.json](example-indicators.json) contains a fictional test indicator only.
- For a **deeper check of backup artifacts**, use the [Mobile Verification Toolkit (MVT)](https://docs.mvt.re/) on a trusted macOS or Linux computer. Follow MVT’s [iOS backup guide](https://docs.mvt.re/en/latest/ios/backup/check/) to prepare your own backup and obtain trusted STIX2 indicators. A separate MVT run against an accessible backup typically looks like this:

  ```sh
  mvt-ios check-backup --iocs /path/to/trusted.stix2 --output /path/to/new-local-results /path/to/prepared-backup
  ```

  Keep the resulting directory private: MVT can store sensitive artifacts. Select **Review MVT output** in this app to summarize the `*_detected.json` files from a completed run without showing their contents. This app does not execute MVT; missing detection files cannot distinguish a zero-match scan from an incomplete scan. Review the original logs for coverage and errors. Seek expert help interpreting positive detections.

**No matches does not mean the device is clean.** This scanner cannot inspect iOS memory, system files, app binaries, or past remote activity. An Apple Account takeover, device management profile, VPN, screen-sharing session, or zero-click spyware can exist without leaving an obvious app in the inventory. The app’s **On-iPhone checklist** lists what to review directly. If you suspect targeted surveillance or changes could alert someone monitoring you, use a separate trusted device to seek help before changing or erasing your phone.

## Command line and tests

```powershell
py -3.12 iphone_check.py --backup 'C:\path\to\backup' --indicators example-indicators.json
.\.venv\Scripts\python.exe iphone_check.py --usb
py -3.12 iphone_check.py --mvt-output 'C:\path\to\local-mvt-results'
py -3.12 iphone_check.py --checklist
py -3.12 -m unittest -v
```

The program does not upload backups, run analytics, call web services, modify device settings, or send reports. USB relies on a separately installed Python dependency and Apple’s local USB service. Keep screenshots or copied results private if they reveal sensitive app usage.
