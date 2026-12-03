# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A static archive of data files moved from the deprecated NIH site https://datashare.nei.nih.gov. There is no build system, test suite, linter, or application code to run. Work here is organizing, adding, or documenting files.

## Layout

- `LSR-data/` — software distributions from the NEI Laboratory of Sensorimotor Research. Each subdirectory is a separate package family, mostly prebuilt tarballs/zips (not source trees):
  - `rex/` — REX real-time data acquisition/lab control system (QNX/RTP/Linux). `REXdistributions/` holds versioned builds; `rex6/`, `rex7_isa`, `rex7_pci` are older source/doc trees (see `rex/README`).
  - `dex`, `mex`, `vex`, `rextools` — companion tools (data display, analysis, visual stimulus, utilities) for REX.
  - `pyElectrode/` — Python 2.7 / PyQt electrode tool (`pyElectrode_0.3.0.py` plus Mac/Linux/Windows binaries); see its `README.txt`.
  - `lsrFtpFileDetails.csv` — manifest of the LSR files (folder, filename, size in KB, last-updated date, SHA-1 checksum, file id, parent/child hierarchy). If files in `LSR-data/` are added, removed, or replaced, keep this manifest consistent.
- `NNRL/` — supplementary genomics data for two publications (`Hong-PLoS-Genet-2012`: Nrl ChIP-seq; `Yadav-Hum-Mol-Gen-2013`: NonO ChIP-seq/RNA-seq with its own `README.txt`).
- Several directories contain `copywrite.txt`/license files (REX is distributed under an NIH license agreement); leave these with their packages.

## Git LFS

`.gitattributes` routes `*.gz`, `*.zip`, `*.bed`, and `*.bam` through Git LFS. In a checkout without LFS content, these files are small pointer files, not real archives. Don't try to extract or inspect them without `git lfs pull`. Other large files (e.g. `.tar`, `.pdf`, `.exe`) are stored as regular git objects.

## Notes

- The README asks for the HHS Vulnerability Disclosure link to be kept.
- Don't commit macOS/Windows cruft (`.DS_Store`, `Thumbs.db`); some already exist in the tree.
