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

## Git LFS: pointers vs. real files

`*.gz` and `*.zip` are LFS-tracked (see the root `.gitattributes`). In a fresh checkout they are ~130-byte text pointers until `git lfs pull` is run. After the pull, `LSR-data/` is about 2.1 GB, so budget disk space. Check with `head -c 20 <file>` for `version https://git-lfs` before assuming a file is real. The manifest CSV has sizes, dates and SHA-1s for everything.

What the archives actually contain (checked after `git lfs pull`):
- **All `.zip`/`.tar.gz` in `dex/`, `mex/`, `vex/`, `rextools/` and `rex/REXdistributions/` open normally, with no password.** This holds despite `mex/readme.txt` saying the MEX files are encrypted. That text describes the 1995 distribution.
- **Password-protected:** `rex/rex6/rex5.5_08Sep99.tar.zip`, `rex/rex7_isa/qnxRex7.3_dist_17Aug2001.tar.zip`, `rex/rex7_pci/rtpRex76_25Apr2003.tar.zip`, and `antec.tar.zip` (in `rex7_pci/` and `Old/`). They are zip-wrapped tars, flagged encrypted, and testing them fails without the password. The READMEs say the password is supplied after the license agreement. Don't try to crack or guess it.
- **Large VM images:** `rextools/Fedora.zip` (655 MB) and `rextools/RedHat9.zip` (616 MB) hold VMware `.vmdk` disks. `rextools/lsrForVMware.tar.gz` and `dex/dex_Linux_Rex_matlabr13_28Jan2005.tar.gz` both contain Matlab R13 libraries under `usr/local/matlabr13`.
- Other real content: `rextools/rextools.26mar02.tar.Z` (not LFS, ~59 MB), the PDFs/PostScript, and the plain `.tar` files (`rex/rex4/rex_4-3b.tar`, `rex/newDual.tar`, `rex/rex6|rex7_isa/config.tar`, `rex/rex7_pci/ras.tar`, `rex/rex7_pci/rtpLocal_4Oct2002.tar`).
- `dex/Illchester.gpx` is a GPS track unrelated to the software, probably a stray file.

**Extraction safety.** Extract into a scratch directory, never into the repo. Several tarballs include `.DS_Store` files, compiled objects, and, in `rextools.26mar02.tar.Z`, a `../Makefile.src.master` member with a `..` path.

