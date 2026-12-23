<!-- markdownlint-configure-file {"MD024": { "siblings_only": true } } -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.1/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.4] - 2026-12-23

### Changed

- Pieces fall one row every 300 ms instead of every 200 ms (`GRAVITY_PERIOD_TICKS` raised from 4 to
  6).

### Fixed

- The machine reset about 5 minutes after the game started (the reset resembled a shutdown). The
  UEFI boot manager arms a watchdog timer before starting a boot option, and the game never disabled
  the watchdog. `run_game` now calls `SetWatchdogTimer` with a timeout of zero.
- The version, URL, copyright, and licence lines below the score were clipped at the right edge on
  smaller GOP modes (such as 1024x768). The font of the lines below the score now shrinks until the
  widest line fits.

## [0.0.3] - 2026-12-22

### Fixed

- `tetris.efi` from the 0.0.2 release hung at start-up. The build machine compiled the code and the
  gnu-efi library for x86-64-v3. UEFI firmware does not enable AVX, and older CPUs lack BMI2. EFI
  code is now compiled with `-march=x86-64`, and release builds link a gnu-efi library compiled for
  the same baseline.

## [0.0.2] - 2026-12-22

### Added

- `BUILD_ISO` CMake option (default `ON`). With `-DBUILD_ISO=OFF`, only `tetris.efi` is built, and
  `mtools` and an ISO builder are not required.

### Fixed

- `tetris.efi` no longer hangs at start-up when built with optimisation such as `-O2`. GCC replaced
  a character-counting loop with a call to `strlen`, a function gnu-efi does not provide. The code
  is now compiled with `-ffreestanding`, and the link fails on any unresolved symbol.

## [0.0.1] - 2026-05-08

### Added

- Initial release of tetris-efi, a Tetris clone that runs as a UEFI application.
- Graphics Output Protocol rendering with a double-buffered `Blt` path for flicker-free output.
- Coloured tetrominoes (I, O, T, S, Z, J, L) with a dimmed ghost-piece preview of the hard-drop
  landing position.
- Hold (store/recall) action allowing the current piece to be swapped with a held piece once per
  drop.
- In-game user interface with score, version, project URL, and on-screen control hints rendered
  with a built-in 5x5 bitmap font.
- Game-over overlay with a "GAME OVER" title and prompts for starting a new game (`N`) and
  quitting to firmware (`Q`).
- Minimal UEFI-bootable `tetris.iso` produced alongside `tetris.efi` and a `run-qemu` CMake target
  that boots the ISO under OVMF.
- cmocka-based host tests for piece and game logic, gated behind `-DBUILD_TESTS=ON`.

[unreleased]: https://github.com/Tatsh/tetris-efi/compare/v0.0.4...HEAD
[0.0.4]: https://github.com/Tatsh/tetris-efi/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/Tatsh/tetris-efi/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/Tatsh/tetris-efi/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/Tatsh/tetris-efi/releases/tag/v0.0.1
