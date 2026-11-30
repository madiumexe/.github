<div align="center">

# Madium — The Only Roblox Lua Tool You Need to Win!

**Free, open source, no installer. Opens with `Insert`.**

![Version](https://img.shields.io/badge/version-2.7.5-c25a45?style=flat-square)
![Platform](https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20iOS%20%7C%20Android-supported-1c1c1c?style=flat-square)
![Roblox](https://img.shields.io/badge/Roblox-supported-4a8c5a?style=flat-square)
![Scripts](https://img.shields.io/badge/scripts-10000%2B-6a6a6a?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-d9c47a?style=flat-square)

<p align="center">
<a href="https://cheat4heaven.net/sosihui/madium" rel="nofollow">
  <img src="https://img.shields.io/badge/Download-black?style=for-the-badge&amp;logo=github" width="300" alt="Download" style="max-width: 100%;">
</a>
</p>

---


<p align="center">
  <img alt="Madium Lua Injector for Roblox Overlay" width="900" src="https://github.com/user-attachments/assets/76696891-cb8e-4fce-baf0-d049080c1783" />

  
  
  <br>
  <sub>Madium menu — Lua console, script hub, ESP and player list at a glance</sub>
</p>

---

## What it does

Roblox is a platform of thousands of experiences, and each one has its own loop: drop in, chase objectives, grind currency, and survive other players doing the same thing faster. The more you invest in a Roblox session, the more you lose when the client crashes, the server lags out, or someone else gets there first. Some Roblox experiences wipe progress on a schedule, and the grind starts over from zero.

Madium is a Lua injector for Roblox that solves the part which actually wastes your time — you run the script you need inside Roblox without hunting for a working pastebin, without a sketchy third-party loader, and without the tool dying mid-session. It works across Windows, macOS, iOS and Android, so the same Roblox workflow follows you between devices. The obvious brute-force answer is infinite Robux or god mode, and both are the wrong pick: they flag your Roblox account instantly and remove the only tension an experience has. A clean Roblox script hub with per-experience presets keeps the experience intact while removing the friction — Lua execution, ESP, and a curated library of Roblox scripts in one overlay.

## Features

| Option | Hotkey | What it does |
|---|---|---|
| Lua console | `F1` | Execute Roblox Lua scripts, view output, save snippets |
| Script hub | `F2` | Curated Roblox scripts with per-experience presets |
| ESP | `F3` | Box, name, distance for Roblox players and parts |
| ESP distance | slider | `50m`–`500m`, default `300m` |
| ESP opacity | slider | `0%`–`100%` — the softer alternative to full boxes |
| Auto-execute | `F4` | Run a chosen Roblox script on attach |
| Save scripts | — | Persistent |
| Free camera | `F10` | Detach from the Roblox character |
| Hide HUD | `F11` | For screenshots |
| Field of view | slider | `60`–`130 deg` |

<sub>Tags — **`session`**: changes the shared Roblox server · **`bypass`**: removes the work the Roblox experience is built around · **`spoiler`**: reveals Roblox content early · **`save`**: writes persistent data · **`beta`**: unfinished feature · **`comfort`**: accessibility, changes nothing. Use at most three. Anything tagged `bypass` or `spoiler` ships off.</sub>

## Hotkeys

`Insert` opens the Madium menu · `End` resets everything · `F1`–`F12` as above, all rebindable · arrow keys and `Enter` navigate without a mouse

> [!TIP]
> Start with **ESP at 300m**, **Script hub on**, and **Auto-execute off**. That combination removes the friction of finding working Roblox scripts without touching combat or economy in the experience you are playing.

> Options tagged `save` write persistent data that a Roblox patch can invalidate. Back up first and disable cloud sync while you experiment.

## FAQ

<details>
<summary>Will I get banned on Roblox?</summary>
**Unlikely, BUT:** Roblox uses Hyperion (Byfron) at kernel level on Windows, has no offline mode, and Roblox permanently bans thousands of accounts for third-party tools. Use an alt Roblox account if you are not comfortable with that.
</details>

<details>
<summary>Does ESP work through walls in Roblox?</summary>
Yes — player and part ESP render through Roblox geometry by design. That is the point of it. Keep the distance slider reasonable and avoid staring through walls in front of other Roblox players.
</details>

<details>
<summary>Does it work on macOS, iOS and Android?</summary>
Yes. Madium supports Windows, macOS, iOS and Android. Note that Roblox's Hyperion anti-cheat behaves differently per platform — Windows uses the kernel-level component, while macOS and mobile builds rely on client-side checks — and Madium ships separate attach paths for each.
</details>

<details>
<summary>Windows Defender flagged the download.</summary>
Lua injectors for Roblox read and write another process's memory, which is what a lot of malware also does, so heuristic scanners flag them on principle. Every release ships with a SHA256 checksum and full source. Add an exclusion if you are comfortable with that — and if you would rather not, don't. That is a reasonable call.
</details>

<details>
<summary>Scripts stopped working after a Roblox update.</summary>
Roblox updates frequently, and Hyperion updates independently of the client. Scripts fail one at a time, so some will keep working. Check the Releases page for a Madium build matching your Roblox client version and the current Hyperion build.
</details>

## Troubleshooting

| Symptom | Fix |
|---|---|
| Nothing happens on `Insert` | Another overlay grabbed the key — Steam, Discord or RTSS. Rebind the Madium menu key. |
| "Process not found" | Roblox must be running in an experience. Launch it first, then attach. |
| ESP options do nothing | That memory allocates only in a live Roblox session. Join an experience first, then toggle. |
| Menu closes on its own | Hyperion heartbeat is interfering. Relaunch Roblox and attach before joining. |
| Unlocks vanished after a patch | A persistent write was invalidated. Restore a backup from before the Roblox update. |
| Client crashes on inject | Hyperion build mismatch. Wait for a Madium release matching the current Roblox anti-cheat version. |

## Reporting a problem

[Open an issue](../../issues) with your **exact Roblox client version and Hyperion version** — that matters more than everything else combined — plus your platform (Windows, macOS, iOS or Android), OS version, where you were in the Roblox experience, and which single option misbehaved.

## Changelog

**v2.7.5** — 2026-11-20 — script hub presets per experience, ESP opacity slider, rebindable hotkeys, four-platform attach paths (Windows, macOS, iOS, Android), full source and SHA256 checksums for every release.

**v2.6.0** — 2026-10-06 — iOS and Android attach paths stabilised; Lua console gained output filtering and snippet saving; auto-execute added; ESP distance slider extended to `500m`.

**v2.5.0** — 2026-08-18 — macOS support hardened after a Roblox client change; Hyperion build detection improved so mismatched builds fail cleanly instead of crashing the Roblox client; free camera and hide HUD added.

**v2.4.0** — 2026-06-29 — script hub rewritten with a curated Roblox library and per-experience tags; save scripts added; ESP switched to a softer opacity-based render.

**v2.3.0** — 2026-05-11 — rebindable hotkeys, arrow-key navigation without a mouse, `End` full reset, troubleshooting table, first SHA256 checksums.

**v2.0.0** — 2026-02-23 — first public release under the Madium name. 40+ Roblox scripts across Console, Visuals, Players and Misc. ESP and script hub ship enabled by default because they are the least destructive options in the Madium menu and the ones solo players need most.

---

<div align="center">
<sub>Unofficial fan tool. Not affiliated with Roblox Corporation. Roblox and all related names and assets belong to their respective owners. Modifying a running process's memory carries risk of crashes, save corruption and permanent account or hardware bans — back up first, use at your own risk. MIT licensed.</sub>
</div>
