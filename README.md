# BlueSoil Claims (formerly VA Claim)

BlueSoil Claims helps a veteran build a VA disability claim on their own computer: it reads your records,
checks them against the rating rules in 38 CFR Part 4, shows what your evidence supports and what's
still missing, and fills in the VA forms. Your records never leave your computer. There's no account,
no cloud and no tracking.

> **BlueSoil Claims is not legal advice and is not affiliated with the Department of Veterans Affairs.** Its
> readiness estimates can be wrong or incomplete. The rating criteria it quotes come straight from
> 38 CFR Part 4; the "readiness" score is an unvalidated aid, not a promise of any outcome. Check
> anything important with an accredited VSO, attorney or claims agent before you file.

## Download

- **Windows 10 or 11:** [download VA-Claim-Windows-Setup.exe](https://github.com/flemingkenneth-maker/va-claim-releases/releases/latest/download/VA-Claim-Windows-Setup.exe)
- **Mac** (Apple silicon, M1 or later, macOS 11 or later; Intel Macs aren't supported yet): [download VA-Claim-Mac.zip](https://github.com/flemingkenneth-maker/va-claim-releases/releases/latest/download/VA-Claim-Mac.zip)

Each link downloads the newest version. On the [Releases](../../releases/latest) page, ignore the files ending
in `.sha256`: they're checksums BlueSoil Claims uses to check its updates, not something to open.

## Install on a Mac

1. Double-click the downloaded zip. It becomes **BlueSoil Claims**.
2. Drag it into your **Applications** folder. Already have the old app, called **VA Claim**? Quit it and move it to the Trash first. Your data stays.
3. Open BlueSoil Claims. If your Mac asks whether to open an app downloaded from the internet, click **Open**.

BlueSoil Claims is signed with an Apple Developer ID and checked by Apple. Updates are offered inside the app.

## Install on Windows

1. Run `VA-Claim-Windows-Setup.exe`.
2. Windows may show **"Windows protected your PC"** (it isn't signed yet). Click **More info → Run anyway**.
3. Follow the installer. BlueSoil Claims appears in the Start menu.

*(Windows reads typed records and PDFs, but can't read scanned/photographed pages — that text-recognition
step is Mac-only for now.)*

## Getting started

- Start in the **Sample** workspace: a made-up veteran with every page filled in, so you can see what
  BlueSoil Claims does without touching your own records.
- Switch to **your own** workspace when you're ready. Add your records (service and medical records,
  DD214, decision letters) and BlueSoil Claims reads them for you; you check everything before you file.

## Updates

BlueSoil Claims checks this page about once a day. When there's a new version it shows **"BlueSoil Claims x.y.z is
available"**. Click **Install and restart**. Your records aren't touched.

## Your data

| | Mac | Windows |
|---|---|---|
| Your claim folder | `~/Military & VA Records/VA Disability Claim` | `Documents\Military & VA Records\VA Disability Claim` |
| App data (logs, settings) | `~/Library/Application Support/VA Claim` | `%APPDATA%\VA Claim` |

To remove BlueSoil Claims, delete the app (Mac) or uninstall it (Windows). Your claim folder stays until you
delete it yourself.

## Questions or problems

Ask the person who sent you this link.
