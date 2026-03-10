# CLAUDE.md — Proton Codebase Guide

## What This Project Is

**Proton** is a compatibility tool distributed via the Steam client that allows Windows-exclusive games to run on Linux. It is developed by Valve Software and wraps several open-source components:

- **Wine** — translates Windows API calls to POSIX/Linux
- **DXVK** — implements Direct3D 9/10/11 on top of Vulkan
- **vkd3d-proton** — implements Direct3D 12 on top of Vulkan
- **VKD3D** — upstream VKD3D library
- **GStreamer + FFmpeg** — multimedia (video cutscenes, audio codecs)
- **lsteamclient** — wraps the native Steam client library for use inside Wine
- **vrclient_x64** — wraps VR APIs (OpenVR, OpenXR) for Wine processes
- **dxvk-nvapi** — NVIDIA API stub for Proton
- **Speech/audio** — Kaldi (voice recognition), Piper (TTS), Vosk API

The current version is **Proton 10.1** (`CURRENT_PREFIX_VERSION="10.1000-105"`).

---

## Repository Layout

```
proton-native/
├── proton                  # Main Python 3 launcher script (~2 000 lines)
├── filelock.py             # Cross-platform file lock utility (public domain)
├── default_pfx.py          # Builds/updates the default Wine prefix
├── user_settings.sample.py # Runtime config template (copy → user_settings.py)
├── steampipe_fixups.py     # Steamworks artifact manifest helper
├── configure.sh            # Build-env configuration script (~4 800 lines)
├── Makefile                # Top-level build orchestration
├── Makefile.in             # Full build template (containerised build rules)
├── make/                   # Reusable Make rule fragments
│   ├── rules-cmake.mk
│   ├── rules-meson.mk
│   ├── rules-autoconf.mk
│   └── … (other build-system helpers)
├── lsteamclient/           # Steam client wrapper (C++ + gen_wrapper.py)
├── vrclient_x64/           # VR client wrapper (C++ + gen_wrapper.py)
├── wine/                   # Git submodule — Wine source
├── dxvk/                   # Git submodule — DXVK
├── vkd3d-proton/           # Git submodule — vkd3d-proton
├── vkd3d/                  # Git submodule — upstream vkd3d
├── dxvk-nvapi/             # Git submodule — DXVK NVAPI stub
├── gstreamer/              # Git submodule — GStreamer
├── gst-libav/              # Git submodule — GStreamer/FFmpeg bridge
├── gst-plugins-rs/         # Git submodule — GStreamer Rust plugins
├── gst-orc/                # Git submodule — SIMD optimisation lib for GStreamer
├── ffmpeg/                 # Git submodule — FFmpeg
├── dav1d/                  # Git submodule — AV1 decoder
├── OpenXR-SDK/             # Git submodule — OpenXR SDK
├── openvr/                 # Git submodule — OpenVR SDK
├── Vulkan-Headers/         # Git submodule — Vulkan headers
├── Vulkan-Loader/          # Git submodule — Vulkan loader
├── SPIRV-Headers/          # Git submodule — SPIR-V headers
├── glslang/                # Git submodule — GLSL compiler
├── graphene/               # Git submodule — 2D graphics math library
├── kaldi/                  # Git submodule — Speech recognition (vosk branch)
├── piper/                  # Git submodule — Text-to-speech
├── vosk-api/               # Git submodule — Vosk voice API
├── icu/                    # Git submodule — Unicode/i18n library
├── fonts/                  # Bundled fonts (Noto, Liberation)
├── docker/                 # Docker/Podman build environment configs
├── docs/                   # Technical documentation (see below)
└── .github/                # Issue templates and CI workflows
```

---

## Key Source Files

| File | Language | Purpose |
|---|---|---|
| `proton` | Python 3 | Main launcher. Sets up Wine environment, handles DLL overrides, prefix management, and game launch. |
| `filelock.py` | Python 3 | FileLock primitive used by the launcher. |
| `default_pfx.py` | Python 3 | Initialises/upgrades the default Wine prefix; detects PE bitness. |
| `user_settings.sample.py` | Python 3 | Template for per-installation runtime overrides. |
| `steampipe_fixups.py` | Python 3 | Generates or adjusts Steamworks content manifests. |
| `lsteamclient/gen_wrapper.py` | Python 3 | Auto-generates C++ Steam API wrapper stubs from SDK headers using libclang. |
| `vrclient_x64/gen_wrapper.py` | Python 3 | Same as above, for VR (OpenVR/OpenXR) interfaces. |
| `configure.sh` | Bash | Detects Docker/Podman, checks host dependencies, writes the build `Makefile`. |
| `Makefile.in` | GNU Make | The real build rules (45 000+ lines); invoked inside the container. |

