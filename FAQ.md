# Questions and fixes

**English** | [Українська](FAQ.uk.md)

- [Will it work on my PC?](#will-it-work-on-my-pc)
- [How much does it take from a game?](#how-much-does-it-take-from-a-game)
- [Does the board store anything?](#does-the-board-store-anything)
- [FPS on Linux](#fps-on-linux)
- [A reading shows "—"](#a-reading-shows-)
- [The phone can't open logs.local](#the-phone-cant-open-logslocal)
- [The phone says the PC or the board is not answering](#the-phone-says-the-pc-or-the-board-is-not-answering)
- [Flashing the board](#flashing-the-board)
- [Reporting a problem](#reporting-a-problem)

## Will it work on my PC?

Logs is made for any 64-bit Windows or Linux Mint / Ubuntu laptop or desktop, with Intel, AMD or NVIDIA graphics. So far it has run on two laptops:

| PC | System | What was checked |
|---|---|---|
| HP ProBook 450 G7, Intel i5-10210U, Intel UHD | Windows 11, Linux Mint 22.3 | all readings, CPU temperature and power included |
| Lenovo LOQ, Intel CPU, NVIDIA RTX 3050 | Windows | games, FPS, both GPUs, battery |

AMD Ryzen, desktops and several GPUs are handled in the code but not tried yet. A reading the PC can't give shows "—", and the rest works. If you run Logs on a PC that isn't in the table, a [hardware report](https://github.com/SlowwPok/LogsProcessExplorer/issues/new/choose) helps.

## How much does it take from a game?

About 1% of one CPU core and 24 MB of memory while nobody watches, a little more while the Logs window is open. The window itself is closed while you play; closing it frees its memory. History takes about 8 to 12 MB on disk for 30 days.

## Does the board store anything?

Only its own settings, such as Wi-Fi, theme and language. History, users and PINs are on the PC, so unplugging the board loses nothing.

## FPS on Linux

Linux has no PresentMon, so Logs reads FPS from MangoHud's log. Install MangoHud (`sudo apt install mangohud`), then in Steam right-click the game, **Properties**, and put this into **Launch options**:

```
PRESSURE_VESSEL_FILESYSTEMS_RW=/var/lib/logs/fps MANGOHUD_CONFIG=autostart_log=1,log_interval=100,output_folder=/var/lib/logs/fps mangohud %command%
```

Everything else (temperatures, load, clocks, the game's name and its report) works without MangoHud. MangoHud's own overlay hides with Right Shift + F12.

## A reading shows "—"

- **CPU temperature and power on Windows, Intel CPU:** press **Install PawnIO** on the Overview or Troubleshooting page and confirm. If they don't show up within a minute, restart Windows. On AMD and ARM CPUs they stay empty for now.
- **Right after the PC starts:** some sensors appear a little later than Logs. For the first 3 minutes it looks for them again every 5 seconds by itself.
- **The discrete GPU:** while it sleeps, Logs doesn't wake it, so it shows its last temperature dimmed.

The **Troubleshooting** page names each missing reading and why.

## The phone can't open logs.local

Some phones and networks don't resolve `.local` names. Use the address from the app's **Device** page. The phone has to be on the same Wi-Fi as the board, or on the board's own network.

After a new router or a change of Wi-Fi, pick the new network on **Device**: the board joins only networks it was given.

## The phone says the PC or the board is not answering

- **"The PC is not answering":** the board is fine, but Logs on the PC isn't. Check that the PC is awake, the board is plugged in and Logs is running.
- **"The board is not answering":** check that the phone is still on the board's Wi-Fi.

The page tries again by itself every few seconds.

## Flashing the board

- **Updating a board that already runs Logs:** press **Update the board** on the app's **Device** page. It writes the new firmware in four parts, so the board keeps its Wi-Fi. If it fails, the button stays: press it again.
- **No port appears:** try another cable; many cables only charge. Then hold **BOOT** while you plug the board in.
- **"Access denied" or the port is busy:** Logs holds the port. Stop its service first (Windows: `Stop-Service Logs` in PowerShell opened as administrator; Linux: `sudo systemctl stop logs-service`), flash, then start it again the same way (`Start-Service Logs`, `sudo systemctl start logs-service`).
- **`python` opens the Microsoft Store:** install Python from [python.org](https://www.python.org/downloads/) with *Add python.exe to PATH* ticked, then open a new terminal.
- **The board forgot its Wi-Fi after flashing:** it was flashed with the single image, which wipes settings. Pick the Wi-Fi again on **Device**. Next time use the four-part command.
- **Don't turn the board's port off and on in Device Manager.** Unplug the board instead.

## Reporting a problem

Press **Save report** on the app's **Troubleshooting** page and attach the file to [an issue](https://github.com/SlowwPok/LogsProcessExplorer/issues/new/choose). The report leaves out passwords, PINs and Wi-Fi names, but has game names, Logs user names and the board's address, so look it over first.
