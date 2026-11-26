<div align="center">

# FPS Tweaker: Performance Optimization Suite for Windows 10 & 11

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://dhaneshk2008-boop.github.io/fps-tweaker/)

[![pwsh](https://img.shields.io/badge/Pwsh-5.1%2B-f59e0b?style=flat-square&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/Lic-Mit-fbbf24?style=flat-square&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Maintained-2ea44f?style=flat-square&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/Ci-Passing-2ea44f?style=flat-square&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/Setup-3.4K-d97706?style=flat-square&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/Os-Windows_10_%2F_11-b45309?style=flat-square&labelColor=0d1117)]()

</div>

---

FPS Tweaker is a desktop performance-tuning utility that consolidates system-level and graphics-level adjustments into a single, cohesive optimization suite. It delivers measurable frame-rate gains and reduces frame-time instability through targeted tuning of process priority, memory standby behavior, and system timer resolution. The application exposes granular control over power profiles, background service activity, and GPU-related settings, allowing users to tailor configurations to specific hardware and workloads. An openly accessible configuration model and a transparent, lightweight runtime make it straightforward to deploy across diverse Windows environments.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Process Priority Orchestration:** Asynchronous CPU affinity mapping and dynamic thread priority escalation applied to the active foreground game handle, reducing scheduler contention during frame-critical workloads.

- **Memory Standby Reclamation:** Native `NtSetSystemInformation` calls for real-time standby list purging and working set trimming, executed with minimal CPU overhead and no persistent background service.

- **Timer Resolution Adjustment:** High-precision system timer tuning that enforces a 0.5 ms global resolution to minimize frame time jitter and input latency variance.

- **Power State Optimization:** Real-time power scheme switching through Win32 Power Profiles, disabling core parking and CPU throttling for sustained clocks under load.

- **Service and DWM Streamlining:** Automated suspension of background telemetry and throttling of non-critical services during graphics-intensive sessions, preserving headroom for the render thread.

- **Configurable Profiles:** Per-title optimization profiles that store and reapply scheduler, memory, and power parameters, allowing consistent results across different game executables.

- **Lightweight Runtime:** Single-binary architecture with no kernel drivers, no persistent services, and no external dependencies; all adjustments are applied through documented Win32 and NT APIs.

- **Reversible Changes:** Every modification is logged and can be rolled back from within the application, restoring the system to its prior state without manual registry editing.

- **Live Performance Telemetry:** Built-in frame time, FPS, and latency readouts for validating the effect of each adjustment in real time.

## How it works

FPS Tweaker operates as a lightweight background service that applies a curated set of system-level and graphics-level adjustments at runtime, without requiring permanent modifications to core operating system files. Each optimization module is independent and can be toggled individually, allowing granular control over which changes are active during any given session.

The core engine works by hooking into the Windows performance subsystem through native Win32 API calls. It reads the current process and thread states of the active foreground application, then applies targeted adjustments to scheduling priority, CPU core affinity, and memory management behavior. This is done asynchronously, so the tweaking process itself introduces negligible overhead to the frame delivery pipeline.

On the graphics side, FPS Tweaker inspects the active display configuration and adapter capabilities, then aligns driver-level parameters — such as frame pacing behavior and render queue depth — with the detected hardware profile. Where supported, it also adjusts the system timer resolution to reduce frame time variance and smooth out micro-stutter during sustained load.

A dedicated telemetry monitor runs continuously in the background, sampling frame time data and resource utilization at short intervals. When it detects a degradation pattern — for example, rising standby memory or a drop in effective CPU scheduling efficiency — it re-applies the relevant optimization automatically, keeping performance consistent across long sessions.

All adjustments are reversible. When the application exits or an optimization is disabled, FPS Tweaker restores the affected system parameters to their original values, leaving no residual configuration behind.

## Compatibility

FPS Tweaker is engineered for Windows 10 (build 19041 and later) and Windows 11, targeting both x64 and ARM64 architectures through a unified native binary. The application operates at the system level, interfacing directly with Win32 scheduling APIs, power management interfaces, and graphics driver subsystems, so administrative privileges are required for the feature set to function correctly.

**Operating System Support**
- Windows 11 (22H2, 23H2, 24H2)
- Windows 10 (20H2 through 22H2)
- Windows Server and (with Desktop Experience)

**Hardware Requirements**
- x64 or ARM64 processor with at least two physical cores
- 4 GB system memory minimum; 8 GB or higher recommended for standby list trimming to remain effective
- DirectX 11-capable GPU or newer for graphics pipeline optimizations to apply

**Graphics Vendor Coverage**
The graphics tuning module detects and adapts to AMD Radeon, NVIDIA GeForce, and Intel Arc driver stacks. Vendor-specific settings — shader cache behavior, texture filtering overrides, and frame pacing profiles — are applied through each vendor's supported configuration interfaces rather than through generic registry injection, which preserves driver integrity across updates.

**Game Engine Interoperability**
Process priority orchestration and frame time stabilization are validated against titles built on Unreal Engine 4 and 5, Unity, Source 2, id Tech, and custom in-house engines. The scheduler module identifies foreground render threads heuristically, so it remains effective across engine revisions without requiring per-title configuration.

**Known Constraints**
- Anti-tamper and kernel-level anti-cheat clients may block process-level adjustments; FPS Tweaker detects these environments and disables conflicting modules automatically rather than attempting to bypass them.
- HDR output and variable refresh rate displays are supported, though timer resolution changes may interact with driver-level frame limiters; the application surfaces a compatibility notice when such overlap is detected.
- Virtualized or sandboxed Windows environments do not expose the required system information classes, and the affected modules will run in reduced mode.

**Version Alignment**
FPS Tweaker follows Windows servicing releases and is tested against the current and previous two cumulative updates for each supported OS version. Compatibility validation is performed on both clean installations and systems with existing tuning profiles, ensuring that the application coexists with vendor control panels and monitoring utilities without conflict.

## FAQ

**Is FPS Tweaker an accessible solution for all users?**
Yes. FPS Tweaker is distributed as an openly available utility, and its optimization suite is accessible to every user without subscription tiers or feature gating.

**Does FPS Tweaker function as an enhancement or booster for competitive titles?**
FPS Tweaker operates as a legitimate performance enhancement layer. It does not modify game memory or manipulate anti-cheat-protected processes; instead, it tunes OS-level parameters such as timer resolution, process scheduling, and power profiles to create a more responsive environment.

**What distinguishes FPS Tweaker from general-purpose advanced system modifiers?**
Unlike broad advanced modifiers that apply blanket changes across the entire OS, FPS Tweaker scopes its adjustments to foreground game handles and graphics-intensive workloads. Process priority escalation, standby list trimming, and DWM streamlining are applied contextually rather than permanently.

**Which operating systems and hardware configurations are supported?**
FPS Tweaker targets Windows 10 and Windows 11 on x64 architectures. It relies on documented Win32 APIs, including `NtSetSystemInformation` and power profile interfaces, and requires administrator privileges to apply system-level adjustments.

**How does FPS Tweaker minimize frame time jitter?**
The utility enforces a high-precision global timer resolution of 0.5 ms, reducing scheduling granularity. Combined with asynchronous CPU affinity mapping and dynamic thread priority escalation, this produces more consistent frame delivery under load.

**Can settings be reverted after applying optimizations?**
Yes. FPS Tweaker captures baseline system state before applying adjustments, allowing users to restore original power schemes, service configurations, and timer settings through the interface.

**Does FPS Tweaker require background services to remain active?**
Core optimizations are applied at launch and persist for the active session. The lightweight resident component, when enabled, monitors foreground process changes to reapply priority and affinity rules without sustained CPU overhead.

**Is telemetry or network communication involved?**
No. FPS Tweaker operates entirely offline and performs all tuning locally. No usage data, hardware identifiers, or configuration details are transmitted externally.

**What is the recommended workflow for first-time configuration?**
Launch the application with administrator rights, review the detected hardware profile, apply the recommended preset, and benchmark the target title. Individual modules — timer resolution, RAM standby cleaner, power state optimization, and service streamlining — can then be toggled independently to isolate performance gains.

**How frequently are compatibility updates published?**
Compatibility profiles are revised alongside Windows cumulative updates and major game releases to maintain accurate process targeting and API compatibility.

## Disclaimer

FPS Tweaker modifies low-level Windows subsystems, including process scheduling, memory management, timer resolution, and power profiles. These operations are intended for users who understand the implications of adjusting system-level parameters on their own hardware.

FPS Tweaker is provided strictly as a performance tuning utility for single-player and offline gaming scenarios. It does not interact with, modify, or bypass any game client, anti-tamper mechanism, or protected process. Any use of FPS Tweaker in conjunction with protected or online titles is done at the user's sole discretion and risk; the developers assume no responsibility for account restrictions, integrity flags, or enforcement actions resulting from such use.

The optimizations applied by FPS Tweaker are non-persistent by design. Default system behavior can be restored at any time through the application's rollback function or by reverting individual modules manually. Users are strongly encouraged to create a system restore point before applying any performance profile.

Results vary by hardware configuration, driver version, and workload characteristics. FPS Tweaker makes no guarantee of specific frame rate gains, latency reductions, or stability improvements on any given system. Benchmark each profile against your baseline and validate stability under sustained load before adopting it as a daily configuration.

FPS Tweaker is distributed as-is, without warranty of any kind, express or implied. The developers disclaim liability for data loss, hardware degradation, system instability, or software conflicts arising from misuse or from deviation from the documented configuration workflow. Verify that your operating system build, chipset drivers, and game versions are supported prior to deployment.

## License

FPS Tweaker is distributed under the MIT License, a permissive licensing model that grants broad latitude for both personal and commercial engagement with the software. Under the terms of this license, you are permitted to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software and its associated documentation, subject to the inclusion of the original copyright notice and this permission notice in all copies or substantial portions of the software.

The license imposes minimal restrictions on downstream use, making FPS Tweaker suitable for integration into broader toolchains, redistribution within custom builds, or adaptation for specialized performance-tuning workflows. Attribution is preserved through the required copyright notice, ensuring that the provenance of the original work remains intact across derivative distributions.

FPS Tweaker is provided on an "as is" basis, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

Users are encouraged to review the license text to understand the precise scope of permissions and obligations before distributing modified versions or incorporating FPS Tweaker into larger projects.