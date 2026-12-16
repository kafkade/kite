# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- SSH host key verification against `~/.ssh/known_hosts` for remote monitoring (supports hashed entries). Unknown hosts are rejected by default; a changed host key is always rejected as a possible man-in-the-middle attack
- `strict_host_key` option in `[[remotes]]` config (default `true`) to optionally accept unknown hosts on first use

### Changed

- Minimum supported Rust version increased from 1.85 to 1.95 for updated SSH and Kubernetes dependencies
- Kubernetes pod monitoring now requires Kubernetes 1.33+ with kube 5.2 and k8s-openapi 0.29
- Updated dependencies, including security fixes for TLS, SSH, cryptography, and JSON parsing

### Fixed

- SSH remote monitoring (`--features ssh`) no longer accepted arbitrary server host keys, closing a man-in-the-middle gap in the remote collector
- Restored `--features ssh` build compatibility with russh 0.66, preserving known-host verification
- Restored Docker container start/stop compatibility with bollard 0.22
- Unavailable temperature readings (including virtual NVMe sensors reporting absolute zero) are excluded instead of displayed or graphed; valid subzero readings remain supported
- Builds with Kubernetes pod monitoring enabled (`--features k8s`) now succeed

## [1.1.1] - 2026-04-18

### Changed

- Rename create from `kite` to `kite-monitor`.
- Update docs to reflect crate name change.

## [1.1.0] - 2026-04-18

### Added

- SSH remote monitoring — connect to remote Linux machines via SSH and monitor CPU, memory, disk, network, and uptime in real time
- `[[remotes]]` TOML configuration for defining remote machines with name, host, port, user, and SSH key path
- Remote monitoring panel showing a table of all remote hosts with connection status (●/○/✗), metrics, latency, and uptime
- Aggregate view in remote panel footer showing connected host count, average CPU, and total memory across all remotes
- Automatic reconnection with exponential backoff (1s → 60s) when SSH connections drop
- Lightweight agent script executed over SSH — no binary deployment needed on remote hosts
- Connection health indicator with latency measurement per host
- Color-coded connection status: green (connected), yellow (connecting), red (error), gray (disconnected)
- `ssh` feature flag for optional SSH dependency (opt-in, requires `--features ssh`)
- `remote_border` color in all 11 built-in themes and custom TOML theme files
- Remote panel visibility in "Full" and "Server" layout presets
- Remote monitoring section in help overlay
- Prometheus metrics exporter — embedded HTTP server exposing all metrics at `/metrics` in Prometheus text format
- `[prometheus]` TOML configuration with `enabled`, `port`, `bind_address`, and optional `auth_token` (bearer token auth)
- Per-core CPU, per-disk, per-interface, and per-GPU metric labels in Prometheus output
- `prometheus` feature flag for optional Prometheus dependency (opt-in, requires `--features prometheus`)
- File-based metrics logging — log system metrics to JSON Lines or CSV files on each data tick
- `[logging]` TOML configuration with `enabled`, `format` (json/csv), `path`, `rotation`, `compress`, and selectable `metrics`
- Log rotation by file size or time interval with configurable retention
- Gzip compression of rotated log files
- Default log directory at platform data dir (`$XDG_DATA_HOME/kite/logs/` or equivalent)
- Data replay mode — load a metrics log file and replay it in the TUI (`--replay <path>`)
- Replay navigation: ←/→ to step through records, Home/End to seek, Space to toggle auto-play
- Replay status indicator in the status bar showing position, total records, and timestamp
- Hardware temperature monitoring via Sensors panel showing per-component temps with color-coded thresholds (green/yellow/red) and CPU temperature sparkline history
- GPU monitoring panel with NVIDIA support via NVML — shows utilization, VRAM usage, temperature, fan speed, clock speeds, and power draw
- Multi-GPU detection with primary GPU details and device count indicator
- Adaptive layout that dynamically adds/removes the GPU & Sensors row based on panel visibility settings
- "Show GPU" and "Show Sensors" toggles in the settings menu (`m`)
- `gpu` and `sensors` fields in panel visibility configuration (TOML)
- Graceful degradation: "No GPU detected" and "No sensors detected" when hardware is unavailable
- `gpu` feature flag in Cargo.toml for optional NVIDIA NVML dependency (enabled by default)
- Battery monitoring in the status bar showing charge percentage, state (CHG/FULL), and power draw in watts
- `battery` feature flag for optional battery dependency (enabled by default; desktops show nothing)
- Theming engine with 11 built-in color themes: Default, Dracula, Gruvbox Dark, Catppuccin Mocha, Catppuccin Latte, Nord, Solarized Dark, Solarized Light, Tokyo Night, One Dark, Monokai
- Custom TOML theme file support — load user-defined themes from `~/.config/kite/themes/`
- Theme cycling in the settings menu (`m`) and `--theme` CLI flag
- Layout presets: Default, Minimal, Full, Server, Laptop, GPU Focus — each configures panel visibility in one step
- Layout preset cycling in the settings menu and `--layout` CLI flag
- Docker container monitoring panel showing name, image, status, CPU%, memory, network I/O, and block I/O for all containers
- Docker container actions: start, stop, restart via the collector API
- Auto-detection of Docker socket with graceful "Docker not available" fallback
- `docker` feature flag for optional Docker dependency (enabled by default)
- Kubernetes pod monitoring panel showing name, namespace, status, ready count, restarts, age, and node
- Namespace filtering for Kubernetes pods (all namespaces or specific namespace)
- Pod resource requests and limits display (CPU and memory)
- `k8s` feature flag for optional Kubernetes dependency (opt-in, requires `--features k8s`)
- "Show Docker" and "Show Kubernetes" toggles in the settings menu
- Docker and Kubernetes panels share a layout row (side-by-side when both enabled)
- Configurable alert rules in TOML with metric, condition, threshold, duration, and severity (info/warning/critical)
- Default alert rules for high CPU (>90%) and high memory (>90%) usage
- Alert indicator in the status bar showing active alert count and highest severity, color-coded
- Terminal bell on critical alerts
- Alert history tracking (last 100 alerts)
- Per-process disk I/O statistics (read/write bytes) shown in the process table
- Top-N process mode — cycle through All, Top 10, Top 25, Top 50 with `n` key
- Process bookmarks — pin processes to the top of the list with `b` key, shown with `*` indicator
- Project website at `kite.kafkade.com` with brand kit, downloads, and feature overview
- Light and dark theme toggle with cookie persistence
- Interactive terminal mockup showing kite's dashboard output
- Releases section with download links for all platforms (Linux, macOS, Windows)
- Package manager section (Homebrew, Cargo, Scoop, WinGet, APT, RPM, AUR, Nix — coming soon)
- Feedback section linking to GitHub issue templates for bug reports and feature requests
- Konami code easter egg (↑↑↓↓←→←→BA) activating a Matrix-style theme with falling katakana rain
- GitHub social preview image (1280×640px) with kite branding
- SVG logo in README replacing emoji header
- FUNDING.yml enabling GitHub Sponsor button (GitHub Sponsors, Ko-fi, Buy Me a Coffee, Patreon)
- Support section on website with donation links prioritizing GitHub Sponsors and Ko-fi

