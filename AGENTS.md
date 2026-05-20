# AGENTS.md

## Cursor Cloud specific instructions

This is an **embedded firmware** project (ESP32-C3 e-reader) built with PlatformIO. There are no runtime services, databases, or containers. The "application" is a firmware binary (`.bin`).

### Quick reference

| Task | Command |
|------|---------|
| Build firmware | `pio run` |
| Lint (format) | `./bin/clang-format-fix` |
| Static analysis | `pio check --fail-on-defect low --fail-on-defect medium --fail-on-defect high` |
| Host tests | `bash test/run_differential_rounding_test.sh` and `bash test/run_hyphenation_eval.sh` |
| Pre-PR checks | See `docs/contributing/getting-started.md` |

### Non-obvious caveats

- **Git submodule required**: The `open-x4-sdk/` submodule must be initialized (`git submodule update --init --recursive`) or the build will fail with missing library errors.
- **PlatformIO fork**: This project uses `pioarduino/platformio-core` (v6.1.19), not upstream PlatformIO. Install via: `pip install https://github.com/pioarduino/platformio-core/archive/refs/tags/v6.1.19.zip`
- **`python3.12-venv` required**: PlatformIO creates a venv at `~/.platformio/penv`. If `python3-venv` is missing, the build fails silently on venv creation.
- **`~/.local/bin` must be in PATH**: PlatformIO installs `pio` to `~/.local/bin` which may not be in PATH by default.
- **`c++` must resolve to g++ (not clang)**: Host-side tests (`test/`) compile with the system `c++` command using C++20. If `c++` points to clang without libc++ headers, the tests fail. Use `sudo update-alternatives --set c++ /usr/bin/g++-13` to fix.
- **clang-format version**: Must be version 21+. The script `bin/clang-format-fix` checks for `clang-format-21` first, then falls back to `clang-format`.
- **No hardware needed for development**: All build, lint, static analysis, and host-side tests run without physical ESP32-C3 hardware.
- **Pre-build scripts run automatically**: `pio run` triggers `scripts/build_html.py`, `scripts/gen_i18n.py`, `scripts/git_branch.py`, and `scripts/patch_jpegdec.py` as pre-build steps.
- **Build environments**: Use `pio run` (default/dev env). Other envs: `gh_release`, `gh_release_rc`, `slim`.
- **Generated files are gitignored**: `*.generated.h`, I18n generated headers (`I18nKeys.h`, `I18nStrings.h`, `I18nStrings.cpp`), and `.pio/` are regenerated at build time. Do not commit them.
