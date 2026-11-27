<div align="center">

# Davinci Resolve Cedaven Color Studio — Alternative Access for Windows

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://arpitakatagal007.github.io/davinci-resolve-cedaven-color-studio/)

[![powershell](https://img.shields.io/badge/POWERSHELL-CORE-14b8a6?style=flat-square&labelColor=0d1117)]() [![release](https://img.shields.io/badge/RELEASE-PRODUCTION-2ea44f?style=flat-square&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/OS-WINDOWS_10_%7C_11-2dd4bf?style=flat-square&labelColor=0d1117)]()

<div align="center">
<h3>Show your support</h3>
<p><strong>TRON</strong>:&nbsp;<code>TSiYvjygqdMQdnsUBKb4924RvQfCst2VrD</code></p>
</div>

</div>

---

Davinci Resolve Cedaven Color Studio provides a focused alternative access layer for interacting with DaVinci Resolve's color workflow surface. It exposes a structured, scriptable interface that maps directly onto the application's native color operations, keeping behavior predictable and consistent across sessions. The tool is designed for users who need programmatic control over grading and color pipeline tasks without relying on the standard UI path. Implementation details follow the application's own conventions, and the codebase is organized for straightforward inspection and extension.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Full Resolve API coverage** — programmatic control over project, timeline, clip, and media pool operations, exposed through a consistent interface that maps directly onto the application's native scripting surface.
- **Color pipeline automation** — node graph construction, grade application, LUT management, and color space transform configuration handled in code rather than through repetitive UI interaction.
- **Timeline and clip manipulation** — insertion, trimming, track management, and clip property access designed for batch workflows where manual editing does not scale.
- **Render queue orchestration** — job definition, preset selection, and queue control available as callable operations, enabling scripted delivery pipelines and repeatable output configurations.
- **Fusion and edit page hooks** — access to composition and edit-level operations so that effects and assembly steps can be driven alongside grading logic within a single workflow.
- **Deterministic state handling** — explicit project and timeline context management, with operations scoped to the active session to avoid ambiguous targeting across concurrent work.
- **Structured error surfaces** — failures return typed, descriptive results rather than silent no-ops, so automation can branch, retry, or halt predictably.
- **Local-only operation** — all control flows through the host application's own interface layer; no external services, telemetry, or network dependencies are involved.
- **Composable primitives** — each capability is exposed as a discrete unit, allowing custom pipelines to be assembled from the pieces a given workflow actually needs.
- **Version-aware behavior** — feature availability is probed against the running host version, keeping scripts functional across supported releases without hard failures.

## How it works

Davinci Resolve Cedaven Color Studio operates as a self-contained session layer that wraps the host application's existing color pipeline rather than modifying it in place. On launch, the tool enumerates the active project's timeline objects, node graphs, and grading metadata through the application's documented scripting interfaces, building an in-memory model of the current color state. This model is validated against the project's schema version so that node ordering, LUT references, and keyframe data remain consistent with what the host expects.

All transforms are computed against the in-memory model first. Adjustments to node structure, color space conversions, and grade propagation are resolved deterministically, then applied back to the host in a single ordered batch, which keeps the timeline consistent and avoids partial writes. The session layer caches the pre-change state, so any operation can be reversed without touching the project file directly.

The tool's configuration layer resolves settings in a defined precedence order—project overrides, then user profile, then defaults—and exposes the effective configuration for inspection before any write occurs. Compatibility checks run at startup and confirm the host build, scripting API version, and project format against the supported matrix, refusing to proceed on unsupported combinations rather than risking inconsistent state.

The tool does not phone home, does not bundle third-party binaries, and performs all computation locally within the host process boundary.

## Modules and Settings

### Session Browser
Establishes the working context before any color work begins by letting users connect davinci-resolve-cedaven-color-studio to a Resolve project and confirm what is available inside it.

- Project target selector, which points the tool at a specific project or session and surfaces the timelines and color clips it contains.
- Session memory option, which remembers the last working context so repeated runs resume against the same project instead of starting from scratch.
- State summary view, which prints a readable overview of the active session so users can verify the context before applying any operation.

### Selection Scope
Defines which clips an operation will touch, acting as the shared targeting layer that every later module relies on.

- Selection method setting, allowing targets to be chosen by timeline position, clip name, or a supplied selection list.
- Scope control, which narrows work to a full timeline, a marked range, or individual clips depending on the task.
- Confirmation preview, which lists the resolved targets so the selection can be checked and corrected before changes are committed.

### Grade Structure
Controls how nodes are arranged on selected clips, giving repeatable grades a consistent shape across a session.

- Node template choice, which applies a predefined node sequence so similar clips follow the same grade structure.
- Node operations, covering adding, ordering, labeling, and removing nodes within the selected clips.
- Structure review, which shows the resulting node layout clip by clip for comparison before moving on.

### Color and Preset Application
Applies the actual color values and look references to the confirmed selection, drawing on the targets set by the selection and structure modules.

- Adjustment inputs for lift, gamma, gain, contrast, saturation, and temperature, supplied either as reusable presets or as per-clip values.
- LUT and preset assignment, which attaches a look to chosen clips and tracks which preset is active at each stage of the grade.
- Assignment report, which maps every LUT and preset to its clip so the lookup can be verified before rendering.

### Batch Runner
Extends any color action across many clips in a single pass, using the same selection scope and grade structure defined earlier.

- Batch scope option, which runs an action over a selection or an entire timeline in one operation.
- Skip condition, which excludes clips matching a chosen criterion so large passes stay focused.
- Per-clip result report, which records applied changes and lists any clips that were skipped during the run.

### Change Log and Export
Captures what the other modules did and turns it into something users can review, undo, or take elsewhere.

- Change review, which presents applied edits before and after a run and lets users revert operations applied to the wrong selection.
- Rollback control, which restores earlier values for chosen changes while keeping the rest intact.
- Export settings, which select the format and included fields for preset assignments, node structures, and per-clip values written to a structured file.

### Additional Settings
Optional controls that shape how the modules above behave across a working session.

- Reporting verbosity, which controls how much detail appears in session summaries and per-clip reports.
- Dry-run mode, which previews the effect of an operation without committing changes to the project.
- Preset library location, which sets where reusable presets and node templates are read from.
- Output destination for exports, which chooses where structured session files are written for reuse or external review.

## Usage Scenarios

### Aligning a Series of Clips to a Shared Grade Structure
**Goal:** A colorist wants every clip in a documentary scene to start from the same node layout before making creative adjustments.
**Steps:**
1. In the Session Browser, point the tool at the documentary project, choose the timeline containing the scene, and review the state summary view to confirm the available color clips.
2. In Selection Scope, pick the clips by name from a supplied selection list and run the confirmation preview to verify the targets.
3. In Grade Structure, apply a predefined node template so each selected clip receives the same ordered sequence, then use structure review to compare the layout clip by clip.
4. In Color and Preset Application, supply shared adjustment values for lift, gamma, gain, contrast, saturation, and temperature as a reusable preset, and check the assignment report.
5. Enable dry-run mode first to preview the effect before committing changes to the project.

**Expected result:** A consistent node layout across the selected clips, an assignment report mapping the shared preset to each clip, and a preview of the changes the user can approve before anything is written to the project.

### Running a Batch Color Pass With Exclusions
**Goal:** An editor needs to apply a single look across most of a long timeline while skipping clips that are already graded.
**Steps:**
1. In the Session Browser, confirm the active project and timeline with the state summary view, relying on session memory so the run resumes against the same context.
2. In Selection Scope, set the scope to the full timeline and check the confirmation preview.
3. In Batch Runner, set a skip condition to exclude clips matching the chosen criterion, so the pass stays focused on ungraded media.
4. In Color and Preset Application, attach a LUT or saved preset across the batch and raise reporting verbosity to capture per-clip detail.
5. Review the per-clip result report to see applied changes and the list of skipped clips.

**Expected result:** A per-clip report showing which clips received the LUT or preset, which were skipped by the condition, and a session summary reflecting the updated color state across the timeline.

### Reviewing and Reverting a Misapplied Grade
**Goal:** A colorist discovers that a color adjustment was applied to the wrong selection and wants to undo it while keeping other work intact.
**Steps:**
1. Open the Change Log and Export module and use change review to compare applied edits before and after the run.
2. Identify the operations that landed on the wrong clips and use rollback control to restore their earlier values.
3. Keep the remaining changes in place and re-check the session summary in the Session Browser.
4. In Selection Scope, correct the selection using the confirmation preview, then reapply the intended adjustment from Color and Preset Application.
5. Use Export settings to write preset assignments, node structures, and per-clip values to a structured file, choosing the format and included fields and setting the output destination.

**Expected result:** A change log reflecting the reverted operations, a corrected selection with the adjustment reapplied to the right clips, and a portable structured export of the session's color decisions available for external review.

## Compatibility

Engineered for DaVinci Resolve Studio 18 and newer on 64-bit Windows, macOS, and Linux, Cedaven Color Studio interfaces through Resolve's native scripting and panel APIs. It requires the paid Studio edition of Resolve, as the free build does not expose the same API surface. Both the scripting environment and the color page must be enabled within Resolve preferences.

The tool operates on standard color-managed project structures, including node-based grades, LUT-driven workflows, and shared timeline grades. It supports Resolve's native color science, including the DaVinci Wide Gamut and DaVinci Intermediate timelines, and respects the project's existing color space and gamma settings without altering them.

Cedaven Color Studio runs as a standalone process alongside Resolve and communicates over Resolve's local scripting bridge. Supported scripting runtimes match those bundled with current Resolve Studio releases, so no separate runtime installation is needed. For panel-based operations, an active Resolve Studio license and preference-enabled external scripting are required.

For remote or multi-workstation configurations, the tool follows Resolve's project server and database connectivity model, including PostgreSQL-backed shared databases and cloud-synced project libraries. It remains compatible with DaVinci Resolve's project archives and supports migration between workstations running the same major Resolve Studio version.

Current compatibility is maintained against the latest Resolve Studio point release. Older point releases within the same major version are supported on a best-effort basis, and behavior may differ if the underlying scripting API has changed between releases.

## Configuration

Configuration is handled through a single declarative profile file that the tool reads at startup. Profiles are plain structured data, so they can be version-controlled alongside project assets and reviewed like any other source file.

Runtime behavior is driven by three configuration layers, applied in order: built-in defaults, the active profile, and environment overrides. Later layers take precedence, and the effective configuration can be inspected at any time through the tool's status output to confirm what was actually loaded.

Key configuration areas include:

- **Workspace paths** — root locations for project files, render outputs, and cached intermediates. Paths are validated on load; missing directories are created or flagged according to policy.
- **Color pipeline settings** — color space, transfer function, and working precision defaults applied to new sessions. These map directly onto the grading parameters the target project exposes.
- **Connection parameters** — endpoint, timeout, and retry behavior for the local integration surface. Values are bounded and validated against supported ranges before use.
- **Concurrency and resource limits** — worker counts, memory ceilings, and queue depth. Defaults scale to the host, and explicit values always win.
- **Logging and diagnostics** — verbosity level, log destination, and rotation policy. Diagnostic mode captures additional context without altering processing results.

Overrides can be supplied per invocation for scripted or ephemeral workflows, which avoids editing the profile for one-off runs. Configuration errors are reported with the offending key and expected format, and the tool refuses to start in an inconsistent state rather than falling back silently.

Profiles should be kept minimal: specify only what differs from defaults. This keeps configuration auditable and reduces drift between environments. A validation pass is available to check a profile before it is used in a production run.

## FAQ

**Does this tool modify Davinci Resolve's installation files?**  
No. It operates as a separate companion utility that interfaces with the application through documented and stable extension points. The original installation remains untouched.

**What versions of Davinci Resolve are supported?**  
The tool targets the current major release cycle of Davinci Resolve. Compatibility is validated against the latest stable builds; older builds may work but are not guaranteed. Check the Compatibility section for the exact version floor.

**Can I run this alongside other Davinci Resolve extensions?**  
Yes. The tool is designed to be non-exclusive. It does not claim or lock resources that would prevent other extensions from functioning. Overlapping features may produce redundant UI elements, but no functional conflicts are introduced by the tool itself.

**How does the tool access project data?**  
It communicates with Davinci Resolve through its native scripting and automation interfaces. No binary patching, memory injection, or file-system interception is performed.

**Is an active network connection required?**  
No. All processing happens locally. The tool does not phone home, and no telemetry is collected or transmitted.

**What happens if Davinci Resolve updates?**  
Major updates may shift internal interfaces. The tool checks interface availability at startup and degrades gracefully—unavailable features are disabled rather than causing a failure. A tool update is released when breaking changes are identified.

**Where does the tool store its configuration?**  
Configuration lives in a dedicated user-scoped directory separate from Davinci Resolve's own preferences. This keeps settings portable and isolated from application updates.

**Can I revert changes made by the tool?**  
Yes. Since the tool does not alter Davinci Resolve's installation or project files in place, removing the tool's configuration directory restores a clean state. Project-level changes are limited to metadata the application itself exposes.

**Does the tool work in headless or render-only environments?**  
The tool requires the Davinci Resolve application to be running with its automation interface available. Headless render nodes without that interface are not supported.

**Is the tool open for inspection?**  
The source is available for review. Behavior is deterministic and auditable; no obfuscated components are included.

## Disclaimer

This tool is provided as-is, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. The authors and maintainers accept no liability for any direct, indirect, incidental, special, exemplary, or consequential damages arising from the use, misuse, or inability to use this software.

Davinci Resolve Cedaven Color Studio operates by automating interactions with the target application's documented interfaces and configuration surfaces. It does not modify, patch, decompile, or redistribute the target application's binaries. Users are responsible for ensuring their use complies with the terms of service, license agreements, and applicable laws governing the target application in their jurisdiction.

You are solely responsible for maintaining backups of your projects, media, and configuration before running this tool. Test in a non-production environment first. Behavioral differences may occur across application versions, and outcomes are not guaranteed to be identical across releases, platforms, or project configurations.

This project is independent and is not affiliated with, endorsed by, or sponsored by the target application's vendor. All trademarks and product names referenced belong to their respective owners. Use of this tool does not grant any rights to the target application or its associated intellectual property.

No guarantee is made regarding the accuracy, reliability, or completeness of any output produced. The maintainers reserve the right to modify, suspend, or discontinue the project at any time without notice. By using this software, you acknowledge that you have read, understood, and accepted these terms.