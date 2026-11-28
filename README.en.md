# EcoClock-rs Web

> [🇫🇷 Français](README.md) · 🇬🇧 English (summary)

Web configurator (React + Vite) for a Rust Windows underclocking utility.  
Builds, compares and exports power profiles; the embedded Rust crate applies them via documented Windows APIs, no kernel driver.

## Features

- 5 profiles (eco-productivity, silence, gaming, active standby, stock) with before/after comparison.
- Export `profiles.toml` matching the Rust crate schema (`ProfileStore`), with migration of legacy boolean files.
- Standalone `.ps1` script: applies the profile, saves the active power plan and can restore it (`-Restore`).
- Safety audit before apply, adaptive matrix on 7 situations, Win32 call log.
- Capability detection: a setting refused by Windows is counted and announced, never silently ignored.
- Multilingual UI FR / EN / IT / DE.

## Measured vs modeled

The UI shows projections, not readings. See the French README for the full table. Temperatures/power/cost are modeled; power-plan values written and read back are measured.

## Download

Binaries in [releases](https://github.com/Roger364/ecoclock-rs-web/releases): GUI exe, crate zip, SHA256SUMS.  
The binary is unsigned (SmartScreen warning expected).

## Full documentation

Detailed documentation (limits, measurements, structure) is in French in [README.md](README.md).