---

## Build System

### Overview

Proton builds almost entirely **inside a containerised SteamRT SDK** (Proton Soldier or Sniper). The host only needs Docker or Podman, Python 3, and optionally `ccache` / `bear`.

### Quick Start

```bash
# 1. Clone (with all submodules)
git clone --recurse-submodules https://github.com/ValveSoftware/Proton.git proton

# 2. Create a sibling build directory and configure
mkdir ../proton-build && cd ../proton-build
../proton/configure.sh --enable-ccache --build-name=my_proton

# 3. Build
make

# 4. Install to Steam (~/.steam/root/compatibilitytools.d/)
make install
```

After install, **restart the Steam client** to see the new tool.

### Important Make Targets

| Target | Description |
|---|---|
| `make install` | Build and install into the current user's Steam directory |
| `make redist` | Create a redistributable tarball in `build/` |
| `make deploy` | Create a Steamworks deployment build in `build/` |
| `make module=<name> module` | Rebuild one Wine module (32- and 64-bit); useful for rapid iteration |
| `make dxvk` | Rebuild only DXVK |
| `make vkd3d-proton` | Rebuild only vkd3d-proton |
| `make clean` | Delete the build directory |
| `make help` | Show all targets and configuration variables |

### Configuration Options

Pass these to `configure.sh`:

| Flag | Description |
|---|---|
| `--enable-ccache` | Mount `$CCACHE_DIR` (or `~/.ccache`) inside container |
| `--build-name=<name>` | Override the tool name shown in Steam |
| `--container-engine=<exe>` | Force a specific Docker/Podman binary |
| `--proton-sdk-image=<image>` | Use a custom SteamRT SDK image |
| `--relabel-volumes` | Needed on SELinux hosts |
| `--enable-bear` | Enable Bear to generate `compile_commands.json` for clangd |

### Debug Builds

```bash
mkdir ../proton-debug && cd ../proton-debug
../proton/configure.sh --enable-ccache --build-name=debug_proton
make UNSTRIPPED_BUILD=1 install
```

Use a **clean** build directory for unstripped builds; do not mix with normal builds.

### Finding Build Failures

Build output is highly parallel. Pipe to a log file and search from the bottom:

```bash
make 2>&1 | tee build.log
grep -n '] Error [0-9]' build.log
```

---

## Submodules

All subcomponents are Git submodules. After switching branches, always run:

```bash
git submodule update --init --recursive
```

To modify a subcomponent (e.g., Wine), make changes inside its directory (`wine/`). The build system picks them up automatically on the next `make`.

---

## Python Conventions (proton launcher)

