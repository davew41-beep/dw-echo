<p align="center">
  <img src="screenshots/dw-echo-icon.png" width="128" alt="DW ECHO Icon" />
</p>

<h1 align="center">DW ECHO 0.0.1-beta</h1>
<p align="center">
  <strong>Early-beta standalone Windows EchoLink client &amp; sortable station browser by Dave White (W3VAD)</strong><br/>
  Binary releases only &mdash; no source code hosted here.
</p>

<p align="center">
  <a href="https://github.com/davew41-beep/dw-echo/releases/tag/v0.0.1-beta"><strong>Download v0.0.1-beta (Windows x64 Installer)</strong></a>
  &nbsp;&bull;&nbsp;
  <a href="https://dwvoiceboard.com/echo.html">Website Page</a>
  &nbsp;&bull;&nbsp;
  <a href="https://dwvoiceboard.com/echo-manual.html">User Manual</a>
  &nbsp;&bull;&nbsp;
  <a href="https://account.venmo.com/u/Davew41">Venmo @Davew41</a>
</p>

<p align="center">
  <img src="screenshots/dw-echo-main.png" width="90%" alt="DW ECHO 0.0.1-beta Main Console" />
</p>
<p align="center">
  <img src="screenshots/dw-echo-splash.png" width="420" alt="DW ECHO 0.0.1-beta Donation Splash Screen with Pimp-Hat Tower Icon and Venmo @Davew41" />
</p>

## Highlights
- **Windows only (very early beta `0.0.1-beta`):** No Android version. Expect rough edges as features continue to be refined.
- **Standalone EchoLink client (zero `EchoLink.exe` needed):** TCP 5200 login with encrypted Windows DPAPI auto sign-in, GSM 06.10 audio on UDP 5198/5199, live `oNDATA` conference text, and zero fake key-ups.
- **5 Neon Themes:** Pimp Pink, Gold Rush, Neon Cyan, Royal Purple & Strip Crimson.
- **Pure Raw VB-CABLE / DW Voice Board Pipe:** Select any mic or `CABLE Output` with live TX level meter and `160 ms` RX jitter cushion.
- **Sorting & Global Search:** Instant global search across 6,700+ live stations (finds `*ECHOTEST*` 9999 from anywhere), single-row tick selection & one-click Favourites.
- **Built-In Self-Contained Recorder:** Record Audio (`.wav`) or Video (`.mp4` — `Native`, `1080p`, `720p`, `4K`, RTX NVENC / x264, `48 kHz` AAC). `ffmpeg.exe` is bundled directly inside the installer.

## Quick Start
1. Extract `DW-ECHO-0.0.1-beta-win-x64.zip` and run `DW ECHO Setup 0.0.1-beta.exe`.
2. Launch **DW ECHO**, click **Continue** on the donation splash screen (or tip via Venmo `@Davew41`).
3. Click **★ STANDALONE LOGIN** (or **Setup**), enter your registered EchoLink callsign + password + Your Name / Location, pick your mic/speakers (or `CABLE Output` for DW Voice Board), and click **Save & Sign In**.
4. Type `echotest` in **SEARCH:**, click `*ECHOTEST*` (node `9999`), click **Connect**, hold **Space** / **HOLD TO TALK** for 2 seconds, and release to verify your audio.

## Smoke Test Verification (`0.0.1-beta`)
| Check | Result |
|---|---|
| Splash screen with embedded pimp-hat tower icon + Venmo `@Davew41` | **PASS** (visually verified) |
| DPAPI auto-login + TCP 5200 live directory (`6,749` stations) | **PASS** |
| All 5 neon themes & all 6 filter chips | **PASS** |
| Global `SEARCH:` (`echotest` → `*ECHOTEST*` 9999) + chip clear | **PASS** |
| Live `*ECHOTEST*` (9999) + `*ECR9050*` + `N3FYI-R` two-way GSM 06.10 | **PASS** |
| `Record Audio` (WAV) + `Record Video` (`Native/1080p/720p/4K`, `48 kHz` AAC) | **PASS** |
| Zero `EchoLink.exe` auto-launch | **PASS** |
| GSM 06.10 `33B ⇄ 65B` round-trip (`ffmpeg` `libgsm` oracle) | **PASS** (`100.0%` purity) |

## Requirements
- Windows 10/11 (64-bit)
- A valid, registered EchoLink callsign & password
