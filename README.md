<p align="center"><img src="logo.svg" width="112" alt="Logs logo"></p>

<h1 align="center">Logs</h1>

<p align="center"><i>Yet another process explorer. Except this one lives on a tiny ESP32-C3 board<br>and shows everything on your phone. Its name is Logs.</i></p>

<p align="center">
  <a href="https://github.com/SlowwPok/LogsProcessExplorer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/SlowwPok/LogsProcessExplorer?label=download&color=2ea043"></a>
  <img alt="Windows and Linux" src="https://img.shields.io/badge/Windows%20%7C%20Linux%20Mint-x64-555">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-555"></a>
  <a href="https://ko-fi.com/slowwpoke"><img alt="Ko-fi" src="https://img.shields.io/badge/Ko--fi-buy%20me%20a%20coffee-ff5e5b?logo=ko-fi&logoColor=white"></a>
</p>

<p align="center"><b>English</b> | <a href="README.uk.md">Українська</a></p>

<p align="center">
  <img src="screenshots/live.gif" width="300" alt="The phone page, live: last game, CPU and GPU cards">
  <img src="screenshots/overview.png" width="460" alt="The app's Overview: last game, what held it back, CPU, GPU and memory">
</p>

## Why

- **No overlay in your game.** The numbers live on the phone next to your monitor, so nothing is drawn over the game.
- **Catch a hidden miner.** The GPU busy while you do nothing, a process you don't know at the top of the table: you see it at a glance.
- **Know what held the game back.** After each game, one plain sentence: the CPU, the GPU, heat, a power limit or the game's own FPS cap.
- **History that stays yours.** From the last minute to 30 days, kept on your PC and nowhere else.

<p align="center">
  <img src="screenshots/app-tabs.gif" width="760" alt="The app: Overview, History over 30 minutes and the sensors table">
</p>

## What you get

- FPS, 1% low and frame time while you play; CPU and GPU temperature, load, clock and power all the time.
- The heaviest processes in a sortable table, with a mark on those that use the GPU.
- Game mode: the game, CPU and GPU cards stay on top, the rest steps aside.
- An overheat warning, a sleep switch that stops all reading until a game starts, dark themes made for a screen that stays on for hours.
- Updates in the app, for the app and for the board. The board keeps its Wi-Fi.

## Get started

You need a PC with **Windows 10/11** or **Linux Mint 21/22 / Ubuntu 22.04/24.04** (64-bit), an **ESP32-C3** board with native USB (such as the SuperMini) on a data cable, and a phone.

1. Download from [the latest release](https://github.com/SlowwPok/LogsProcessExplorer/releases/latest): the installer (`_x64-setup.exe`), the `.deb`, or a portable copy (`.zip` for Windows, `.AppImage` for Linux).
2. [Flash the board](#flash-the-board) once.
3. Install and open Logs. Add a user with a PIN on **Users**, pick your Wi-Fi on **Device**.
4. On the phone, open the address shown on **Device** and sign in.

Windows SmartScreen may warn, because the installer is not signed yet: **More info**, then **Run anyway**.

Everything is set up in the app on the PC, over USB. Over Wi-Fi the phone can only look.

```
 PC                             ESP32-C3 on USB            Phone
 Logs reads the sensors ──USB──▶ passes the numbers on ─Wi-Fi─▶ web page
 and keeps the history           keeps nothing                 view only
```

## Flash the board

A new board needs its first firmware once. After that, Logs offers **Update the board** on its **Device** page whenever a release brings a new one.

<details>
<summary>First flash, with esptool</summary>

1. Download `bootloader.bin`, `partitions.bin`, `boot_app0.bin` and `firmware.bin` from the release into one folder.
2. Install esptool: on Windows `python -m pip install esptool`, on Linux `sudo apt install esptool`.
3. Plug the board in and run in that folder:

   ```
   python -m esptool --chip esp32c3 write_flash 0x0 bootloader.bin 0x8000 partitions.bin 0xe000 boot_app0.bin 0x10000 firmware.bin
   ```

   On Linux use `sudo esptool`. Board not found? Hold **BOOT** while you plug it in and run it again.
</details>

<details>
<summary>Linux notes</summary>

- Install with `sudo apt install ./Logs_*_amd64.deb`. Logs starts by itself from the next login.
- FPS comes from [MangoHud](https://github.com/flightlessmango/MangoHud); the [FAQ](FAQ.md#fps-on-linux) has the one launch option to add.
- Linux doesn't share saved Wi-Fi passwords, so you type yours once.
</details>

## Privacy

Logs sends nothing to the internet and looks for updates only when you ask, or once a day if you turn that on. Each phone signs in with a user and a PIN; PINs are stored as salted hashes. The page uses plain HTTP on your own Wi-Fi; for more privacy let the board make its own network.

## More

- [FAQ](FAQ.md): which PCs work, how much it takes from a game, empty readings, the phone not finding the board.
- [What's new](CHANGELOG.md)
- Found a bug? Press **Save report** on the app's **Troubleshooting** page and attach the file to [an issue](https://github.com/SlowwPok/LogsProcessExplorer/issues/new/choose). Look it over first: it has no passwords or PINs, but has game names and the board's address.

## Support

If Logs is useful to you, you can [buy me a coffee on Ko-fi](https://ko-fi.com/slowwpoke).

## License

[MIT](LICENSE). Fira Sans fonts are under the SIL Open Font License.
