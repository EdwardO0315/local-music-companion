# Setup guide

Local Music Companion runs on Windows 10/11 and macOS (Intel and Apple silicon). You only need an internet connection and a free [Soulseek](https://www.slsknet.org/) account (just pick any unused username and password the first time you sign in; it creates the account).

The app downloads and manages its own copy of the Soulseek client the first time you sign in (about 55 MB). You do **not** need to install Soulseek, slskd, Node.js or anything else.

## Windows

1. Go to the [latest release](https://github.com/EdwardO0315/local-music-companion/releases/latest).
2. Download one of:
   - `Local-Music-Companion-<version>-Windows-Setup.exe` — installs the app (no admin rights needed).
   - `Local-Music-Companion-<version>-Windows-Portable.exe` — runs without installing; keep it anywhere (e.g. a USB stick).
3. Run it. Because the app is not code-signed yet, Windows SmartScreen may show "Windows protected your PC": click **More info → Run anyway**.
4. If Windows Firewall asks about network access, click **Allow**.
5. Open **Local Music Companion** from the Start menu (installer version).

To uninstall: Settings → Apps → Local Music Companion → Uninstall.

## macOS

1. Go to the [latest release](https://github.com/EdwardO0315/local-music-companion/releases/latest).
2. Download the `.dmg` matching your Mac:
   - `…-Mac-arm64.dmg` for Apple silicon (M1 or newer)
   - `…-Mac-x64.dmg` for Intel Macs
   (Apple menu → About This Mac shows your chip.)
3. Open the `.dmg` and drag **Local Music Companion** into **Applications**.
4. The first time, the app is blocked because it is not notarized yet. **Right-click the app → Open → Open.** If macOS still refuses, go to System Settings → Privacy & Security and click **Open Anyway** next to the app. If macOS says the app is "damaged", open Terminal and run `xattr -cr "/Applications/Local Music Companion.app"`, then open it again.
5. If asked, allow network connections and access to removable volumes (needed to see your iPod).

To uninstall: drag the app from Applications to the Trash.

## First run (both systems)

1. **Connect:** enter your Soulseek username and password and click **Connect**. Tick *Remember login* to skip this next time (it is stored encrypted by your operating system). The first connection takes a minute while the client downloads.
2. **Device & quality:** pick your device (Rockbox, iTunes / Apple device, or Generic player), your preferred audio format, and the folder to save music to. For a Rockbox iPod, connect it in disk mode and use **Detect**, then choose its music folder.
3. **Add music:** type an artist and/or title (choose Song or Album), or paste a Spotify playlist link and click **Load**, or import a `.txt` list.
4. **Search & download:** click **Search for matches**, tick what you want (use Next/Previous result to see alternatives), choose an automatic or custom destination folder name, and click **Download selected**.
5. **Appearance & updates:** choose a theme and, if desired, enable update checks at startup. Checks contact GitHub; available updates are downloaded and installed manually.

More detail is in the [user guide](docs/USER-GUIDE.md).

## Troubleshooting

| Problem | Fix |
|---|---|
| "Soulseek rejected the username or password" | Re-enter both carefully; use **Forget saved login** first if you saved an old one. Close any other Soulseek client signed in with the same account. |
| "Could not start the local client" / client stopped | Close any other running slskd, then connect again. Check your firewall/antivirus is not blocking the app. |
| Windows SmartScreen / macOS "unidentified developer" | Expected for unsigned apps; follow the steps above. |
| No results | Try **Artist only** or **Song title only** in *Search by*; a single term often finds more. |
| iPod not detected | Use disk mode (Rockbox), make sure it appears as a drive/volume, then use **Detect** or **Browse** manually. |
| iPod shows corrupted files / "Illegal characters in path" | The iPod's file system needs repair: back it up, then run Windows *Error checking* (`chkdsk /F`) or macOS Disk Utility → First Aid. |

