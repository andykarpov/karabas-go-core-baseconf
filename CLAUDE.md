# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

ZX Evolution BaseConf (NedoPC) on the Karabas Go, Mini and Mini G boards: Xilinx Spartan-6 XC6SLX25-2, ISE 14.7 (XST). The port is by Sergei Lemeshev (lordamot), made in his workspace karabas-forge (closed after the move, lordamot/karabas-forge#1) and moved here on 2026-10-31. `src/` started as the output of the forge `prepare` for build 26102806 (the patched sources of zxevo.pentevo, karabas-go-core-tsconf and karabas-go-modules) with the paths of this repo: no generator any more, the files are edited directly. `docs/sources.md` lists the origin of every path and the changes made to the shared sources; `docs/forge/` is the archive of the forge core directory (plans, problems, tests, the flow `tools/forge.py`); its paths and commands refer to the forge workspace.

Keep the authorship: `README.md` / `README.ru.md` name the author of the port and the upstream authors and licenses (GPL-3.0-or-later; TS-Conf parts MIT, `docs/licenses/`; the ROMs keep their own terms). Keep both READMEs in step with the OSD of `core*.json`.

## Related repositories (siblings in `..`)

- `karabas-go-modules` (submodule `modules/`, master): the shared modules come from it unchanged (`kg_osd_overlay` with `V_OFFSET_IN`, modules #19; the HDMI of the Mini boards `kg_hdmi_ft`, modules #20).
- `karabas-go-core-tsconf`: the origin of `src/rtl/{T80,sound,vg93,mcu}` and of the board wrappers.
  The CPU is z80-silicon (`src/rtl/z80-silicon`, a copy of the one of TS-Conf: `gen_cen.py` makes `z80_silicon_cen.v`, `z80s_t80pa.v` the ports of T80pa; its tests are `src/sim/run_z80s_sim.sh` of TS-Conf; `` `define BASECONF_T80PA `` builds T80pa). The OSD item Tape monitor (index 19) mixes the tape in and MIC through `kg_tape_monitor` of modules.
- `karabas-go-firmware`: no firmware change is needed (EVO RTC mode `rtc_mode` 2, burst caps with `BURST_MAX_MHZ` 32 on Mini G, 0 (16 MHz) on Go / Mini, as in TS-Conf: the 16 entry ROM queue of `baseconf_storage` drains faster than a burst fills it, `BURST_READY` stays 1).
- `karabas-go-tools`: `make_core.py` (`src/make_core.py` is a symlink to `../../karabas-go-tools/make_core/make_core.py`) packs `core.json` (one file for all boards: the common keys, `boards` for what differs; kgo2, karabas-go-tools `docs/kgo2.md`) into `baseconf.kg` (`make <board>-core`: `make_core.py core.json baseconf.kg --boards <board>` puts that board's bitstream in).

## Build

- `cd src && make` builds the three boards (`make go`, `make mini`, `make minig`; steps `<board>-xst`, `-impl`, `-core`; `make <board>-report`). The Mini boards also need `make <board>-coremode` (trce without the FT mode constraints of HDMI, `pcf_core.py`).
- `src/Makefile` is that of the other cores (TS-Conf): map / par `-ol high`; cost table `-t 2` on the Go, `-t 3` on Mini G (since 26110201), `-t 4` on Mini (`-t 3` since the OPL4, 26111801: with `-t 2` its router did not finish; `-t 4` since 26112003: with `-t 3` the router stood in phase 4 for over an hour; `-t 1` since 26123001: `-t 4` did not finish in 35 minutes) (`MAP_T_<board>`); LUT combining `-lc area` on Mini (since 26110104) and Mini G (since the OPL4) (`MAP_LC_<board>`). Build 26102806 of forge (commit `50177ec`) used other options, so its bitstreams are not reproduced any more.
- Inputs per board: `karabas_<board>.prj`, `.xst` (defines `HW_ID1` Go, `HW_ID2` Mini, `HW_ID2 HW_ID3` Mini G), `.ucf`, `.ut`. The board code is under `` `ifdef HW_ID1 `` in `baseconf.v` and the video, and in the tops `karabas_<board>_top.v` (after those of TS-Conf). Every Mini / Mini G top must drive `FT_CLK_OUT` (8 MHz).
- `kg_mcu2` `RTC_FIFO_AW` 6 (build 26123001): 64 CMOS writes wait for the firmware (8 before). `src/tools/mktop_go.py` no longer runs (its replacements do not match the Mini G top since the BTN2 NMI change): edit `karabas_go_top.v` by hand with the Mini G one.
- Builds take 10..30 minutes: run them in the background, one board at a time, do not edit RTL while XST runs, and do not build all boards without need. The Mini builds use 96-98 % of the slices.
- The `.bin` and `.kg` files are committed as the release.
