# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this directory.

## What this is

`LSR-data/` is an archive of the real-time laboratory software suite from the NEI Laboratory of Sensorimotor Research (LSR). It was mirrored from the old LSR FTP site and `datashare.nei.nih.gov`. Nothing here is built or run from this repo. The directories are **distribution bundles and documentation** for software that targets QNX, Linux, SGI, Sun, and Windows.

The suite is a family of tools around one system, **REX**. The tools are separate packages, and they share data formats and one license.

| Dir | Tool | Role |
|---|---|---|
| `rex/` | **REX** | Real-time data acquisition and experiment control. Runs on QNX (4.25 → 6.5.0 SP1, plus RTP) and, from 8.2, on real-time Linux. Experiments are written in the **Spot** state-set language. **Rebel** is the experiment builder. |
| `dex/` | **Dex** | Offline extraction, alignment, rasters and reports from REX data files. Its engine also runs inside REX as the online raster display. Authored by J. McClurkin. |
| `mex/` | **MEX** | Real-time multi-unit spike sorter (originally C on a PC plus AT&T DSP-32 assembler). It feeds sorted-spike messages to REX. |
| `vex/` | **VEX / GLvex** | OpenGL and Qt visual-stimulus generator. It is driven over sockets and paired with REX. |
| `rextools/` | **RexTools** | Utilities for REX data: readers (`rex.c`, `rexpr`), converters (`cpu_conv`), `mark` (eye-movement marking) and the `*dd` programs, plus Matlab interfaces. |
| `pyElectrode/` | | An unrelated Python tool. See its own `README.txt`. |

`lsrFtpFileDetails.csv` is the manifest for everything here. It lists size in KB, date, SHA-1 and a parent/child hierarchy (`trclass`/`trid`). Keep it consistent whenever files are added, removed, or replaced.

## Most files are Git LFS pointers

`*.gz` and `*.zip` are LFS-tracked (see the root `.gitattributes`). In a checkout without `git lfs pull` they are ~130-byte text pointers. This covers **all of `dex/`, `mex/`, `vex/`, and nearly all of `rextools/` and `rex/`**. Use the manifest CSV for their sizes, dates and checksums. Don't try to extract or inspect a pointer file.

Files that are real content, and can be read or extracted directly:
- Docs: `dex/dex.pdf`, `rex/*.pdf` (`RexDoc_26Aug2016.pdf` is the current manual, 432 pages), `rex/rex6/doc/*.ps`, `mex/readme.txt`, `mex/license.ps`, and the READMEs in each directory.
- Plain tarballs: `rex/rex4/rex_4-3b.tar`, `rex/newDual.tar`, `rex/rex6|rex7_isa/config.tar`, `rex/rex7_pci/ras.tar`, `rex/rex7_pci/rtpLocal_4Oct2002.tar`.
- `rextools/rextools.26mar02.tar.Z`, about 59 MB and not LFS. It unpacks to about 94 MB of source. Extract it with `gzip -dc ... | tar x` into a scratch directory, and do not extract it into the repo.
- `dex/Illchester.gpx` is a GPS track unrelated to the software. It looks like a stray file.

Some tarballs contain files with unusual paths. For example, `rextools.26mar02.tar.Z` has a `../Makefile.src.master` member, so extract into an isolated directory. `rtpLocal_4Oct2002.tar` is an archive of `/etc` and `/usr/local` files from the lab's machines and includes `etc/passwd`. Don't extract it into the repo or into a system location, and don't publish its contents.

## REX versions and how the directories map to them

Pick distributions by matching the REX version to the operating-system kernel. SMP and non-SMP kernels each need the matching REX build.

