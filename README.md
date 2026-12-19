# VA Claim

VA Claim helps a veteran build a VA disability claim on their own computer: it reads your records,
checks them against the rating rules in 38 CFR Part 4, shows what your evidence supports and what's
still missing, and fills in the VA forms. Your records never leave your computer. There's no account,
no cloud and no tracking.

> **VA Claim is not legal advice and is not affiliated with the Department of Veterans Affairs.** Its
> readiness estimates can be wrong or incomplete. The rating criteria it quotes come straight from
> 38 CFR Part 4; the "readiness" score is an unvalidated aid, not a promise of any outcome. Check
> anything important with an accredited VSO, attorney or claims agent before you file.

## Download

- **Windows 10 or 11:** [download VA-Claim-Windows-Setup.exe](https://github.com/flemingkenneth-maker/va-claim-releases/releases/latest/download/VA-Claim-Windows-Setup.exe)
- **Mac** (Apple silicon, M1 or later, macOS 11 or later; Intel Macs aren't supported yet): [download VA-Claim-Mac.zip](https://github.com/flemingkenneth-maker/va-claim-releases/releases/latest/download/VA-Claim-Mac.zip)

Each link downloads the newest version. On the [Releases](../../releases/latest) page, ignore the files ending
in `.sha256`: they're checksums VA Claim uses to check its updates, not something to open.

## Install on a Mac

1. Double-click the downloaded zip. It becomes **VA Claim**.
2. Drag **VA Claim** into your **Applications** folder.
3. Open it. The first time, macOS says it can't check VA Claim for malicious software (it isn't
   registered with Apple yet). Click **Done**, not Move to Trash.
4. Open **System Settings → Privacy & Security**, scroll down, and next to *"VA Claim" was blocked*
   click **Open Anyway**. Confirm with your password or Touch ID, then click **Open**.

You only do this once. VA Claim opens normally after that, and updates install themselves.

## Install on Windows

1. Run `VA-Claim-Windows-Setup.exe`.
2. Windows may show **"Windows protected your PC"** (it isn't signed yet). Click **More info → Run anyway**.
3. Follow the installer. VA Claim appears in the Start menu.

*(Windows reads typed records and PDFs, but can't read scanned/photographed pages — that text-recognition
step is Mac-only for now.)*

## Getting started

- Start in the **Sample** workspace: a made-up veteran with every page filled in, so you can see what
  VA Claim does without touching your own records.
- Switch to **your own** workspace when you're ready. Add your records (service and medical records,
  DD214, decision letters) and VA Claim reads them for you; you check everything before you file.

## Updates

VA Claim checks this page about once a day. When there's a new version it shows **"VA Claim x.y.z is
available"**. Click **Install and restart**. Your records aren't touched.

## Your data

| | Mac | Windows |
|---|---|---|
| Your claim folder | `~/Military & VA Records/VA Disability Claim` | `Documents\Military & VA Records\VA Disability Claim` |
| App data (logs, settings) | `~/Library/Application Support/VA Claim` | `%APPDATA%\VA Claim` |

To remove VA Claim, delete the app (Mac) or uninstall it (Windows). Your claim folder stays until you
delete it yourself.

## Questions or problems

Ask the person who sent you this link.
