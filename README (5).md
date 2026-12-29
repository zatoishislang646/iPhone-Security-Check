# iPhone Security Check

A local Windows desktop app and command-line tool for checking an iPhone or iPad you own. **It cannot scan the entire live iPhone.** Stock iOS does not expose all device files, app sandboxes, or memory to a desktop app, even if you tap Trust This Computer. This app does not jailbreak, bypass device protections, or acquire a filesystem image. It can run a deeper, local Mobile Verification Toolkit (MVT) scan of an Apple backup or a filesystem export you already have.

## Start on Windows

1. Extract the entire ZIP to a local folder. Install [Python 3.12](https://www.python.org/downloads/windows/) with Tcl/Tk if you do not already have it. Python 3.10 or newer works for the backup metadata and forensic modes.
2. Double-click **Start iPhone Security Check.cmd**. You can also run `py -3.12 iphone_check.py` in a terminal opened in the extracted folder.
3. Use **Run forensic scan** to examine backup artifacts, or **Check USB device** to check the app inventory after USB setup. **Open backup Info.plist** checks only the apps recorded in a backup, not the backed-up files.

The app does not need an installer or administrator rights. WSL and other prerequisites may require installation separately. If your computer blocks installing or running a prerequisite, use a trusted computer that allows it rather than changing its security controls. On macOS or Linux, run `python3 iphone_check.py` with Tkinter installed; CLI commands do not require Tk.

## Run a forensic scan

### One-time setup

- **Windows:** Install or open [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install). In your **default** WSL distribution, follow the [official MVT installation guide](https://docs.mvt.re/en/latest/install/) to set up `pipx`, then run `pipx install mvt` (or `pipx upgrade mvt` if you already use it). This app invokes `mvt-ios` in that distribution; it does not need USB passthrough to WSL.
- **macOS or Linux:** Install `mvt-ios` using the same MVT guide. Make sure `mvt-ios --help` works in your terminal. The scanner also looks in `~/.local/bin` on these systems.
- Obtain a **trusted STIX2 indicator bundle** for the threats of concern. The [MVT iOS backup guide](https://docs.mvt.re/en/latest/ios/backup/check/) explains how MVT uses indicators. The app does not download or supply a STIX2 bundle. The included `example-indicators.json` is a fictional example for the app inventory only, not a STIX2 file. Scan results depend on which indicators MVT actually loads and which artifacts are available.

### Pick the scan source

**Apple backup:** In [Apple Devices for Windows](https://apps.microsoft.com/detail/9NP83LWLPZ9K) (or Finder on a Mac), make or locate your local backup. In **Manage Backups**, right-click the backup and choose **Show in Explorer** or **Show in Finder**. The actual backup folder contains `Manifest.db` and `Info.plist`. An encrypted local backup can contain more forensic artifacts than an unencrypted one. To scan an encrypted backup, use MVT to prepare a **separate decrypted copy** before opening it in the app:

```sh
mvt-ios --disable-update-check --disable-indicator-update-check decrypt-backup -d '/path/to/private/decrypted-copy' '/path/to/original-backup'
```

Run this in WSL on Windows (for example, your Windows C: drive is usually under `/mnt/c`). Enter your backup password when MVT prompts; don't put it in a command or share it. Keep the decrypted copy in a private, encrypted-at-rest, unsynced location. The folder must be accessible from Windows if you want to select it in the Windows GUI. Keep the original backup unchanged if it might be needed as evidence.

**Existing filesystem export:** If a trusted forensic provider has already supplied an extracted iOS filesystem, work from a copy. Choose its root directory, which typically contains `private/var/mobile` or `var/mobile`. This mode passes the export to `mvt-ios check-fs`; it does not pull an image from the device, inspect memory, or promise coverage of every file.

### Start the check

In the app, select **Run forensic scan → Scan Apple backup** or **Scan existing iOS filesystem export**, choose your STIX2 file, and select an existing, private local results folder **outside** the source. On Windows, use a drive that the default WSL distribution can read, not a mapped network drive or UNC share. Keep the app open until the scan finishes.

The app runs MVT with version and indicator update checks disabled, and saves JSON reports and `mvt-console.log` in a new `iphone-mvt-*` subfolder. These files can contain sensitive data. Do not use a synced destination, upload the backup, or share raw results with an untrusted party. The app displays counts by MVT module, not the private contents. **A successful MVT exit or no detection files does not establish that the scan was complete or the device is clean.** Check the private log for the indicators loaded, failed or skipped modules, and available artifacts. If MVT finds something, treat it as a lead and have a trusted expert review it.

## Check for remote-access apps over USB

On Windows, install or open Apple Devices. In PowerShell, from the extracted folder, run:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-usb.txt
```

Connect the unlocked iPhone with a data cable and check that Apple Devices can see it. Complete Apple’s **Trust This Computer** prompt if needed. Only trust a computer you control. Launch the app and click **Check USB device**. The scanner uses the existing pairing. It does not pair the device, enable Developer Mode, install anything on the iPhone, or use a network tunnel. Connect only one iPhone or iPad by USB. On macOS use Finder for the initial trust step; on Linux use local `usbmuxd` with an existing pairing.

If the direct read fails, choose **Open backup Info.plist** and select that file from a backup. The report reflects the backup date, not the live device. You can also review **Settings → General → iPhone Storage** directly. The app checks a non-exhaustive catalog of remote-access tools, including TeamViewer, AnyDesk, Splashtop, Zoho Assist, BeyondTrust, LogMeIn and RustDesk. A matching installed app is not proof that anyone accessed the phone. **Choose indicators** optionally compares installed bundle IDs against your exact-ID JSON; it does not run the deeper STIX2 scan.

Neither app inventory nor a forensic backup scan can reliably rule out account takeover, unwanted management or VPN profiles, abuse of Apple’s built-in sharing and remote assistance, or zero-click spyware. Check **On-iPhone checklist** for settings to review directly. If you suspect targeted surveillance or changing settings could put you at risk, use a separate trusted device to seek help before changing or erasing the phone.

## Command line and tests

```powershell
py -3.12 iphone_check.py --scan-backup 'C:\path\to\prepared-backup' --stix 'C:\path\to\indicators.stix2' --output-dir 'C:\path\to\private-results'
py -3.12 iphone_check.py --scan-filesystem 'C:\path\to\existing-ios-export' --stix 'C:\path\to\indicators.stix2' --output-dir 'C:\path\to\private-results'
py -3.12 iphone_check.py --backup 'C:\path\to\backup' --indicators example-indicators.json
.\.venv\Scripts\python.exe iphone_check.py --usb
py -3.12 iphone_check.py --mvt-output 'C:\path\to\previous-mvt-results'
py -3.12 iphone_check.py --checklist
py -3.12 -m unittest -v
```

The app makes no changes to the phone and does not upload backups, run analytics, or send reports. USB uses Apple’s local USB service; forensic mode uses your separately installed MVT and writes output only to the selected results location.
