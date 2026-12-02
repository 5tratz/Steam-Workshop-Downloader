# Steam-Workshop-Downloader

# Steam Workshop Downloader v1.0.2

A small Windows app that downloads public Steam Workshop items **without subscribing**, then hands you a ready-to-use ZIP.

No login. No Steam client. No browser extension. Paste a link, press **Download**, done.

![Steam Workshop Downloader](source/preview.png)

---

## What it does

It asks Steam's public API which game an item belongs to, then runs Valve's own **SteamCMD** anonymously to fetch the item, and zips the result locally.

- Works with a full Workshop URL or just the numeric ID
- Saves the zip as `ItemTitle_3805926584.zip`, so two mods with similar names never overwrite each other
- Nothing is added to your Steam account — no subscription, no favourites, no history

Example: `https://steamcommunity.com/sharedfiles/filedetails/?id=3805926584` (a Core Keeper mod) becomes `InstantPortalCharge_3805926584.zip`.

## Features

- **One file.** `Steam Workshop Downloader.exe`, ~116 KB. No installer, no runtime to install — it uses the .NET Framework that already ships with Windows 10/11.
- **You choose where files go.** Any folder, and it's remembered next time (defaults to Desktop).
- **Automatic SteamCMD setup.** Fetched once (~3 MB) into `%LOCALAPPDATA%\SteamWorkshopHelper`, then Valve keeps it updated.
- **Live feedback.** Item name, current step and a running timer, so a slow first run never looks frozen.
- **Opens the result.** Explorer opens on the finished ZIP.
- **Built-in FAQ** covering the common questions.
- **Dark Steam-styled UI** with custom window chrome and the Steam icon.
- **Handles Windows being Windows:**
  - retries when antivirus or the indexer holds a freshly written file
  - reads files with permissive sharing so a scanner can't fail the zip
  - if an existing zip is read-only or locked, it writes `Name (2).zip` instead of failing
  - if the chosen folder is blocked (Controlled Folder Access, OneDrive, permissions), it falls back to **Downloads** and tells you
  - locked leftovers from a previous run no longer block a new download
- **Clear errors.** The status line stays short and a **Details** dialogue shows the full message with a Copy button.
- **Fully local.** The only network traffic is to Steam's public API, Valve's SteamCDN and SteamCMD itself.

## What it can't do

| Limitation | Why |
| --- | --- |
| **Collections** | Item-level only — open each item and download them one at a time. |
| **Workshops that require owning the game** | Valve refuses anonymous SteamCMD downloads for those. The app says so instead of failing silently. |
| **Deleted, private or region-locked items** | Steam won't serve them to anyone. |
| **Install the mod for you** | Every game differs — unzip and follow the mod author's instructions. |
| **Paid content or DRM** | Out of scope. This only fetches public Workshop files. |
| **Linux / macOS** | It's a Windows Forms app. |
| **Auto-update itself** | Download a new release manually. |
| **Avoid SmartScreen** | The binary is unsigned, so Windows warns on first run. |

Also worth knowing:

- Large mods need roughly **2× their size free** while they're downloaded and zipped.
- **SteamCMD's very first run is slower** because it updates itself.
- Whether a specific Workshop works depends on Valve's anonymous access for that game — the app reports exactly which case you hit.

## Requirements

- Windows 10 or 11 (x64)
- An internet connection
- A few hundred MB of free space for SteamCMD and the downloaded item
- No admin rights

## How to use

1. Download `Steam Workshop Downloader.exe`.
2. Run it. On first launch, Windows SmartScreen may appear — click **More info → Run anyway**. The binary is unsigned, so a brand-new build has no reputation yet.
3. Paste the Workshop link (or just the ID) into the first field.
4. Pick a **Save to** folder, then press **Download** (or Enter).
5. The zip appears in that folder, and Explorer opens it.

## Where things are stored

| What | Where |
| --- | --- |
| The app | Anywhere you like — it's self-contained |
| SteamCMD, downloaded content, settings | `%LOCALAPPDATA%\SteamWorkshopHelper\` |
| Your finished zips | Only in the folder you pick |

## Troubleshooting

**"Windows protected your PC"**
Unsigned exe, fresh hash. Click *More info* → *Run anyway*. It will ask again for each new build because the file hash changes.

**"Steam refused it: this Workshop needs the game owned…"**
Valve blocks anonymous downloads for that game. There is no in-app workaround; the app will not pretend otherwise.

**"This is a collection."**
Collections aren't supported. Open the individual items and download them one by one.

**The chosen folder is blocked**
Windows' Controlled Folder Access (ransomware protection) blocks unsigned apps from writing to Desktop/Documents. The app automatically falls back to **Downloads**. To allow it permanently: Windows Security → Virus & threat protection → Ransomware protection → Allow an app through Controlled folder access → add the exe.

**Antivirus complaints**
SteamCMD is Valve's official tool, and the zip is built locally. If your AV holds a file, the app retries; if it still fails, use **Details** and open an issue with that text.

## FAQ (short version)

- **Does this subscribe me to anything?** No. Nothing is added to your account.
- **Is it safe?** It runs Valve's official SteamCMD. No password, no login, no third-party service. Everything is zipped locally.
- **First download is slow?** SteamCMD is downloading and updating itself once.
- **Where do the files go in the game?** Unzip and follow the mod's instructions — usually a folder inside its Mods or workshop content directory.
- **Huge mods?** Work, but keep about twice the size free while zipping.

## Release info

- **Version:** 1.0.2
- **File:** `Steam Workshop Downloader.exe` (118,784 bytes)
- **SHA-256:** `303C1D5B90E4DAB526ECC6826A31853D8546573AA012FEDE0A38A231A41D3290`
- **Platform:** Windows 10/11 x64
- **Source:** included in `source/` — see `source/README.md` for the exact build command

## Credits

Created by **5tratz** — https://modcent.xyz/

Not affiliated with Valve Corporation. Steam and Steam Workshop are trademarks of Valve. Mods belong to their authors: download for personal use; don't re-upload someone else's work.

<img width="597" height="468" alt="Screenshot_3" src="https://github.com/user-attachments/assets/fa08f26f-acbd-4974-b88a-f2513cad6c40" />

<img width="601" height="470" alt="Screenshot_4" src="https://github.com/user-attachments/assets/c5ea87f3-6039-4e1d-8980-c85fc10e3725" />

<img width="592" height="634" alt="Screenshot_5" src="https://github.com/user-attachments/assets/218552db-58e7-489f-b6a9-dc9ed8117033" />
