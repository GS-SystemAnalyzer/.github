<div align="center">
  <img src="./logo-radar.svg" alt="GS System Analyzer" width="96" height="96" />
  <h1>GS System Analyzer</h1>
  <p><strong>Local-first Windows desktop system telemetry, storage intelligence, and Cyber-HUD cockpit.</strong></p>

  <p>
    <a href="https://github.com/GS-SystemAnalyzer/releases/releases/tag/v0.9.0-beta"><img src="https://img.shields.io/badge/Download-v0.9.0--beta_(Release_Page)-00BCD4?style=for-the-badge&logo=github&logoColor=white" alt="Download v0.9.0-beta Release Page" /></a>&nbsp;
    <a href="https://github.com/GS-SystemAnalyzer/releases/releases/download/v0.9.0-beta/GS-System-Analyzer-0.9.0-beta-win-x64-setup.exe"><img src="https://img.shields.io/badge/Direct_Installer-.exe_(47.8_MB)-2E7D32?style=for-the-badge&logo=windows&logoColor=white" alt="Direct Installer .exe" /></a>&nbsp;
    <a href="https://gs-analyzer.tech"><img src="https://img.shields.io/badge/Website-3D_Guide-1E1E1E?style=for-the-badge&logo=astro&logoColor=18FFFF" alt="Website & 3D Guide" /></a>&nbsp;
    <a href="https://discord.gg/wxjJQCgS7"><img src="https://img.shields.io/badge/Community-Join_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord" /></a>
  </p>
</div>

---

### What Is GS System Analyzer?

**GS System Analyzer** pairs a multithreaded ASP.NET Core 10 (C#) local engine with a reactive Flutter Cyber-HUD desktop client (`Windows 10 1809+` / `Windows 11`, x64) — combining **Task Manager + TreeSize + HWiNFO** into one offline-capable cockpit.

- **Telemetry HUD & History:** Live `CPU_LOAD`, `MEM_ALLOCATION`, `NET_IO`, `DISK_IO`, and 3-tier Windows `THERMAL_SENSORS` (with opt-in **PawnIO 2.2.0+** support), plus a 60-minute rolling history buffer.
- **Process Explorer:** Sortable per-process CPU% and RAM% view with guarded termination and OS-protected PID checks.
- **Parallel Storage Scanner & Live Radar:** Multithreaded NTFS directory scanning, incremental UI streaming, cancellation, and `FileSystemWatcher` live cache invalidation.
- **Disk Intelligence Suite:** Duplicate File Detector (SHA-256), Large File Hunter, Temp Folder Cleaner, File Type Analytics, Extension Breakdown, File Age Heatmap, Scan Diffing, Permission Audit, and Startup Program Manager.
- **Safety & Security First:** Loopback-only binding (`127.0.0.1`), cross-site origin rejection (`403`), per-session `X-GS-Session-Token` auth (`401`), mandatory Dry Run + Recycle Bin deletion mode, and a silent self-contained background backend (`no console window`).

### Public Repositories
- **[GS-SystemAnalyzer/releases](https://github.com/GS-SystemAnalyzer/releases)** — Official Windows binary installers (`v0.9.0-beta`) and SHA-256 checksums.
- **[GS-SystemAnalyzer/GS_Analyzer_Website](https://github.com/GS-SystemAnalyzer/GS_Analyzer_Website)** — Interactive Three.js 3D module guide and documentation site (`https://gs-analyzer.tech`).

---
Copyright (c) 2026 Iseoluwa Olowogoke. All Rights Reserved. Proprietary and confidential.