**Sensitive material inside archives (don't print, copy or publish it):**
- `ACUC/id_rsa` is a **real RSA private key**. It is in `qnx650_sp1_Rex80`, `Rex80smp` and `rex8.1smp` in `rex/REXdistributions/`, and in the same `ACUC/` folders of other builds. The `ACUC/monkeyAlert.sh` scripts also reference internal lab hosts. Don't re-publish these, and tell the user if a task would expose them.
- `rex/rex7_pci/rtpLocal_4Oct2002.tar` is a snapshot of `/etc` and `/usr/local` from lab machines. It includes `etc/passwd`.

## REX versions and how the directories map to them

Pick distributions by matching the REX version to the operating-system kernel. SMP and non-SMP kernels each need the matching REX build.

- `rex/rex4/` is REX 4.3b source (QNX 4). `rex/rex6/` is REX 5.5/6.0 (QNX 4.25, ISA bus, command-line UI). `rex/rex7_isa/` is REX 7.3, the first Photon GUI version, for QNX 4.25. `rex/rex7_pci/` holds the PCI-bus versions 7.6 to 8.0 for QNX RTP and QNX 6.x, plus add-ons. Add-ons there include `jed` (an editor), `ras` (a raster-display source tree), `antec` (hardware configuration; see `Configuring ANTEC.doc`) and `profibus_Rex80smp`.
- `rex/REXdistributions/` is the **current, consolidated** set of builds, newest first: Linux `rex823` (Feb 2017), `rex822`, `rex82`; QNX 6.5.0 SP1 `rex8.1smp`, `Rex80`, `Rex80smp`; older `qnx640*`, `qnx632*`, `qnx621*`, `qnx630`, and `rtpRex77-79`. Eleven of these (all `qnx621`, `qnx630`, `qnx632*`, `qnx640*` and `rtpRex77-79` builds; not the `qnx650` or Linux ones) are byte-identical to the copies in `rex7_pci/`, so a change to one probably needs the same change in the other. Each tarball unpacks to `rex<ver>/` with the subdirs `act`, `hdr`, `int`, `sset`, `spot`, `rebel`, `procSwitch`, `scribe`, `ewind`, `rline`, `xcorr`, `neuronLib`, `tigLib`, `rexLib` and `rextools`. The Linux 8.2.x tarballs use `libtig`, `librex`, `libneuron`, `GLewind`, `rexSocket` and `toolBar`, and ship `configLinuxForRex.odt` instead of `configRex`.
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
- **Dex source:** `dex/Dex2.zip` and `dex/Dex_1.0.tar.gz` are Qt/C++ source trees (`Dex/`, `libs/libRex`, `libTig`, `libTempo`, `libStics`). They include MSVC 2010 build output and `.obj` files. `QtDex_Win32|Win64_*.zip` are MSI installers, and `QtDex_Linux_21May2009.tar.gz` bundles Qt 4.5.0 libraries. The `dex-linux-*` tarballs carry `dexlib` (FIR filter files and eye-movement templates). The `*nutcracker*` zips are Windows `.exe` builds that include `grdd`, `brdd`, `srdd` and `trdd`.
- **Dex** needs the OpenLook XView libraries (`xview.tar.gz`, `TigFonts.zip`, and `LD_LIBRARY_PATH`) for the old builds, and it ships `xtig` and `ptig` plug-ins. See `dex/dex.pdf`. `dex/vmwareActivation.pdf` is an activation note for a VM image. 
- **MEX:** `mex/readme.txt` (1995) describes the original DOS/DSP-32 distribution as encrypted zips with a license (`license.ps`), but the zips here open without a password. `mex5.zip` and `mex510.zip` are the old PC builds. `Mex.zip` is the Qt C++ source. `qnx632|qnx640|rtpMex29*` are QNX 2.9 builds that need PowerDAQ libraries and an `installMex29` script. `QtMex_*` are Linux/Windows builds, and `mmdr` is a Matlab MEX-file helper.
- **VEX:** the `GLvex*` builds are GLUT/OpenGL (Win2000 and Linux). The `glvex_sockets` and `GLvex62_sockets_Win2000` zips include `GLcommand.h` and `GLvex_com.c`, which are copied into REX's `sset/` to drive GLvex over sockets. `QtGLvex*` are Qt builds, and `Vex_8.3.tar.gz` and `Vex_83_source.tar.gz` are the latest source, ~140 MB each. They differ in size, and each includes MSVC build output (`.obj`, `.lib`, glut and libtiff).
- **Rextools (current):** `Rextools.tar.gz` (2017) is the Qt 5.4.1 era source (`Qt541/`, `qnx621|632|640/`, `libs/`). `rtpRextools_19Nov2004.tar.gz` builds `librex.a`, `grdd`, `srdd` and `trdd` via `installRextools` on QNX RTP. `MatlabRextools.*` (identical content as `.zip` and `.tar.gz`) hold the Matlab `@Trial` class. `mrdr.zip` and `crmerge.zip` are a Matlab reader and a merge tool. `OrbitView.zip` is a Windows analysis tool with sample data. The authors ask that papers using MEX cite Chandra & Optican (the `paper.zip` bundle has the manuscript).
- **RexTools** (`rextools.26mar02.tar.Z`, RexTools 1.6) is a plain source tree, with Makefiles per platform under `Linux/`, `Sgi/`, `Sparc/` and `Nutcracker/`, and RCS history files (`RCS/`, `*,v`). Tools: `lib/` (the `rex.c` data reader), `include/` (`rex.h`, `ecode.h` and others), `brdd`/`grdd`/`mrdd`/`srdd`/`trdd`, `rexpr`, `rexecc`, `mark`, `matlab/`, and `cpu_conv/` (byte-order conversion for REX data across CPU types). The `Readme` at the archive root is empty.

## Data file formats

REX writes two files per session: an `E` file (event codes, "ecodes") and an `A` file (analog data). Both carry a REX header block. Byte order depends on the acquiring CPU, which is why `cpu_conv` exists. Trial start code is 1001 by default, and ecodes are the basis of Dex's classes and alignment. Details are in the manual's "Data File Formats" section (`RexDoc_26Aug2016.pdf`).

## Licensing

REX, MEX and the other tools are US Government work (NIH/NEI) **distributed only under a license agreement** that preserves NIH's rights. Every package directory carries the same `copywrite.txt` notice, and some require a signed license. Keep these notices alongside their packages. Contacts named in the docs are Art Hays and John McClurkin (NEI). Do not add contact details to new files.
