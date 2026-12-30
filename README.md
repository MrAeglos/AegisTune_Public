<p align="center"><img src="img/icon.png" width="96" alt="AegisTune"></p>

<h1 align="center">AegisTune</h1>

<p align="center">
  <b>The Windows optimizer for competitive gaming that proves what it does.</b><br>
  One click for everyone. Every single switch for experts. Everything can be undone, and checked.
</p>

<p align="center">
  <a href="https://github.com/MrAeglos/AegisTune_Public/releases/latest"><b>⬇ Download</b></a> ·
  <a href="README.it.md">Italiano</a> ·
  <a href="https://github.com/MrAeglos/AegisTune_Public/issues/new/choose">Ask a question, report a problem</a>
</p>

![AegisTune, one-click optimize](img/home.png)

*Sample data: the results depend on your PC and on the game.*

## What it does

AegisTune gets a Windows PC ready for gaming: it removes what slows a game down or makes it stutter, lowers latency, and sorts out the graphics driver and the game settings. It also tells you what is really holding your PC back. It is built for competitive shooters, Call of Duty first, and works for any game.

| | |
|---|---|
| **1. Analyse** | Reads your processor, graphics card, memory, Windows, games and anti-cheats, and prepares a list made for *that* PC. What is already fine is left alone |
| **2. Measure** | A one-minute capture in your game: the starting point |
| **3. Optimize** | One click, at the level you choose. The original value is saved before every change |
| **4. Check** | A second capture tells you whether it got better. Not convinced? One click puts everything back |

For most people the first page is enough. The expert view opens up the rest: every entry, one by one, with its explanation, its risk and its own switch.

## Why it is different

Many optimizers apply a list of registry values and ask you to trust them. AegisTune works the other way round:

- **It measures.** Captures frames in your game before and after, then tells you *better*, *worse* or *no measurable difference* with a 95% confidence interval. FPS, 1% low, 0.1% low, stutters, real latency.
- **It only writes what Windows really reads.** Every Windows and NVIDIA value in the catalogue was looked up in the Windows 11 system files and in the NVIDIA driver. Dozens of famous "tweaks" that no file reads are left out on purpose.
- **It undoes everything, and shows it.** The original value is saved *before* each write. After "Undo all optimizations" AegisTune compares your PC with the snapshot it took the first time you opened it and tells you whether Windows is identical to before. Only the Microsoft components your games were missing (Visual C++, DirectX, WebView2) stay installed.
- **It knows your anti-cheat.** Every entry states whether it is fine with Ricochet, Vanguard, FACEIT, EAC, EA Javelin and BattlEye. Entries that clash with one you have installed are locked.
- **It looks beyond Windows.** Graphics driver, game settings, BIOS, RAM, monitor, CPU under load: the things that often matter more than any tweak.
- **One small file.** About 12 MB, no runtime, no ads, no telemetry.

## What is inside

| | |
|---|---|
| **One-click optimize** | Windows, graphics driver and game files in a single step, with three levels: Safe, Competitive, Extreme |
| **184 Windows entries** | Power, scheduler, interrupts, memory, network, input, services, privacy. Each one explains what it changes, how proven it is and its risk |
| **NVIDIA, AMD and Intel Arc panel** | Settings written straight to the driver and read back to confirm, global and per game on NVIDIA |
| **Your games** | Finds the installed games on every disk, with advice for 24 competitive titles, and graphics presets for Call of Duty and most of the others, which back up your settings file first |
| **Measure and compare** | Frame captures with one hotkey, stutter analysis that looks for the driver or program responsible, history of what helped *on your PC* |
| **DPC/ISR latency** | Which driver keeps which core busy, and one click to balance it |
| **BIOS** | See the recommended settings for your processor right away. Download your motherboard's BIOS file and AegisTune opens it by itself and shows where to find them, with their current values where the board lets Windows read them. It never touches voltages, frequencies or memory timings |
| **PC health** | RAM below its rated speed, monitor not at its top refresh rate, unstable Curve Optimizer, driver resets, missing Secure Boot |
| **Game Booster** | Optional helper that raises the game, quiets the background and puts everything back when you quit |

![Every entry, one by one](img/windows.png)

| BIOS, read and explained | Undo, entry by entry |
|---|---|
| ![BIOS](img/bios.png) | ![Restore](img/restore.png) |

