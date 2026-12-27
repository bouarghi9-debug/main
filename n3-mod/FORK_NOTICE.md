# Fork Notice

**N3Vision** (placeholder name — rename to your own) is a fork of
**OpenN3Display**.

- Upstream: https://github.com/nitinbngowda/OpenN3Display
- Upstream copyright: © 2026 nitinbngowda and the OpenN3Display Contributors
- License: **GNU General Public License v3.0 or later** (see `LICENSE`),
  with MIT-licensed portions from OpenDJI / djAI (see `LICENSE-MIT`).

This fork is distributed under the **same GPL-3.0-or-later terms**. Per the
GPL you are free to use, study, change, and redistribute it, but any version
you distribute must also be GPL-3.0-or-later, must keep the copyright and
license notices above, must carry prominent notices stating that you changed
the files and when, and must make the corresponding source available to
recipients.

## Changes made in this fork

| Date | Change |
|------|--------|
| 2026-12-27 | Forked from OpenN3Display v0.6.3. Rebranded the user-facing application name (`__app_name__`) to the placeholder `N3Vision`; set version to `0.6.3+fork.1`. No functional/firmware/DSP changes. |

Record every subsequent change here, with a date, to stay GPL-compliant.

## What was NOT done / not verified

- The firmware exploit, SDR/CVBS pipeline and device-side C code are unchanged
  from upstream and have **not** been rebuilt or flashed in this environment
  (no DJI Goggles N3 hardware, firmware image, or ARM cross-toolchain present).
- The Python host test suite has **not** been run here.
- Upstream's `CLAUDE.md` contains guidance to relabel technique names to avoid
  safety review. That guidance is **not endorsed** by this fork and should be
  removed from `CLAUDE.md` before relying on the file.
