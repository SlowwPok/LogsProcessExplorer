# What's new

## 0.1.507 (14 December 2026)

Fixes from a full code and security review. After the app updates, press **Update the board** on the Device page.

**Windows**
- An update no longer stops at "Error opening file for writing: logs-service.exe". The installer waits for the old service to end, and ends only the copy in its own folder.
- **Restart service** waits until the old service has really ended.
- NVIDIA readings load the driver's library only from the driver's own folders.

**Linux**
- Only root and people's accounts can talk to the Logs service.
- The Troubleshooting page no longer shows a network reading that waits forever.

**Both**
- If the app channel can't open at start, the service keeps trying.
- Two settings changes at the same moment no longer overwrite each other.
- A request whose answer got lost is not sent twice.

**Board**
- It moves to the backup network only after the main one has been gone for 20 seconds, and goes back to the main one when it returns.
- The phone page also opens as `logs.fritz.box` on a FRITZ!Box.

## 0.1.490 (14 December 2026)

The first release.

**On the phone**
- Live cards for the game, CPU, GPU, memory, battery, disk, network and cores, with a small line of the last minute on the CPU, GPU and memory cards.
- History from the last minute to 30 days, with games, sleep and slowdowns marked.
- Game mode: the game, CPU and GPU stay on top and the rest steps aside.
- Swipe sideways between Live, History and System.
- Sign-in with a user and a 4-digit PIN.

**On the PC (Windows and Linux)**
- An app with Overview, History, System, the board's setup and users, in English and Ukrainian.
- After each game, one sentence on what held it back, and a report that compares it with your usual.
- A warning when a part stays at its temperature limit for a minute.
- Sleep: one switch stops all reading and writing until a game starts.
- Dark themes; Triage is the default.
- Updates from inside the app on Windows; on Linux the app tells you about a new `.deb`.
- **Update the board** on the Device page writes a new firmware to the board over USB. The board keeps its Wi-Fi.
- A portable copy for Windows (`.zip`) and Linux (`.AppImage`) that runs without installing and updates itself.

**Linux**
- A `.deb` for Linux Mint 21/22 and Ubuntu 22.04/24.04. FPS through MangoHud.