*The pictures show test data, not a real PC.*

## Download and first start

1. Download `AegisTune.exe` from the [latest release](https://github.com/MrAeglos/AegisTune_Public/releases/latest).
2. Open it. Windows may show "Windows protected your PC". It does so with files it does not know yet, and this one has no paid code-signing certificate: it does not mean a virus was found. Choose **More info → Run anyway**, or check the file first, see below.
3. Request your licence from the first page. Once it arrives, press **Optimize now**, restart, play.

**If there is no *Run anyway*,** Smart App Control is most likely on (Windows Security → App & browser control). It blocks every program that Microsoft does not know yet and that has no certificate, so AegisTune opens only if you turn it off. That lowers the protection of the whole PC. With the latest Windows updates you can turn it back on later, but not if optional diagnostic data is off: then Windows has to be reset. The choice is yours.

**You need** Windows 10 or 11 (64-bit) and administrator rights. Debloated versions of Windows work too: AegisTune applies only what is missing and repairs the usual damage, such as disabled essential services and missing runtimes.

**Licence.** AegisTune works with a personal licence tied to your PC. To ask for one, enter a nickname on the first page and press **Request a licence**: the request is private, and once it is accepted the licence arrives in the app and activates by itself. When a licence expires, AegisTune undoes its own changes and Windows goes back to how it was. Without a licence you can still undo everything.

**Check the file.** In PowerShell, `Get-FileHash .\AegisTune.exe` must give the value at the end of the release notes, the same as in `SHA256SUMS.txt`. Upper or lower case makes no difference.

**Updates.** AegisTune tells you when a new version is out and what it changes, and installs it with one click. It accepts only files signed by the author.

## Safety

- Every original value is recorded before it is changed. If System Restore is on, there is a Windows restore point too.
- After changes that need a restart, if Windows fails to reach the desktop properly twice in a row they are undone by themselves at the next start. If Windows only starts in safe mode, they are undone when you sign in there.
- Secure Boot, TPM, driver signing, Defender's real-time protection and anti-cheat services are never turned off. The few entries that lower a protection say so (Competitive: memory integrity off, no Defender network inspection, game folders left out of its scans; Extreme: processor mitigations off), and nothing changes until you confirm.
- Windows Update keeps working, but from the Competitive level up it no longer checks for updates on its own schedule: open it from Settings now and then. The Safe level leaves those checks alone. It can also be paused while you play.
- Before every release, every entry that can be tested there is applied and undone on two throwaway Windows Server machines (2022 and 2025). Every registry value it touched, services, boot settings, power plans and scheduled tasks must come back identical, or the release does not go out.

## Questions

**How many more FPS will I get?** It depends on your PC. If the graphics card is already the limit, no Windows tweak moves that ceiling: AegisTune says so and shows you what does. That is why it measures instead of promising.

**Can I get banned?** AegisTune does not read or change the game's memory, injects nothing and installs no kernel drivers of its own. It changes Windows, driver and game settings that you could change by hand. No one can guarantee what an anti-cheat vendor decides, so entries known to clash are blocked.

**AMD or Intel Arc graphics?** The panels talk to the driver through the makers' official interfaces. They are new and have only been tested with a simulated driver, not on a real card yet. Every change can be undone from Restore; if something looks wrong, please [open an issue](https://github.com/MrAeglos/AegisTune_Public/issues/new/choose).

**Does it send data anywhere?** Only when you request a licence: the nickname you choose and your PC code, a fingerprint of the motherboard that holds no personal data. They go to a private service, hosted on Cloudflare, that only the author can read; like any site, it also sees your IP address, which is not stored. A request is deleted as soon as the app collects the answer, and after 90 days in any case. Nothing else leaves your PC. Apart from that, AegisTune goes online only to look for the answer to your request, to look for updates, to list and download the NVIDIA driver you choose (and the program needed to unpack it), the Microsoft components your games are missing or a built-in Windows app you put back, for the network test you start and for the ping shown among the PC readings.

**Is the source code here?** No. This page hosts the program, its release notes and support.

---

<sub>© MrAeglos. All rights reserved. Licences of third-party components are inside the app, under Settings. Call of Duty, NVIDIA, AMD, Intel and the other names belong to their owners, who are not affiliated with AegisTune.</sub>
