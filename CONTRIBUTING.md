# Types of contributions

This project welcomes:

- Bug reports
- Help with answering user questions in the issue tracker
- Documentation improvements, including bring-up notes for other Kuiper
  images or board revisions
- Bug fixes
- New feature implementations within the project's scope (see *Feature
  requests*)

# Bug reports

Open an issue in the
[issue tracker](https://github.com/Monica-Constandachi_adi/datax-industrial-reference-design/issues).
To make a problem reproducible, include:

- Which node it happens on — the control panel (`RPI_T1LPSE/`) or the CN0575
  command server (`RPI_CN0575/`)
- OS and ADI Kuiper Linux image version, and the Python version
  (`python3 --version`)
- The `dtoverlay=` line in `/boot/config.txt` (or `/boot/firmware/config.txt`)
- The command line you launched with, and your config file if you used one
- The relevant lines from the app's *Activity* log, or the command server's
  stdout
- Whether the problem also happens with `--demo`

Before filing, check the *Troubleshooting (FAQ)* section of the
[README](README.md). Several things look like bugs but are intended:

- A board shows as reachable with no temperature — the CN0575 command server is
  not running, or it answered `ERR:SENSOR_FAIL`.
- Saved edits did not come back — command-line flags outrank the saved config
  file.
- Configure does nothing — it refuses to open while checks are in flight.
- ICMP checks fail on macOS or Windows — the ping helper is Linux-only by
  design.

# Feature requests

Open an issue describing the use case before writing code. The scope of this
app is deliberately narrow: board connectivity plus the CN0575 sensor node. The
servo, colour-sensor, SWIOT1L fan and ADXL355 vibration panels belong to the
full reference design app, so requests for those are out of scope here.

# Contributing documentation

- User documentation lives in [README.md](README.md); screenshots it uses live
  in `docs/`.
- Keep the README in step with the code: a new flag goes in *All options*, a
  new protocol command in *What the boards have to implement*, a new file in
  *Architecture*.
- Screenshots can be regenerated without hardware by running the app with
  `--demo` (and `--theme dark` for the dark variant).
- Submit documentation changes through a pull request, the same as code.

# Contributing source code

## Project layout

The repository is organised by deployment target: each `RPI_*` directory is
what you copy onto one Raspberry Pi. See *Architecture* in the
[README](README.md) for the role of each file.

## Development environment

- Linux, Python 3.7 or newer with `tkinter`
- `pip3 install -r requirements.txt` for the control panel's dependencies
- No hardware is needed for most UI work:
  `python3 RPI_T1LPSE/datax-industrial.py --demo`

## Conventions

- Match the style of the surrounding code, including its comment density.
- New source files start with the SPDX header used by the existing files:

  ```python
  # SPDX-License-Identifier: BSD-3-Clause
  # Copyright (c) 2026 Analog Devices, Inc.
  ```

- Colours, spacing and components come from `RPI_T1LPSE/design_system.py`.
  Read the contrast notes beside a token before changing it, and run spacing
  and radius values through `UI.dp()`.
- Keep the 3.7 floor: no syntax or standard-library features newer than
  Python 3.7.
- Keep the CN0575 command server standard-library only; `smbus2` stays an
  optional fallback.
- Changes to the TCP protocol must be made on both sides — the app and
  `cn0575_state_machine.py` — and documented in the README.

## Testing your changes

There is no automated test suite yet. Before submitting:

- Run the control panel in `--demo` mode in both light and dark themes, and
  exercise the Configure dialog.
- If the change touches networking or the command server, test it on the
  hardware described in *Getting Started* in the [README](README.md).

## Submitting changes

Create a branch, make your change, and open a pull request against `main`.
Describe what changed and how you tested it. Pull requests are reviewed by the
code owners listed in [CODEOWNERS](CODEOWNERS).

# How to nominate Trusted Committers

Trusted Committers are the owners listed in [CODEOWNERS](CODEOWNERS).
Contributors with a record of sustained, high-quality contributions can be
nominated by an existing Trusted Committer; once agreed, they are added to
`CODEOWNERS` through a pull request.
