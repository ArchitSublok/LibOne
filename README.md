# LibOne

**Your private, local-first document library for Windows.**

LibOne helps people make sense of documents already stored on their Windows PC. It brings files scattered across Downloads, Desktop, Documents, and other folders into one searchable, organized library—without uploading them, moving them, or requiring an account.

> **Core Guarantee**: LibOne indexes your files in place. It operates in strict read-only mode on your documents and never alters, moves, uploads, or deletes your original files.

---

## Phase 1 Feature Overview

LibOne Phase 1 delivers a rock-solid local foundation for document discovery, tracking, and management:

1. **Local Scan Roots & Recursive Discovery**
   - User-authorized folder registration with persistent SQLite storage.
   - Recursive discovery of regular files with non-fatal error handling (locked files, inaccessible directories, paths disappearing during scans).
   - Strict boundary safety: symlinks and directory junctions are skipped by default; build and dependency folders (`.git`, `node_modules`, `target`, `dist`, LibOne AppData) and temporary lock files (`~$*`, `*.tmp`) are safely excluded.
   - Non-destructive folder removal: removing or disabling a folder removes only local index records—original files remain 100% untouched on disk.

2. **Dedicated Real-Time Scan Screen**
   - Live metrics: directories visited, files discovered, files indexed, and duration in milliseconds.
   - Non-fatal warnings panel categorized by code (`permission_denied`, `symlink_skipped`, `unreadable_path`, `file_disappeared`).
   - Cooperative, instantaneous cancellation: cancelling a scan preserves partial progress; unvisited subtrees remain untouched and are never marked missing.
   - Optional streaming SHA-256 content hashing (64 KB fixed buffer; off by default to maintain maximum traversal speed).

3. **Fast Change Detection & Stable File Identity**
   - Normalization: lowercase backslash-normalized paths.
   - NTFS Identity: Extracts Win32 volume serial and 64-bit file index (`BY_HANDLE_FILE_INFORMATION`) to track renamed and moved files within a root, preserving database IDs and discovery history.
   - Heuristic Fallback: On FAT32, exFAT, or network shares where file IDs are not available, falls back to unambiguous name + size + mtime matching.
   - 5-State Lifecycle Model: `indexed`, `changed`, `missing`, `inaccessible`, `error`. Missing records are preserved in the database for auditing and never silently deleted.

4. **Library Query Engine & Interactive Dashboard**
   - Paginated file table with configurable page sizes (10, 25, 50, 100).
   - Multi-column sorting (Name, Format, Status, Size, Modified Date).
   - Instant filtering by scan root, document format extension (`.pdf`, `.docx`, `.xlsx`, `.txt`, etc.), and lifecycle status.
   - Rich Document Detail modal displaying full filesystem metadata, parent folder info, disk existence verification, and on-demand SHA-256 calculation.
   - Actionable empty states with instant filter clearance and scan triggers.

5. **Path Authorization & Non-Shell Launching**
   - Opening an original validates the indexed record, the enabled scan root, the stored path boundary, and on-disk existence before launching.
   - Revealing in Explorer validates the indexed record, the enabled scan root, and on-disk existence; the path comes from the indexed record rather than from untrusted UI input.
   - Non-shell execution: launches files via direct Win32 `ShellExecuteW` from `shell32.dll` (no `cmd.exe` or PowerShell command interpolation).
   - Windows File Explorer integration: reveals original files via direct `explorer.exe` process invocation with an argument array (`/select,<path>`), never through a command shell.

6. **Background File-System Watcher & Coalescing**
   - Real-time directory monitoring powered by Windows `ReadDirectoryChangesW` (`notify` crate).
   - Dual-threshold debouncing loop: 500 ms quiet window with a 2,500 ms maximum coalesce deadline to prevent UI starvation during burst file operations.
   - Targeted incremental refreshes for <= 50 file batches; automatic rescan fallback for directory operations or buffer overflows.
   - Non-intrusive live status indicator pill in the UI header with diagnostics popover.

7. **Portable Metadata Export (Format v1.2.0)**
   - Complete library snapshot exported to structured, self-contained JSON conforming to [`EXPORT_FORMAT.md`](EXPORT_FORMAT.md). Includes Phase 1 scan roots and files, Phase 2 collections, tags, file links, and notes, plus Phase 3 organization suggestions, suggestion-file links, duplicate groups, and duplicate-group files.
   - In-memory pre-write validation asserts schema integrity, referential consistency, and summary counts before any disk operations.
   - Atomic safe-write: writes to a hidden sibling temporary file (`.libone-export-<nanos>.tmp`) before executing an atomic rename, preventing partial or corrupt files.
   - Native Windows save-file dialog and JSON preview modal with one-click clipboard copying.