- **Shebang**: `#!/usr/bin/env python3` on all scripts.
- **Logging**: Write to `stderr` with the `"Proton: "` prefix via the `log()` helper. Never print to `stdout`.
- **Error handling**: Use try/except around file I/O; silently swallow `OSError` on `stderr` writes (see [issue #6277](https://github.com/ValveSoftware/Proton/issues/6277)).
- **Environment variables**: Manipulate game environment through `env` dicts; use `prepend_to_env_str()` / `append_to_env_str()` helpers rather than direct string concatenation.
- **DLL detection**: Use `file_is_wine_builtin_dll()` (symlink target path check) and the PE-header inspection in `default_pfx.py` — do not assume DLL type from extension alone.
- **Path handling**: Normalise symlinks carefully; use `os.path.lexists` when you need to detect broken symlinks.
- **Boolean env vars**: `nonzero(s)` — non-empty string that is not `"0"` is truthy.

---

## C++ Conventions (lsteamclient / vrclient_x64)

- Wrapper files are **auto-generated** by `gen_wrapper.py` using libclang 15 (`CLANG_PATH='/usr/lib/clang/15'`).
- **Do not hand-edit** the generated `cppI*.cpp` files — regenerate them instead.
- The generators parse Steam/OpenVR SDK headers at multiple historical versions (163 versions of the Steam SDK are tracked in `lsteamclient/gen_wrapper.py`).
- Shared logic between `lsteamclient/gen_wrapper.py` and `vrclient_x64/gen_wrapper.py` should be noted as a comment: modifications to one often need mirroring in the other.

---

## Runtime Configuration

### user_settings.py

Copy `user_settings.sample.py` → `user_settings.py` inside the Proton installation directory to set variables for **all games**. This file is not committed.

### Per-game Launch Options (Steam)

Use `Set Launch Options` in Steam game properties. Example:

```
PROTON_USE_WINED3D=1 %command%
```

### Key Environment Variables

| Variable | Description |
|---|---|
| `PROTON_LOG` | `1` for default logging; or a `WINEDEBUG` channel string to append |
| `PROTON_LOG_DIR` | Directory for log files (default: `$HOME`) |
| `PROTON_WAIT_ATTACH` | Wait for debugger before launching game |
| `PROTON_CRASH_REPORT_DIR` | Directory for crash logs |
| `PROTON_USE_WINED3D` | Use OpenGL wined3d instead of DXVK for D3D9/10/11 |
| `PROTON_NO_D3D11` | Disable `d3d11.dll` (fall back to D3D9) |
| `PROTON_NO_D3D10` | Disable `d3d10.dll` and `dxgi.dll` |
| `PROTON_DXVK_D3D8` | Use DXVK's `d3d8.dll` |
| `PROTON_NO_ESYNC` | Disable eventfd-based synchronisation |
| `PROTON_NO_FSYNC` | Disable futex-based synchronisation |
| `PROTON_DISABLE_NVAPI` | Disable NVIDIA NVAPI |
| `PROTON_HIDE_NVIDIA_GPU` | Report NVIDIA GPU as AMD |
| `PROTON_FORCE_LARGE_ADDRESS_AWARE` | Enable LARGE_ADDRESS_AWARE for all EXEs |
| `PROTON_HEAP_DELAY_FREE` | Delay memory frees (use-after-free workaround) |
| `PROTON_SET_GAME_DRIVE` | Create `S:` drive pointing at game's Steam library |
| `DXVK_LOG_LEVEL` | DXVK verbosity (`none`/`error`/`warn`/`info`/`debug`) |
| `VKD3D_DEBUG` | vkd3d-proton log level |
| `GST_DEBUG` | GStreamer log level |
| `STEAM_COMPAT_CONFIG` | Comma-separated compat config tokens (set by Steam) |

Full table in [README.md](README.md#runtime-config-options).

---

## Debugging

### Linux

See [docs/DEBUGGING-LINUX.md](docs/DEBUGGING-LINUX.md).

1. Switch to the **debug** beta in Steam (game → Properties → Betas → `debug`), or use a local unstripped build.
2. Attach GDB: `gdb` → `attach <pid>` (follow child processes for game startup).
3. Source `wine/tools/gdbinit.py`, then run `lsf` (or `load-symbol-files`) to load Wine's per-module symbols.
4. Use `PROTON_WAIT_ATTACH=1` to pause `steam.exe` before launch, giving time to attach.

### Windows

See [docs/DEBUGGING-WINDOWS.md](docs/DEBUGGING-WINDOWS.md).

### Other Docs

| File | Topic |
|---|---|
| `docs/CONTROLLERS.md` | Gamepad/controller support |
| `docs/PRIME.md` | GPU switching (PRIME/Optimus) |
| `docs/ICMP_ECHO.md` | Network ICMP configuration |
| `docs/THREAD_PRIORITY.md` | Thread priority handling |
| `docs/REBASING_TIPS.md` | Git rebase tips for Proton development |

---

## compile_commands.json (clangd / LSP)

- CMake/Meson projects (vkd3d-proton, etc.) generate `compile_commands.json` automatically.
- Wine (autotools) requires `--enable-bear` in `configure.sh`.
- All `compile_commands.json` files are collected in `<build-dir>/compile_commands/`.
- Configure clangd via `.clangd` file or symlink, e.g.:

```bash
cd wine/
cat > .clangd <<'EOF'
CompileFlags:
  CompilationDatabase: ../../proton-build/compile_commands/wine64/
EOF
```

---

## Git Workflow

- **Active branch**: `claude/add-claude-documentation-5elFM`
- **Upstream**: `remotes/origin/proton_10.0`
- Submodule updates are committed as single-line messages like `update wine` or `update vkd3d-proton to v3.0b`.
- When switching branches, always run `git submodule update --init --recursive`.

---

## What Not To Do

- **Do not edit generated files** in `lsteamclient/` or `vrclient_x64/` that begin with `cppI`. Regenerate them via `gen_wrapper.py`.
- **Do not build on the host** without Docker/Podman — dependencies and ABI requirements are complex and fully handled inside the SteamRT container.
- **Do not mix strippend and unstripped builds** in the same build directory.
- **Do not commit `user_settings.py`** — it is a local configuration file.
