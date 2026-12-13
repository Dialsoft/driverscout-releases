# Driver Scout - downloads

Driver Scout finds and installs missing Windows drivers on **Windows 10, Windows 11 and
Windows Server 2016 and newer** (including Server 2025). By Dialsoft LLC.

**Download the newest version:** [DriverScout.exe (1.1.0)](https://github.com/Dialsoft/driverscout-releases/raw/main/v1.1.0/DriverScout.exe)

- One portable EXE - nothing to install. It asks for administrator rights when it starts
  (needed to install drivers).
- Every missing driver gets its own card, with a safety badge on each suggested driver:
  **Safe** (signed by Microsoft), **Signed by the maker**, or **Not safe**.
- Searches Windows Update, the Microsoft Update Catalog, and your own driver folders.
- Backs up each old driver before replacing it, with **Undo** - no System Restore point
  needed, so it works on Windows Server.
- Updates itself: Driver Scout checks this page and offers new versions with one click.

Try it safely first: run `DriverScout.exe -demo` to explore a made-up Windows Server PC
with missing drivers. Nothing on your computer is read or changed in demo mode.

`version.json` in this repository is the update feed read by Driver Scout.
