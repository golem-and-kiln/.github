<div align="center">
  <img src="https://raw.githubusercontent.com/Golem-and-Kiln/.github/main/profile/assets/golem-and-kiln-logo.png" alt="Golem &amp; Kiln Logo" width="148" />
  <h1>Golem &amp; Kiln</h1>
  <p>A clean-room software preservation duo — separating how classic games are rebuilt from how they are played.</p>
  <p><sub>Vibe coded by <a href="https://github.com/sheeshfr"><b>SheeshFr</b></a></sub></p>
</div>

<br />

<p><strong><a href="https://github.com/Golem-and-Kiln/golem">Golem</a> — Handheld &amp; Living-Room Runtime</strong></p>

Built for Windows/Linux for your handheld PCs (Android support is unplanned, though I'd like it to exist one day), **Golem** is the launcher where you browse and play the ports. It downloads game releases and updates straight from GitHub, automatically pairs with the game files you drop into your `ROMs/` folder without ever modifying them, and keeps your saves and custom controls separate so updates never wipe your progress. On Linux handhelds it handles Proton and Steam Gaming Mode shortcuts for you, and the entire app is built to navigate with a controller.

<p><strong><a href="https://github.com/Golem-and-Kiln/kiln">Kiln</a> — Decompilation &amp; Port Engineering Workbench</strong></p>

Where Golem runs finished ports, **Kiln** orchestrates building them on Windows. It tracks multi-platform semantic C99 decompilation across N64, PlayStation 1, PlayStation 2, and Win32 PC against read-only static-recompilation truth oracles (`recomp/`), enforces strict host-x64 vs. guest-RDRAM pointer safety and batch Clang/shadow verification, coordinates native x64 PC ports with standardized prerequisite blueprints (Dear ImGui `F1` overlay, mouse-enabled menus, N64 Controller/Rumble Pak emulation, portable user-data confinement) and deterministic `A → Z` siloed `mods/`, manages external toolchains (Ghidra, LLVM-MinGW, N64Recomp/RT64, PsyCross, PS2Recomp), and prepares sanitized clean-room source drops.

<div align="center">
  <h2>Finished PC Ports</h2>
  <!-- FINISHED_GAMES_START -->
    <p>
      <a href="https://github.com/Golem-and-Kiln/N64-007-the-world-is-not-enough"><img src="https://raw.githubusercontent.com/Golem-and-Kiln/N64-007-the-world-is-not-enough/main/.github/cover.jpg" alt="007: The World Is Not Enough" width="180" /></a>
    </p>
    <!-- FINISHED_GAMES_END -->
</div>
---

<sub>No retail ROMs, disc images, copyrighted game assets, or compiled binaries are distributed by **Golem &amp; Kiln**. Both projects are licensed under the GNU General Public License v3.0.</sub>