8. **Local Storage Transparency & Settings**
   - Dedicated Settings screen displaying exact SQLite database path (`%APPDATA%\com.libone.app\libone.db`), AppData root directory, and app version.
   - Explicit architectural declarations: read-only access, zero cloud synchronization or external uploads, and metadata-only indexing.

---

## Local Setup & Development

### Prerequisites

- **Windows 10 or 11 (64-bit)**
- **Node.js**: v18.0.0 or later (v20+ recommended)
- **Rust Toolchain**: `stable-x86_64-pc-windows-msvc` (install via [rustup.rs](https://rustup.rs))
- **Visual Studio C++ Build Tools**: Required for native MSVC linking (`link.exe` and Windows SDK libraries)
- **WebView2 Runtime**: Pre-installed on Windows 10/11

### Step-by-Step Instructions

1. **Clone the repository**:
   ```powershell
   git clone https://github.com/ArchitSublok/LibOne.git
   cd LibOne
   ```

2. **Install frontend dependencies**:
   ```powershell
   npm install
   ```

3. **Run TypeScript check & build frontend**:
   ```powershell
   npm run build
   ```

4. **Run frontend tests**:
   ```powershell
   npm test
   ```

5. **Run Rust unit and integration tests**:
   ```powershell
   cd src-tauri
   cargo test
   cd ..
   ```

6. **Verify Rust code formatting**:
   ```powershell
   cd src-tauri
   cargo fmt --check
   cd ..
   ```

7. **Launch the desktop app in development mode**:
   ```powershell
   npm run tauri dev
   ```

8. **Compile production release binary (portable)**:
   ```powershell
   cd src-tauri
   cargo build --release
   cd ..
   ```
   The optimized executable will be located at:
   `D:\LibOne\.cargo-target\release\libone.exe`

9. **Build Windows Installer Bundles**:
   ```powershell
   npm run tauri build
   ```
   The generated Windows setup installer will be located at:
   `D:\LibOne\.cargo-target\release\bundle\nsis\LibOne_0.1.0_x64-setup.exe`

---

## Windows Release & Installation

- **Runtime Assumptions**: LibOne targets Windows 10 and 11 (64-bit). The shell uses Microsoft Edge WebView2, which is pre-installed on Windows 11 and modern Windows 10. The installer automatically includes an Evergreen bootstrapper fallback if WebView2 is missing.
- **Clean Uninstallation**: Uninstallation cleanly removes all application binaries and shortcuts without touching original user documents on disk. The uninstaller prompts the user whether to preserve application metadata in `%APPDATA%\com.libone.app` for future installs or perform a clean deletion.
- **Database Migrations**: When updating to a newer release, schema migrations (v1, v2, v3 -> v4) execute automatically and transactionally on first launch without requiring manual intervention.
- **Release Verification**: See [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) for full pre-release verification, build steps, and checksum generation.

---

## Documentation Index

- [ARCHITECTURE.md](ARCHITECTURE.md) — Technical architecture, database schemas, scanner/watcher lifecycle, Phase 2 as-built behavior, and security model.
- [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) — Windows release packaging checklist, artifact locations on D:, build commands, and safety gates.
- [GITHUB_RELEASES.md](GITHUB_RELEASES.md) — Instructions for drafting GitHub Releases, templates, SmartScreen notes, and asset packaging.
- [EXPORT_FORMAT.md](EXPORT_FORMAT.md) — JSON schema definition, example payload, and semantic compatibility rules for metadata exports (v1.2.0).
- [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md) — Platform edge cases, Phase 1/Phase 2 boundaries, and known limitations.
- [PHASE_1_MANUAL_TEST_PLAN.md](PHASE_1_MANUAL_TEST_PLAN.md) — 10 reproducible Phase 1 manual test cases.
- [PHASE_2_PLAN.md](PHASE_2_PLAN.md) — Original Phase 2 plan plus the as-built integration review and differences.
- [PHASE_4_RELEASE_TEST_PLAN.md](PHASE_4_RELEASE_TEST_PLAN.md) — 10 reproducible Windows release test cases and acceptance sign-off sheet for Phase 4.

---

*Local-first, read-only, and private by design.*