### Changed

- All UI panels now use theme-driven colors instead of hardcoded values
- Status bar shows active theme name
- Improved dark mode contrast — all body text now meets WCAG AA (4.5:1)
- Rebranded wordmark to lowercase `kite` to match CLI identity

## [1.0.0] - 2026-04-12

First stable release. 🎉

### Added

## [0.3.0] - 2026-04-12

### Added

- Help overlay (`?`) showing all keybindings grouped by category
- In-app settings menu (`m`) for adjusting update interval, graph symbols, and toggling panels at runtime
- Input mode system (Normal, Filtering, Help, Menu) with mode indicator in status bar
- Vim-style navigation (`j`/`k`) in process list and menus
- Force refresh keybinding (`r`)
- Status bar hint showing `? help` for discoverability

## [0.2.0] - 2026-04-12

### Added

- Interactive process table with sortable columns (PID, name, user, CPU%, memory, status, threads)
- Process tree view showing parent-child relationships with indented hierarchy
- Process search and filtering with inline filter input bar
- Process management: send signals (SIGTERM, SIGKILL, SIGSTOP, SIGCONT) and renice processes
- Confirmation dialogs for destructive actions (kill/signal) with keyboard navigation
- Process table keyboard navigation: scroll, select, sort column cycling, sort order toggle
- Process detail view showing full command line, environment, and open connections

## [0.1.0] - 2026-04-11

### Added

- Real-time CPU monitoring (total + per-core usage, frequency, load averages) with braille line graphs
- Memory and swap usage monitoring with bar gauges and history graphs
- Disk I/O rates and filesystem usage with partition bars and I/O graphs
- Network interface traffic monitoring with auto-scaling bandwidth graphs
- Interactive process table with sorting, filtering, search, tree view
- Process management: kill, signal (SIGTERM, SIGKILL, SIGSTOP, SIGCONT), renice
- Confirmation dialogs for destructive process actions
- TOML-based configuration system with CLI argument overrides
- Configurable update interval via `--interval` flag
- Customizable keybindings
- RAII terminal guard for clean exit on panic
- Event-driven async architecture with tokio
- 4-panel grid layout (CPU, memory, disk, network) + process table
- Cross-platform support (Linux, macOS, Windows)

[Unreleased]: https://github.com/kafkade/kite/compare/v1.1.1...HEAD
[1.1.1]: https://github.com/kafkade/kite/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/kafkade/kite/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/kafkade/kite/compare/v0.3.0...v1.0.0
[0.3.0]: https://github.com/kafkade/kite/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/kafkade/kite/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/kafkade/kite/releases/tag/v0.1.0
