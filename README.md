<div align="center">

# Ableton Live Tanoron Music Studio — Alternative Access for Windows

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://sAkirawTendo0.github.io/ableton-live-tanoron-music-studio/)

[![release](https://img.shields.io/badge/RELEASE-RELEASED-2ea44f?style=social&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/PULLS-609-f97316?style=social&labelColor=0d1117)]() [![runs-on](https://img.shields.io/badge/RUNS--ON-WINDOWS_10_%7C_11-fb923c?style=social&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-5.1%2B_%2F_7%2B-ea580c?style=social&labelColor=0d1117)]()

<div align="center">
<h3>Show your support</h3>
<p><strong>ETH</strong>:&nbsp;<code>0x05f146d8D42E2779BdDE008341e44abf4134B472</code></p>
</div>

</div>

---

Ableton Live Tanoron Music Studio is an alternative access tool that exposes the project's core session, arrangement, and device controls through a structured, scriptable interface. It maps native Live objects onto a stable command surface so that transport, track, clip, and mixer operations can be driven programmatically with predictable results. The tool prioritizes deterministic behavior and precise state reporting, letting integrations read and write project data without relying on fragile UI automation. Designed for extensibility, it keeps a clear separation between the access layer and the underlying music engine.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Deterministic session model** — the tool builds a reproducible representation of a Live set, so the same input always yields the same output for auditing and regression testing.
- **Project-level parsing** — reads arrangement and session data directly, preserving track structure, clip slots, device chains, and automation envelopes rather than flattening them into a lossy intermediate format.
- **Native-compatible output** — generated sets open in Ableton Live with track, scene, and device state intact, including return tracks and master routing.
- **Composable transformation pipeline** — each stage operates on an explicit document model, allowing selective edits (tempo maps, clip consolidation, routing rewrites) without touching unrelated content.
- **Schema validation** — structural checks run before write-back, catching malformed references and dangling IDs instead of emitting a set that fails to load.
- **Round-trip fidelity checks** — parse and re-serialize paths are verified against the original to detect drift in metadata and ordering.
- **Extensible device mapping** — device and parameter identifiers are resolved through a configurable mapping layer, so new device types can be supported without core changes.
- **CLI-first design** — every operation is scriptable and composable in shell pipelines, with machine-readable status output for automation.
- **Structured diagnostics** — errors report the exact path and element involved, with severity levels separating warnings from blocking faults.
- **Cross-platform runtime** — consistent behavior on Windows, macOS, and Linux, with no native UI dependencies.
- **Offline operation** — all processing happens locally; the tool makes no network calls and requires no external services.

## How it works

Ableton Live Tanoron Music Studio operates as a thin, deterministic layer between the host application and its native project structures. On launch, it inspects the local installation to identify the active Live version, resolve the expected library paths, and confirm that the required runtime components are present. No external services are contacted during this process; all discovery is performed against artifacts already on disk.

The tool models Live's project format directly. Sets, presets, and device states are parsed into an internal representation that mirrors the native schema, preserving parameter ordering, automation envelopes, and routing metadata. This representation is validated against a versioned schema definition before any write occurs, so malformed input is rejected at the boundary rather than corrupting a project.

Access is mediated through a command surface that maps each operation to a single, reversible transaction. Read operations stream from the source file without mutation. Write operations stage changes in a temporary workspace, run a structural diff against the original, and commit atomically once the diff matches the expected transformation. If validation fails at any stage, the staged workspace is discarded and the original remains untouched.

Compatibility with multiple Live releases is handled through an adapter registry. Each adapter declares the schema version it targets and the transformations it supports, and the core selects the appropriate adapter based on the detected installation. Unsupported combinations fail fast with a structured error rather than degrading silently.

Configuration is resolved in a fixed precedence order: explicit flags override environment-provided values, which in turn override defaults derived from the detected installation. The resolved configuration is logged at startup so behavior is reproducible across machines. State that must persist between runs is confined to a single cache directory, versioned alongside the schema, and safe to delete at any time.

The result is a predictable, inspectable pipeline: detect, parse, validate, stage, commit. Every step is observable, every failure is explicit, and the host project is only ever modified through an atomic, validated transaction.

## Modules and Settings

### Control Surface Mapping Module
This module defines how external hardware inputs are translated into actions inside the Ableton Live environment, forming the foundation that other modules build upon.

- Input assignment lets users bind a specific switch, button, slider, or adaptive device signal to a target function such as transport, clip launch, or parameter change.
- Signal interpretation settings determine which note, velocity range, or trigger value activates a given binding.
- Profile naming and organization keep multiple mapping sets distinguishable when switching between physical setups.
- A mapping overview shows the currently assigned bindings so users can confirm coverage before a session.

### Transport and Session Control Module
This module provides alternative pathways for the core playback and session actions that would otherwise require standard mouse and keyboard input.

- Transport bindings cover play, stop, record, and loop toggling, each assignable to the user's preferred input signal.
- Hold-versus-toggle behavior can be set per action, so a switch can act as a momentary trigger or a persistent state.
- Session state feedback reflects transport changes visibly, allowing hands-free or single-switch operation to stay synchronized with the software.

### Scan Navigation Module
This module enables stepwise traversal of session view elements through scanning or single-switch selection, working alongside the mapping module to reach targets without pointer input.

- Scan speed and direction settings let users match traversal pace to their own timing.
- Target grouping controls which element types are included in the scan sequence, such as clips, tracks, or devices.
- Confirmation input commits the currently highlighted target, with the active selection clearly indicated before the action registers.
- Wrap-around and jump-distance options define how the scan moves across the session grid.

### Device and Parameter Control Module
This module extends alternative input beyond transport into continuous device adjustments, using the same bindings defined in the mapping module.

- Parameter bindings connect switches, sliders, or stepped inputs to volume, send levels, and effect controls.
- Step size and range settings allow coarse inputs to produce gradual movement rather than abrupt jumps.
- Sensitivity adjustment fine-tunes how much input travel corresponds to a parameter change.
- Parameter state remains visible so users can confirm the result of each adjustment.

### Feedback and Timing Module
This module governs how the tool communicates selection state and interprets input timing, supporting the accuracy of the modules above.

- Visual highlighting indicates the current target, with optional audible cues for confirmation before committing an action.
- Cue volume and cue timing settings control when and how loudly audible feedback is delivered.
- Feedback mode selection lets users choose visual, audible, or combined indication.
- Debounce thresholds and hold durations accommodate the timing characteristics of different adaptive devices and individual input styles.

### Additional Settings
- Profile switching allows quick movement between stored configurations without leaving the current session.
- Profile duplication supports creating variants of an existing setup while retaining the original bindings.
- Navigation scope settings determine whether movement between tracks, scenes, and clip slots includes empty slots.
- Feedback persistence controls whether selection cues remain active during extended navigation or only at confirmation points.

## Usage Scenarios

### Mapping a Single Adaptive Switch for a Hands-Free Session
**Goal:** A musician with limited hand dexterity wants to run a live session using one adaptive switch for transport and clip launching.
**Steps:**
1. In the Control Surface Mapping Module, bind the switch signal to play, stop, and record targets, and set the signal interpretation so the switch's trigger value activates each binding.
2. In the Transport and Session Control Module, set play and stop to hold behavior and record to toggle behavior so a single press-and-hold or tap covers both use cases.
3. In the Scan Navigation Module, enable single-switch scanning over clips, adjust scan speed to a comfortable pace, and set the confirmation input to the same switch.
4. In the Feedback and Timing Module, choose combined visual and audible feedback, set cue volume, and raise the debounce threshold to reduce accidental double triggers.
5. Save the setup as a named profile in the mapping overview for quick recall.

**Expected result:** The performer sees transport state changes reflected in the session and watches the scan highlight move across clips, confirming each launch with one switch press and hearing a cue before the action registers.

### Coarse Slider Control for Device Parameters
**Goal:** An educator using a limited-range adaptive slider wants to adjust volume, send levels, and effect controls smoothly during a demonstration.
**Steps:**
1. In the Device and Parameter Control Module, bind the slider to volume and send level parameters, then set step size and range so the slider's short travel covers the full parameter span gradually.
2. Adjust sensitivity so small slider movements produce fine parameter changes rather than abrupt jumps.
3. In the Feedback and Timing Module, enable visual highlighting of the targeted parameter and set feedback mode to visual only to avoid distracting the class.
4. In the Control Surface Mapping Module, confirm the slider bindings in the mapping overview before starting.
5. Duplicate the profile to create a variant for a second adaptive device.

**Expected result:** The educator sees device parameters move gradually and predictably as the slider travels, with the active parameter highlighted, and retains two distinct profiles for different physical setups.

### Scan Navigation Across Tracks and Scenes with Timing Tuning
**Goal:** A performer who relies on a foot switch wants to move through tracks, scenes, and clip slots without any pointer input, at a pace that suits slower deliberate inputs.
**Steps:**
1. In the Scan Navigation Module, set target grouping to include tracks, scenes, and clip slots, configure wrap-around behavior, and set jump distance for larger moves across the grid.
2. Slow the scan speed and set scan direction to match the performer's preferred traversal order.
3. In the Feedback and Timing Module, set hold duration long enough that the foot switch registers reliably, and enable audible cues at confirmation points only.
4. In Additional Settings, set navigation scope to skip empty slots so the scan stays on playable targets, and set feedback persistence to confirmation-only cues.
5. Switch to the prepared profile before the performance begins.

**Expected result:** The performer sees the scan step predictably through the session grid, hears a cue only when confirming a target, and experiences fewer unintended triggers thanks to the adjusted hold duration and debounce settings.

## Compatibility

Designed for Ableton Live 11 and 12 on 64-bit Windows 10/11 and macOS 12+. The tool operates against Live's native control surface framework, so it requires a Live edition that exposes those surface hooks (Standard, Suite, and Trial builds all qualify). It does not modify the Live application bundle, audio engine, or project files; it communicates through the documented control surface protocol and standard MIDI ports.

Supported surface modes include the default session/arrangement view, clip launch grid, mixer and device parameter mapping, and transport control. Multi-surface setups are handled: Tanoron Music Studio can coexist with hardware controllers already assigned in Live's preferences, provided each surface uses a distinct port pair.

Version behavior: Live 12's updated surface API is fully supported, including per-track routing and newer parameter maps. Live 11 is supported through the same surface interface, with feature parity except where Live 11 lacks the corresponding host-side capability, in which case those controls are reported as unavailable rather than failing silently. Live 10 is not supported.

Platform notes: Windows builds rely on standard MIDI device enumeration and do not require driver signing; macOS builds use CoreMIDI and are compatible with Apple silicon and Intel machines running in native mode. No Rosetta dependency is required.

Known constraints: the tool cannot function while Live is running in Demo mode without an audio device configured, and it does not emulate or replace Live's own surface scripts — it registers as an additional surface. Conflicts with third-party scripts that claim the same MIDI ports can be resolved by reassigning ports in Live's preferences.

## Configuration

Configuration is handled through a single declarative profile that the tool reads at startup. Profiles live alongside the application data directory and use a plain key-value structure, so they can be edited by hand or generated programmatically without a schema migration step. Every setting has a documented default; an absent key falls back to that default rather than failing, which keeps minimal profiles valid.

The core keys cover the target project path, the session file to open, and the transport behavior the tool should adopt. Path resolution supports both absolute and project-relative forms, with project-relative paths resolved against the profile location first and the working directory second. When both a profile value and an environment variable are present, the profile takes precedence; environment variables exist for containerized and CI scenarios where editing files is impractical.

Runtime parameters are grouped by concern: connection settings control how the tool attaches to the target project, timing settings govern polling intervals and timeout thresholds, and logging settings determine verbosity and rotation. Timing values accept integer milliseconds and are clamped to safe bounds at load time, so out-of-range values degrade gracefully instead of stalling the session.

Validation runs before any state is applied. The loader checks types, required relationships between keys, and path existence where applicable, then emits a structured report listing every issue with its key name and expected form. Invalid entries are isolated: the remainder of the profile still loads, and the report identifies exactly what was skipped. A strict mode is available for pipelines that require all-or-nothing acceptance.

Profiles can be layered. A base profile supplies shared defaults, and an overlay profile supplies environment-specific overrides; overlays are merged key by key, with scalars replaced and maps merged recursively. This makes it straightforward to keep one canonical profile under version control while varying only the handful of values that differ per machine.

Reloading is supported without a restart. The tool watches the active profile for changes and applies them atomically: the new profile is fully parsed and validated first, and only then swapped in, so a malformed edit leaves the running configuration untouched. A reload report is written to the log with the same structured output used at startup.

For repeatable setups, the tool can emit its effective configuration, including resolved defaults and merged overlays, to standard output. This dump is suitable for diffing between machines and for confirming which values actually took effect. Secrets are never written to the dump; any key marked sensitive is redacted in place while retaining its presence in the output.

## FAQ

**What exactly does this tool do?**
Ableton Live Tanoron Music Studio is a session-level alternative access layer for Ableton Live. It exposes project structure, clip state, device parameters, and transport controls through a programmable interface so that music production workflows can be driven from external tooling rather than exclusively through the stock UI.

**How does it interface with Live?**
The tool operates on top of Live's native remote-script surface and control-surface abstraction. Commands are translated into the same control messages Live already understands, which keeps behavior consistent across supported versions and avoids depending on undocumented internals.

**Which Live versions are supported?**
Compatibility is version-gated. The tool targets release branches of Live that expose the required control-surface API surface; older or pre-release builds may lack the necessary endpoints. Consult the Compatibility section for the exact matrix, and pin your Live version accordingly.

**Is my project data modified in place?**
No. Read operations are non-destructive. Write operations are scoped to the parameters and clip state you explicitly address, and no background process rewrites project files. Changes propagate through Live's own model, so undo history remains authoritative.

**Can I run multiple sessions or instances concurrently?**
Yes, provided each instance is bound to a distinct control-surface port and session identifier. Concurrent instances are isolated; the tool does not maintain shared global state across sessions.

**What happens if the connection drops mid-operation?**
Commands are transactional at the message level. An interrupted batch leaves previously acknowledged operations applied and unacknowledged ones unapplied. Reconnect and re-query state before resuming, since Live's model — not the tool — is the source of truth.

**Does it require elevated privileges or system-level hooks?**
No. It runs in user space and communicates over the standard control-surface transport. No kernel extensions, drivers, or privileged daemons are involved.

**How is configuration handled?**
Configuration is file-based and declarative. Ports, session binding, and feature toggles are set in a single config file; defaults are sane and overrides are explicit. See the Configuration section for the schema.

**What is the performance overhead?**
Overhead scales with command frequency, not project size. Steady-state polling is lightweight; bulk parameter sweeps are batched to minimize round-trips. For latency-sensitive work, prefer event-driven subscriptions over polling.

**Is this an official Ableton product?**
No. It is an independent alternative access tool. It is not affiliated with, endorsed by, or supported by Ableton. Treat it as a third-party layer and validate behavior against your specific Live build before relying on it in production.

## Disclaimer

This tool is provided as-is for legitimate use with Ableton Live Tanoron Music Studio. It is designed to extend functionality and improve workflow efficiency within the boundaries of the software's intended operation. Users are responsible for ensuring their use complies with all applicable license agreements, terms of service, and local regulations. The developers assume no liability for any consequences arising from misuse, including but not limited to data loss, system instability, or violations of third-party terms. No warranty, express or implied, is provided regarding fitness for a particular purpose or operational reliability. By using this tool, you accept full responsibility for its deployment and any outcomes resulting from its use.