- `rex/rex4/` is REX 4.3b source (QNX 4). `rex/rex6/` is REX 5.5/6.0 (QNX 4.25, ISA bus, command-line UI). `rex/rex7_isa/` is REX 7.3, the first Photon GUI version, for QNX 4.25. `rex/rex7_pci/` holds the PCI-bus versions 7.6 to 8.0 for QNX RTP and QNX 6.x, plus add-ons. Add-ons there include `jed` (an editor), `ras` (a raster-display source tree), `antec` (hardware configuration; see `Configuring ANTEC.doc`) and `profibus_Rex80smp`.
- `rex/REXdistributions/` is the **current, consolidated** set of builds, newest first: Linux `rex823` (Feb 2017), `rex822`, `rex82`; QNX 6.5.0 SP1 `rex8.1smp`, `Rex80`, `Rex80smp`; older `qnx640*`, `qnx632*`, `qnx621*`, `qnx630`, and `rtpRex77-79`. Many of these are byte-identical to the ones in `rex7_pci/`, so a change to one probably needs the same change in the other.
- QNX 6.5.0 SP1 is the last QNX release that supports REX and MEX. Linux support (REX 8.2+) needs the real-time kernel patch and Qt, and it needs at least 4 PCI slots.
- Install paths: `rex/REX_README_FIRST_7_May_2015.pdf` is the entry point. `rex/Install_Instructions_QNX_650.pdf` covers the Advantech AIMB-782 board and the kernel build with `mkifs`. `rex/HowToGetStartedWithRex.pdf` (2003) covers the hardware spec, and `RexDoc_26Aug2016.pdf` covers the Linux install.
- Supported hardware is narrow. REX needs a National Instruments E-series A/D card, and the PCI digital I/O and D/A cards are Kontron. It also needs a motherboard whose BIOS can reserve an IRQ for the A/D card, because a shared interrupt breaks real-time timing. See `README_INTERRUPTS`.

Duplicates to be aware of (verified identical):
- `rex/rex_15Oct2010.pdf` and `rex/RexDoc_15Oct2010.pdf`.
- `rex/rex6/config.tar` and `rex/rex7_isa/config.tar`.
- `rex/Old/*` repeats the `rex7_pci` README files, `HowToGetStartedWithRex.pdf`, and `Configuring ANTEC.doc`.
- `vex/photocellSchematic.ps` and `rex/photocellSchematic.ps`.

## Per-package conventions

- **Naming:** `<platform><osver>_<Tool><version>[smp]_<DDMonYYYY>`, for example `qnx650_sp1_Rex80smp_17Sep2014.tar.gz` or `QtGLvex77_Win64_21Dec2010.zip`. When adding a build, follow this scheme and add a manifest row.
- **Generations:** `Qt*` builds (Qt GUI, Linux/Windows) appear to supersede the older Motif (`XmMex`, `dex-motif`) and `GL*` builds. Dex has per-acquisition variants: `rex` versus `tempo`, with and without Matlab, and the `nutcracker` builds. The dated `rex`, `tempo` and `nutcracker` builds are legacy.
- **Dex** needs the OpenLook XView libraries (`xview.tar.gz`, `TigFonts.zip`, and `LD_LIBRARY_PATH`) for the old builds, and it ships `xtig` and `ptig` plug-ins. See `dex/dex.pdf`. `dex/vmwareActivation.pdf` is an activation note for a VM image. `rextools/lsrForVMware.tar.gz`, `Fedora.zip` and `RedHat9.zip` are large (about 600 MB) VM-image archives.
- **MEX:** the `mex/readme.txt` describes the original distribution as encrypted zips, with the password supplied after a signed license (`license.ps`). The Qt, QNX and RTP builds that came later are in the manifest. The authors ask that papers using MEX cite Chandra & Optican (the `paper.zip` bundle has the manuscript).
- **RexTools** (`rextools.26mar02.tar.Z`, RexTools 1.6) is a plain source tree, with Makefiles per platform under `Linux/`, `Sgi/`, `Sparc/` and `Nutcracker/`, and RCS history files (`RCS/`, `*,v`). Tools: `lib/` (the `rex.c` data reader), `include/` (`rex.h`, `ecode.h` and others), `brdd`/`grdd`/`mrdd`/`srdd`/`trdd`, `rexpr`, `rexecc`, `mark`, `matlab/`, and `cpu_conv/` (byte-order conversion for REX data across CPU types). The `Readme` at the archive root is empty.

## Data file formats

REX writes two files per session: an `E` file (event codes, "ecodes") and an `A` file (analog data). Both carry a REX header block. Byte order depends on the acquiring CPU, which is why `cpu_conv` exists. Trial start code is 1001 by default, and ecodes are the basis of Dex's classes and alignment. Details are in the manual's "Data File Formats" section (`RexDoc_26Aug2016.pdf`).

## Licensing

REX, MEX and the other tools are US Government work (NIH/NEI) **distributed only under a license agreement** that preserves NIH's rights. Every package directory carries the same `copywrite.txt` notice, and some require a signed license. Keep these notices alongside their packages. Contacts named in the docs are Art Hays and John McClurkin (NEI). Do not add contact details to new files.
