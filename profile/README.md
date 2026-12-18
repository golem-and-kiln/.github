<div align="center">
  <img src="https://raw.githubusercontent.com/Golem-and-Kiln/.github/main/profile/assets/golem-and-kiln-logo.png" alt="Golem &amp; Kiln Logo" width="148" />
  <h1>Golem &amp; Kiln</h1>
  <p>A clean-room software preservation duo — separating how classic games are rebuilt from how they are played.</p>
  <p><sub>Vibe coded by <a href="https://github.com/sheeshfr"><b>SheeshFr</b></a></sub></p>
</div>

<br />

<p><strong><a href="https://github.com/Golem-and-Kiln/golem">Golem</a> — Handheld &amp; Living-Room Runtime</strong></p>

Built in C# / .NET 8 and Avalonia 11 for SteamOS, Linux handhelds, and Windows, **Golem** acts as the end-user launcher and catalog client. It resolves game releases directly from GitHub, performs strictly read-only header/serial appraisal against user-supplied media (`ROMs/`), isolates active memcard data (`Saves/`) and per-game bindings (`controls/`) from binary updates (`releases/`), manages a single-slot `GE-Proton` runtime with X11/Gamescope focus handoff and Steam `shortcuts.vdf` registration on Linux, and supports full stick/D-pad navigation throughout.

<p><strong><a href="https://github.com/Golem-and-Kiln/kiln">Kiln</a> — Decompilation &amp; Port Engineering Workbench</strong></p>

Where Golem runs finished ports, **Kiln** orchestrates building them on Windows. It tracks multi-platform semantic C99 decompilation across N64, PlayStation 1, PlayStation 2, and Win32 PC against read-only static-recompilation truth oracles (`recomp/`), enforces strict host-x64 vs. guest-RDRAM pointer safety and batch Clang/shadow verification, coordinates native x64 PC ports with standardized prerequisite blueprints (Dear ImGui `F1` overlay, mouse-enabled menus, N64 Controller/Rumble Pak emulation, portable user-data confinement) and deterministic `A → Z` siloed `mods/`, manages external toolchains (Ghidra, LLVM-MinGW, N64Recomp/RT64, PsyCross, PS2Recomp), and prepares sanitized clean-room source drops.

<p><strong>Golem.Sync — Cross-Platform Protocol &amp; Developer Link</strong></p>

Both applications share a common .NET library (`Golem.Sync`) providing UDP peer discovery, local HTTP streaming over Kestrel, file-indexed delta package transfers, and safe two-way save staging. Enabling Developer Mode in Golem pairs a handheld cleanly with Kiln over LAN or wired link-local Ethernet for live build pushes, save synchronization, and structured crash/diagnostic capture.

<p><strong>Decompilations &amp; PC Ports</strong></p>

Each game repository in this organization is cleanly separated into two top-level folders so anyone inspecting, appraising, or building from source can distinguish the vanilla decompilation from PC port and mod work:

- **Kiln Decomp/** — Clean-room vanilla semantic C99 decompilation (src/, include/, config/, docs/, ridge/) built in **Kiln**.
- **golem_pc_port/** — Native PC port source, HAL, patches, CMake build configuration, and siloed `mods/` for **Golem** (paired locally with lawfully owned game copies).
---

<sub>No retail ROMs, disc images, copyrighted game assets, or compiled binaries are distributed by **Golem &amp; Kiln**. Both projects are licensed under the GNU General Public License v3.0.</sub>