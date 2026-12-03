# Datashare contents inventory

Full-repo inventory of [rtraghavan/datashare](https://github.com/rtraghavan/datashare): layout, NNRL genomics payloads, LSR software archives (tarballs **and** zips), docs/binaries, and Git LFS notes. Filename kept as `datashare-tarball-inventory.md` for continuity with the earlier tarball-focused draft.

_Scan of `/agent/repos/datashare` after `git lfs pull`. Archive contents inspected via listing (`tar -t`, `zipinfo -1`); payloads were not committed into git history beyond what the mirror already stores._

## Repository overview

This repository is a **data/software mirror** migrated from deprecated <https://datashare.nei.nih.gov> (see root `README.md`). It is not an application codebase.

| Path | Role | Approx. payload size | Files |
| --- | --- | ---: | ---: |
| `README.md` | Provenance + HHS vulnerability disclosure link | 203 B | 1 |
| `AGENTS.md` | Coding-agent guidance for this mirror | ~6 KB | 1 |
| `.gitattributes` | Git LFS rules: `*.gz`, `*.zip`, `*.bed`, `*.bam` | 167 B | 1 |
| `LSR-data/` | NIH NEI Laboratory of Sensorimotor Research software trees (REX/MEX/DEX/VEX/Rextools/pyElectrode) + FTP inventory CSV | 2.0 GB | 154† |
| `NNRL/` | Publication-associated ChIP/RNA-seq datasets (Hong 2012; Yadav 2013) | 11.4 GB | 26 |

† LSR file count in the working tree is **154** tracked files under `LSR-data/` (including tarballs, zips, docs, and OS junk). Whole-repo tracked files (excluding `.git`): **183**.

- **Combined on-disk after LFS pull:** ~13.4 GB (NNRL dominates).
- **Two content families:** (1) LSR lab software/distributions under `LSR-data/`; (2) NNRL genomics under `NNRL/`. No tarballs under `NNRL/`.

## Top-level layout

```
.
├── README.md
├── AGENTS.md
├── .gitattributes          # LFS: *.gz *.zip *.bed *.bam
├── docs/                   # (this inventory, when present in-repo)
├── LSR-data/
│   ├── lsrFtpFileDetails.csv
│   ├── dex/
│   ├── mex/
│   ├── pyElectrode/
│   ├── rex/                 # includes REXdistributions/, rex4/, rex6/, rex7_*, Old/
│   ├── rextools/
│   └── vex/
└── NNRL/
    ├── Hong-PLoS-Genet-2012/
    └── Yadav-Hum-Mol-Gen-2013/
```

## File-type census (whole repo)

| Extension / kind | Count |
| --- | ---: |
| `.tar.gz` | 59 |
| `.zip` | 29 |
| `.ps` | 15 |
| `.pdf` | 14 |
| `.txt` | 10 |
| `(noext)` | 8 |
| `.tsv` | 8 |
| `.tar` | 6 |
| `.tar.zip` | 5 |
| `.bed.gz` | 4 |
| `.bam` | 3 |
| `.bed` | 3 |
| `.doc` | 3 |
| `.md` | 2 |
| `.csfasta.gz` | 2 |
| `.fastq.gz` | 2 |
| `.csv` | 1 |
| `.db` | 1 |
| `.xlsx` | 1 |
| `.gpx` | 1 |
| `.z` | 1 |
| `linux_x64_bin` | 1 |
| `.dmg` | 1 |
| `.exe` | 1 |
| `.py` | 1 |
| `.readme` | 1 |

Notes:
- `.tar.gz` is LFS-backed via the `*.gz` rule; likewise `.bed.gz` / `.fastq.gz` / `.csfasta.gz`.
- Bare `.tar` and `rextools.26mar02.tar.Z` are **not** LFS patterns.
- Extension `(noext)` includes READMEs and some QNX/install fragments without suffixes.
- Junk: `NNRL/.DS_Store`, `NNRL/Yadav-Hum-Mol-Gen-2013/Thumbs.db`, `LSR-data/rex/.DS_Store`.

## `NNRL/` — genomics datasets

Publication-associated sequencing data (~11.4 GB). All large `.gz` / `.bed` / `.bam` payloads are Git LFS.

### `NNRL/Hong-PLoS-Genet-2012/`

No in-folder README. Filenames indicate Nrl/IgG ChIP-related sequencing for mouse genome builds (e.g. `GRCm37` / `GCRm37` in names). Infer roles only from filenames:

| Path | Size | `file(1)` | Inferred role from name |
| --- | ---: | --- | --- |
| `NNRL/Hong-PLoS-Genet-2012/ABI_IgG.csfasta.gz` | 202.0 MB | gzip compressed data, was "ABI_IgG.csfasta", last modified: Mon Jul 16 19:56:17 2012, from Unix, original size modulo 2^32 743134357 | IgG control sequencing reads |
| `NNRL/Hong-PLoS-Genet-2012/ABI_Nrl.csfasta.gz` | 265.5 MB | gzip compressed data, was "ABI_Nrl.csfasta", last modified: Mon Jul 16 19:57:00 2012, from Unix, original size modulo 2^32 984348854 | Nrl experiment sequencing reads |
| `NNRL/Hong-PLoS-Genet-2012/GA_IgG.fastq.gz` | 260.2 MB | gzip compressed data, was "GA_IgG.fastq", last modified: Mon Jul 16 19:57:31 2012, from Unix, original size modulo 2^32 926645970 | IgG control sequencing reads |
| `NNRL/Hong-PLoS-Genet-2012/GA_Nrl.fastq.gz` | 284.0 MB | gzip compressed data, was "GA_Nrl.fastq", last modified: Mon Jul 16 19:58:03 2012, from Unix, original size modulo 2^32 972095826 | Nrl experiment sequencing reads |
| `NNRL/Hong-PLoS-Genet-2012/IgG-GA0546_20120607.bed.gz` | 734.0 KB | gzip compressed data, was "IgG-GA0546_20120607.bed", last modified: Mon Jul 16 20:05:52 2012, from Unix, original size modulo 2^32 268294792 | IgG ChIP intervals/reads (BED) |
| `NNRL/Hong-PLoS-Genet-2012/Nrl-GA0350_20120607.bed.gz` | 79.8 MB | gzip compressed data, was "Nrl-GA0350_20120607.bed", last modified: Mon Jul 16 20:06:18 2012, from Unix, original size modulo 2^32 278626392 | Nrl ChIP intervals/reads (BED) |
| `NNRL/Hong-PLoS-Genet-2012/P28IgG_GCRm37_ChIP.bed.gz` | 70.8 MB | gzip compressed data, was "GA0546_IgGforP28NRL_s_7_sequence.fastq_22_Unique_Hit.NOchrMT.bed", last modified: Tue Jul 28 15:35:05 2015, from Unix, original size modulo 2^32 376137619 | IgG ChIP intervals/reads (BED) |
| `NNRL/Hong-PLoS-Genet-2012/P28NRL_GRCm37_ChIP.bed.gz` | 73.8 MB | gzip compressed data, was "GA0350_P28NRL_s_1_sequence.fastq_22_Unique_Hit.NOchrMT.bed", last modified: Tue Jul 28 15:19:21 2015, from Unix, original size modulo 2^32 384718949 | Nrl ChIP intervals/reads (BED) |

Uncertainty: paper/methods mapping is not documented in-tree for Hong; do not invent sample metadata beyond filenames.

### `NNRL/Yadav-Hum-Mol-Gen-2013/`

Documented by `NNRL/Yadav-Hum-Mol-Gen-2013/README.txt` (NonO / Nono ChIP-seq and knockdown RNA-seq).

**ChIP-seq (from README):**

| Role | File | Size |
| --- | --- | ---: |
| Control aligned reads | `Input_ChIP-seq.bed` | 1.9 GB |
| Experiment aligned reads | `Nono6am_ChIP-seq.bed` | 2.0 GB |
| MACS peaks analysis | `Nono6amvsInput_ChIP-seq_macs_peaks.bed` | 171.0 KB |
| Table of Nono ChIP genes | `NonoChIPGenes.xlsx` | 66.3 KB |

**RNA-seq (from README):**

| Role | File | Size |
| --- | --- | ---: |
| Rep1 control BAM | `NonO-KD-RNA-seq-rep1-ctr.bam` | 2.2 GB |
| Rep1 knockdown BAM | `NonO-KD-RNA-seq-rep1-KD.bam` | 1.8 GB |
| Rep2 control BAM | `NonO-KD-RNA-seq-rep2-ctr.bam` | **missing from tree** |
| Rep2 knockdown BAM | `NonO-KD-RNA-seq-rep2-KD.bam` | 2.1 GB |

**FPKM tables & DESeq outputs (TSV):** headers include transcript/gene IDs, RPKM/FPKM-style fields, and DESeq fold-change / p-value columns as described in README.

| File | Size |
| --- | ---: |
| `NonO-KD_rep1-KD_FPKM.tsv` | 28.9 MB |
| `NonO-KD_rep1-ctr_FPKM.tsv` | 28.9 MB |
| `NonO-KD_rep1_diff_expressed_genes_down.tsv` | 1.5 MB |
| `NonO-KD_rep1_diff_expressed_genes_up.tsv` | 2.4 MB |
| `NonO-KD_rep2-KD_FPKM.tsv` | 28.9 MB |
| `NonO-KD_rep2-ctr_FPKM.tsv` | 28.9 MB |
| `NonO-KD_rep2_diff_expressed_genes_down.tsv` | 1.6 MB |
| `NonO-KD_rep2_diff_expressed_genes_up.tsv` | 2.4 MB |

- **Gap vs README:** `NonO-KD-RNA-seq-rep2-ctr.bam` is named in README but **not present** in the current tree.

## `LSR-data/` — software archive areas

| Subdir | What it holds (from in-tree docs / archive names) | Primary package forms |
| --- | --- | --- |
| `dex/` | DEX companion tooling / builds (Linux tarballs, Windows installers, Nutcracker packs, fonts); `dex.pdf` | `.tar.gz`, `.zip`, PDF/GPX |
| `mex/` | MEX real-time multi-unit spike sorter (`readme.txt`; license-gated; some binaries historically encrypted) | `.tar.gz`, `.zip`, `license.ps` |
| `pyElectrode/` | pyElectrode 0.3.0 (Python 2.7 era source + platform binaries); `README.txt`, manual PDF | `.py`, `linux_x64`, `.dmg`, `.exe`, PDF |
| `rex/` | REX real-time DAQ/lab control for QNX/RTP (`README`, manuals, versioned dists) | `.tar.gz`, `.tar`, `.tar.zip`, PDF/PS/DOC |
| `rextools/` | Analysis tools for REX (`mrdr`, Matlab tools, VMware appliances Fedora/RedHat9) | `.tar.gz`, `.tar.Z`, large `.zip` VMs |
| `vex/` | VEX / GLvex display/stimulus software | `.tar.gz`, `.zip`, PS schematic |
| `lsrFtpFileDetails.csv` | Legacy FTP/datashare inventory listing (description column empty) | CSV |

### Product context (from in-tree docs)

| Area | Purpose (sourced from repo docs, not invented) |
| --- | --- |
| REX | Real-time data acquisition and laboratory control; QNX/RTP; NIH license agreement in manuals (`LSR-data/rex/README`). |
| MEX | Real-time multi-unit spike sorter; license agreement required; program files may be encrypted (`LSR-data/mex/readme.txt`). |
| Rextools | Post-processing / Matlab (`mrdr`) and QNX tools (`grdd`/`srdd`/`trdd`) for REX data (nested Readmes). |
| VEX / GLvex | Display / OpenGL stimulus software trees; GLvex README notes bundled GLUT libs. |
| DEX | Archived under `LSR-data/dex/` with platform builds; FTP CSV has empty `description` column—role inferred only as LSR companion archive naming. |
| pyElectrode | Electrode/MRI-related Python GUI tooling (README: Python 2.7, numpy/scipy/PyQt/matplotlib/pydicom). |

## ZIP archives (non-tarball)

**34** `.zip` / `.tar.zip` files (~1.3 GB). Listed with `zipinfo -1` (no permanent extract into the repo). Windows installer zips often contain only `setup.exe` + `.msi`.

### `dex` zips (7)

| Path | Size | Members (files) | Top-level | Notable types | README/license hits |
| --- | ---: | ---: | --- | --- | --- |
| `LSR-data/dex/Dex2.zip` | 10.4 MB | 1044 (883) | `libs`, `Dex` | `.h`×164, `(dir)`×161, `.o`×118, `(noext)`×89, `.c`×77, `.cpp`×64 | `libs/libRex/README`, `libs/libTempo/README`, `libs/libTempo/ReadMe.txt`, `libs/libTig/fonts/README` (+6) |
| `LSR-data/dex/QtDex_Win32_29Apr2011.zip` | 6.8 MB | 2 (2) | `setup.exe`, `Setup_Dex.msi` | `.exe`×1, `.msi`×1 | — |
| `LSR-data/dex/QtDex_Win64_29Apr2011.zip` | 6.8 MB | 2 (2) | `setup.exe`, `Setup_Dex64.msi` | `.exe`×1, `.msi`×1 | — |
| `LSR-data/dex/TigFonts.zip` | 56.5 KB | 17 (17) | `BDR.f`, `HIC.f`, `HIT.f`, `HRC.f`, `HRD.f`, `HRT.f`, … | `.f`×17 | — |
| `LSR-data/dex/dex-nutcracker-08-20-2001.zip` | 4.3 MB | 13 (13) | `grdd.exe`, `brdd.exe`, `trdd.exe`, `srdd.exe`, `dexlib-020700.zip`, `tiglib-020700.zip`, … | `.exe`×7, `.zip`×2, `.csh`×1, `.ps`×1, `.install`×1, `.pdf`×1 | `README.install` |
| `LSR-data/dex/dex_nutcracker_rex_05May2003.zip` | 2.3 MB | 13 (12) | `rex` | `.exe`×7, `.zip`×2, `.install`×1, `.pdf`×1, `.csh`×1, `(dir)`×1 | `rex/README.install` |
| `LSR-data/dex/dex_nutcracker_tempo_05May2003.zip` | 1.7 MB | 9 (8) | `tempo` | `.exe`×3, `.zip`×2, `.pdf`×1, `.install`×1, `.csh`×1, `(dir)`×1 | `tempo/README.install` |

#### `LSR-data/dex/Dex2.zip`

- **Size:** 10.4 MB (10,885,988 bytes); Git LFS (`*.zip`).
- **Listing:** 1044 members, 883 files.
- **Top-level:** `libs` (704), `Dex` (340).
- **Extension counts:** `.h`×164, `(dir)`×161, `.o`×118, `(noext)`×89, `.c`×77, `.cpp`×64, `.f`×51, `.log`×40, `.pro`×31, `.user`×29, `.ui`×27, `.hmp`×19.
- **README/license-like:** `libs/libRex/README`; `libs/libTempo/README`; `libs/libTempo/ReadMe.txt`; `libs/libTig/fonts/README`; `libs/libTig/hershey/README`; `libs/libTig/hershtools/Manifest`; `libs/libTig/hershtools/README`; `libs/libTig/hershtools/README2`; `Dex/msvc-2010/Install/Install.isl`; `Dex/msvc-2010/Install/Install.isproj`
- **Sample members:** `libs/libRex/`; `libs/libRex/.cdtproject`; `libs/libRex/.project`; `libs/libRex/buf.h`; `libs/libRex/ecode.h`; `libs/libRex/fdiff.c`; `libs/libRex/ieeefir.c`; `libs/libRex/ieeefir.h`.

#### `LSR-data/dex/QtDex_Win32_29Apr2011.zip`

- **Size:** 6.8 MB (7,097,731 bytes); Git LFS (`*.zip`).
- **Listing:** 2 members, 2 files.
- **Top-level:** `setup.exe` (1), `Setup_Dex.msi` (1).
- **Extension counts:** `.exe`×1, `.msi`×1.
- **Sample members:** `setup.exe`; `Setup_Dex.msi`.

#### `LSR-data/dex/QtDex_Win64_29Apr2011.zip`

- **Size:** 6.8 MB (7,144,322 bytes); Git LFS (`*.zip`).
- **Listing:** 2 members, 2 files.
- **Top-level:** `setup.exe` (1), `Setup_Dex64.msi` (1).
- **Extension counts:** `.exe`×1, `.msi`×1.
- **Sample members:** `setup.exe`; `Setup_Dex64.msi`.

#### `LSR-data/dex/TigFonts.zip`

- **Size:** 56.5 KB (57,824 bytes); Git LFS (`*.zip`).
- **Listing:** 17 members, 17 files.
- **Top-level:** `BDR.f` (1), `HIC.f` (1), `HIT.f` (1), `HRC.f` (1), `HRD.f` (1), `HRT.f` (1), `MATH.f` (1), `NONB.f` (1), `NONI.f` (1), `NONR.f` (1), `SCR.f` (1), `SGN.f` (1).
- **Extension counts:** `.f`×17.
- **Sample members:** `BDR.f`; `HIC.f`; `HIT.f`; `HRC.f`; `HRD.f`; `HRT.f`; `MATH.f`; `NONB.f`.

#### `LSR-data/dex/dex-nutcracker-08-20-2001.zip`

- **Size:** 4.3 MB (4,459,879 bytes); Git LFS (`*.zip`).
- **Listing:** 13 members, 13 files.
- **Top-level:** `grdd.exe` (1), `brdd.exe` (1), `trdd.exe` (1), `srdd.exe` (1), `dexlib-020700.zip` (1), `tiglib-020700.zip` (1), `cshrc.csh` (1), `dex.ps` (1), `README.install` (1), `xtig.exe` (1), `ptig.exe` (1), `dex.pdf` (1).
- **Extension counts:** `.exe`×7, `.zip`×2, `.csh`×1, `.ps`×1, `.install`×1, `.pdf`×1.
- **README/license-like:** `README.install`
- **Sample members:** `grdd.exe`; `brdd.exe`; `trdd.exe`; `srdd.exe`; `dexlib-020700.zip`; `tiglib-020700.zip`; `cshrc.csh`; `dex.ps`.

#### `LSR-data/dex/dex_nutcracker_rex_05May2003.zip`

- **Size:** 2.3 MB (2,371,391 bytes); Git LFS (`*.zip`).
- **Listing:** 13 members, 12 files.
- **Top-level:** `rex` (13).
- **Extension counts:** `.exe`×7, `.zip`×2, `.install`×1, `.pdf`×1, `.csh`×1, `(dir)`×1.
- **README/license-like:** `rex/README.install`
- **Sample members:** `rex/tiglib-020700.zip`; `rex/dexlib-020700.zip`; `rex/grdd.exe`; `rex/srdd.exe`; `rex/trdd.exe`; `rex/brdd.exe`; `rex/README.install`; `rex/dex.pdf`.

#### `LSR-data/dex/dex_nutcracker_tempo_05May2003.zip`

- **Size:** 1.7 MB (1,764,030 bytes); Git LFS (`*.zip`).
- **Listing:** 9 members, 8 files.
- **Top-level:** `tempo` (9).
- **Extension counts:** `.exe`×3, `.zip`×2, `.pdf`×1, `.install`×1, `.csh`×1, `(dir)`×1.
- **README/license-like:** `tempo/README.install`
- **Sample members:** `tempo/tiglib-020700.zip`; `tempo/dex.pdf`; `tempo/dexlib-020700.zip`; `tempo/README.install`; `tempo/ptig.exe`; `tempo/xtig.exe`; `tempo/dex.exe`; `tempo/cshrc.csh`.

### `mex` zips (10)

| Path | Size | Members (files) | Top-level | Notable types | README/license hits |
| --- | ---: | ---: | --- | --- | --- |
| `LSR-data/mex/Mex.zip` | 18.0 MB | 224 (177) | `Mex`, `libRex` | `.cpp`×50, `(dir)`×47, `.h`×39, `.ui`×13, `(noext)`×12, `.pro`×11 | `libRex/README` |
| `LSR-data/mex/QtMex_Win32_2May2011.zip` | 2.1 MB | 2 (2) | `setup.exe`, `Setup_mex.msi` | `.exe`×1, `.msi`×1 | — |
| `LSR-data/mex/QtMex_Win32_3Jun2009.zip` | 6.0 MB | 5 (5) | `qtmex.exe`, `mingwm10.dll`, `QtCore4.dll`, `QtGui4.dll`, `QtOpenGL4.dll` | `.dll`×4, `.exe`×1 | — |
| `LSR-data/mex/QtMex_Win64_2May2011.zip` | 6.5 MB | 2 (2) | `setup.exe`, `Setup_Mex64.msi` | `.exe`×1, `.msi`×1 | — |
| `LSR-data/mex/bgi.zip` | 90.8 KB | 16 (16) | `Att.bgi`, `Ibm8514.bgi`, `Herc.bgi`, `Egavga.bgi`, `Cga.bgi`, `Pc3270.bgi`, … | `.chr`×10, `.bgi`×6 | — |
| `LSR-data/mex/manual.zip` | 354.3 KB | 2 (2) | `manual.ps`, `MEX documentation.doc` | `.ps`×1, `.doc`×1 | — |
| `LSR-data/mex/mex5.zip` | 138.7 KB | 8 (8) | `Atod`, `Net.par`, `Net.clr`, `Mex.exe`, `Dspnet1`, `Dspnet`, … | `(noext)`×4, `.par`×2, `.clr`×1, `.exe`×1 | — |
| `LSR-data/mex/mex510.zip` | 2.9 MB | 69 (69) | `ddrbf.dat`, `temp.tmp`, `atod`, `dspnet1`, `data.tmp`, `cor.dat`, … | `.obj`×15, `.dat`×12, `.cpp`×11, `.bak`×9, `.tmp`×5, `(noext)`×4 | — |
| `LSR-data/mex/mmdr.zip` | 37.0 KB | 11 (11) | `mmdr.mexw32`, `linetok.c`, `makeUnix_mmdr.m`, `makeWin32_mmdr.m`, `mmdr.c`, `mmdr.exp`, … | `.m`×3, `.c`×2, `.mexw32`×1, `.exp`×1, `.h`×1, `.lib`×1 | — |
| `LSR-data/mex/paper.zip` | 112.6 KB | 8 (8) | `fig1.ps`, `fig7.ps`, `fig6.ps`, `fig5.ps`, `fig4.ps`, `fig3.ps`, … | `.ps`×8 | — |

#### `LSR-data/mex/Mex.zip`

- **Size:** 18.0 MB (18,896,752 bytes); Git LFS (`*.zip`).
- **Listing:** 224 members, 177 files.
- **Top-level:** `Mex` (160), `libRex` (64).
- **Extension counts:** `.cpp`×50, `(dir)`×47, `.h`×39, `.ui`×13, `(noext)`×12, `.pro`×11, `.debug`×7, `.release`×7, `.user`×7, `.ncb`×4, `.sln`×4, `.suo`×4.
- **README/license-like:** `libRex/README`
- **Sample members:** `Mex/.cdtproject`; `Mex/.project`; `Mex/AntidromicView.cpp`; `Mex/AntidromicView.h`; `Mex/AntidromicView.ui`; `Mex/AntiWaveform.cpp`; `Mex/AntiWaveform.h`; `Mex/bar`.

#### `LSR-data/mex/QtMex_Win32_2May2011.zip`

- **Size:** 2.1 MB (2,195,648 bytes); Git LFS (`*.zip`).
- **Listing:** 2 members, 2 files.
- **Top-level:** `setup.exe` (1), `Setup_mex.msi` (1).
- **Extension counts:** `.exe`×1, `.msi`×1.
- **Sample members:** `setup.exe`; `Setup_mex.msi`.

#### `LSR-data/mex/QtMex_Win32_3Jun2009.zip`

- **Size:** 6.0 MB (6,283,726 bytes); Git LFS (`*.zip`).
- **Listing:** 5 members, 5 files.
- **Top-level:** `qtmex.exe` (1), `mingwm10.dll` (1), `QtCore4.dll` (1), `QtGui4.dll` (1), `QtOpenGL4.dll` (1).
- **Extension counts:** `.dll`×4, `.exe`×1.
- **Sample members:** `qtmex.exe`; `mingwm10.dll`; `QtCore4.dll`; `QtGui4.dll`; `QtOpenGL4.dll`.

#### `LSR-data/mex/QtMex_Win64_2May2011.zip`

- **Size:** 6.5 MB (6,780,792 bytes); Git LFS (`*.zip`).
- **Listing:** 2 members, 2 files.
- **Top-level:** `setup.exe` (1), `Setup_Mex64.msi` (1).
- **Extension counts:** `.exe`×1, `.msi`×1.
- **Sample members:** `setup.exe`; `Setup_Mex64.msi`.

#### `LSR-data/mex/bgi.zip`

- **Size:** 90.8 KB (92,993 bytes); Git LFS (`*.zip`).
- **Listing:** 16 members, 16 files.
- **Top-level:** `Att.bgi` (1), `Ibm8514.bgi` (1), `Herc.bgi` (1), `Egavga.bgi` (1), `Cga.bgi` (1), `Pc3270.bgi` (1), `Bold.chr` (1), `Trip.chr` (1), `Simp.chr` (1), `Scri.chr` (1), `Sans.chr` (1), `Litt.chr` (1).
- **Extension counts:** `.chr`×10, `.bgi`×6.
- **Sample members:** `Att.bgi`; `Ibm8514.bgi`; `Herc.bgi`; `Egavga.bgi`; `Cga.bgi`; `Pc3270.bgi`; `Bold.chr`; `Trip.chr`.

#### `LSR-data/mex/manual.zip`

- **Size:** 354.3 KB (362,828 bytes); Git LFS (`*.zip`).
- **Listing:** 2 members, 2 files.
- **Top-level:** `manual.ps` (1), `MEX documentation.doc` (1).
- **Extension counts:** `.ps`×1, `.doc`×1.
- **Sample members:** `manual.ps`; `MEX documentation.doc`.

#### `LSR-data/mex/mex5.zip`

- **Size:** 138.7 KB (142,009 bytes); Git LFS (`*.zip`).
- **Listing:** 8 members, 8 files.
- **Top-level:** `Atod` (1), `Net.par` (1), `Net.clr` (1), `Mex.exe` (1), `Dspnet1` (1), `Dspnet` (1), `Dspmatch` (1), `Tmpgen.par` (1).
- **Extension counts:** `(noext)`×4, `.par`×2, `.clr`×1, `.exe`×1.
- **Sample members:** `Atod`; `Net.par`; `Net.clr`; `Mex.exe`; `Dspnet1`; `Dspnet`; `Dspmatch`; `Tmpgen.par`.

#### `LSR-data/mex/mex510.zip`

- **Size:** 2.9 MB (3,052,197 bytes); Git LFS (`*.zip`).
- **Listing:** 69 members, 69 files.
- **Top-level:** `ddrbf.dat` (1), `temp.tmp` (1), `atod` (1), `dspnet1` (1), `data.tmp` (1), `cor.dat` (1), `pcvect.bak` (1), `pcvect.cpp` (1), `pcvect.obj` (1), `matutil.obj` (1), `pcnet.obj` (1), `pcnet.bak` (1).
- **Extension counts:** `.obj`×15, `.dat`×12, `.cpp`×11, `.bak`×9, `.tmp`×5, `(noext)`×4, `.s`×4, `.par`×2, `.clr`×1, `.dsw`×1, `.exe`×1, `.csm`×1.
- **Sample members:** `ddrbf.dat`; `temp.tmp`; `atod`; `dspnet1`; `data.tmp`; `cor.dat`; `pcvect.bak`; `pcvect.cpp`.

#### `LSR-data/mex/mmdr.zip`

- **Size:** 37.0 KB (37,862 bytes); Git LFS (`*.zip`).
- **Listing:** 11 members, 11 files.
- **Top-level:** `mmdr.mexw32` (1), `linetok.c` (1), `makeUnix_mmdr.m` (1), `makeWin32_mmdr.m` (1), `mmdr.c` (1), `mmdr.exp` (1), `mmdr.h` (1), `mmdr.lib` (1), `mmdr.m` (1), `mmdr.mexa64` (1), `mmdr.mexglx` (1).
- **Extension counts:** `.m`×3, `.c`×2, `.mexw32`×1, `.exp`×1, `.h`×1, `.lib`×1, `.mexa64`×1, `.mexglx`×1.
- **Sample members:** `mmdr.mexw32`; `linetok.c`; `makeUnix_mmdr.m`; `makeWin32_mmdr.m`; `mmdr.c`; `mmdr.exp`; `mmdr.h`; `mmdr.lib`.

#### `LSR-data/mex/paper.zip`

- **Size:** 112.6 KB (115,269 bytes); Git LFS (`*.zip`).
- **Listing:** 8 members, 8 files.
- **Top-level:** `fig1.ps` (1), `fig7.ps` (1), `fig6.ps` (1), `fig5.ps` (1), `fig4.ps` (1), `fig3.ps` (1), `fig2.ps` (1), `manuscript.ps` (1).
- **Extension counts:** `.ps`×8.
- **Sample members:** `fig1.ps`; `fig7.ps`; `fig6.ps`; `fig5.ps`; `fig4.ps`; `fig3.ps`; `fig2.ps`; `manuscript.ps`.

### `rex` zips (5)

| Path | Size | Members (files) | Top-level | Notable types | README/license hits |
| --- | ---: | ---: | --- | --- | --- |
| `LSR-data/rex/Old/antec.tar.zip` | 764.3 KB | 1 (1) | `antec.tar` | `.tar`×1 | — |
| `LSR-data/rex/rex6/rex5.5_08Sep99.tar.zip` | 1.3 MB | 1 (1) | `rex5.5_08Sep99.tar` | `.tar`×1 | — |
| `LSR-data/rex/rex7_isa/qnxRex7.3_dist_17Aug2001.tar.zip` | 3.8 MB | 1 (1) | `qnxRex7.3_dist_17Aug2001.tar` | `.tar`×1 | — |
| `LSR-data/rex/rex7_pci/antec.tar.zip` | 764.3 KB | 1 (1) | `antec.tar` | `.tar`×1 | — |
| `LSR-data/rex/rex7_pci/rtpRex76_25Apr2003.tar.zip` | 2.6 MB | 1 (1) | `rtpRex76_25Apr2003.tar` | `.tar`×1 | — |

#### `LSR-data/rex/Old/antec.tar.zip`

- **Size:** 764.3 KB (782,676 bytes); Git LFS (`*.zip`).
- **Listing:** 1 members, 1 files.
- **Top-level:** `antec.tar` (1).
- **Extension counts:** `.tar`×1.
- **Sample members:** `antec.tar`.
- **Duplicate:** `Old/antec.tar.zip` and `rex7_pci/antec.tar.zip` share SHA-256 prefix `10149a2177037c36…`.

#### `LSR-data/rex/rex6/rex5.5_08Sep99.tar.zip`

- **Size:** 1.3 MB (1,349,449 bytes); Git LFS (`*.zip`).
- **Listing:** 1 members, 1 files.
- **Top-level:** `rex5.5_08Sep99.tar` (1).
- **Extension counts:** `.tar`×1.
- **Sample members:** `rex5.5_08Sep99.tar`.

#### `LSR-data/rex/rex7_isa/qnxRex7.3_dist_17Aug2001.tar.zip`

- **Size:** 3.8 MB (4,024,750 bytes); Git LFS (`*.zip`).
- **Listing:** 1 members, 1 files.
- **Top-level:** `qnxRex7.3_dist_17Aug2001.tar` (1).
- **Extension counts:** `.tar`×1.
- **Sample members:** `qnxRex7.3_dist_17Aug2001.tar`.

#### `LSR-data/rex/rex7_pci/antec.tar.zip`

- **Size:** 764.3 KB (782,676 bytes); Git LFS (`*.zip`).
- **Listing:** 1 members, 1 files.
- **Top-level:** `antec.tar` (1).
- **Extension counts:** `.tar`×1.
- **Sample members:** `antec.tar`.
- **Duplicate:** `Old/antec.tar.zip` and `rex7_pci/antec.tar.zip` share SHA-256 prefix `10149a2177037c36…`.

#### `LSR-data/rex/rex7_pci/rtpRex76_25Apr2003.tar.zip`

- **Size:** 2.6 MB (2,751,174 bytes); Git LFS (`*.zip`).
- **Listing:** 1 members, 1 files.
- **Top-level:** `rtpRex76_25Apr2003.tar` (1).
- **Extension counts:** `.tar`×1.
- **Sample members:** `rtpRex76_25Apr2003.tar`.

### `rextools` zips (6)

| Path | Size | Members (files) | Top-level | Notable types | README/license hits |
| --- | ---: | ---: | --- | --- | --- |
| `LSR-data/rextools/Fedora.zip` | 625.1 MB | 11 (11) | `Fedora` | `.vmdk`×4, `.log`×4, `.nvram`×1, `.vmsd`×1, `.vmx`×1 | — |
| `LSR-data/rextools/MatlabRextools.zip` | 491.2 KB | 66 (65) | `LSR`, `mrdr`, `Readme.txt`, `copywrite.txt` | `.m`×43, `.h`×8, `.txt`×3, `.c`×3, `.pdb`×2, `(dir)`×1 | `Readme.txt`, `LSR/copywrite.txt`, `LSR/do_install`, `LSR/Readme.m` (+1) |
| `LSR-data/rextools/OrbitView.zip` | 2.1 MB | 7 (7) | `Trial3_4avgFinal.wmv`, `Analysis.exe`, `Figures.ppt`, `OrbitView_Author'sVersion.doc`, `Source1.txt`, `Trial1.txt`, … | `.txt`×3, `.wmv`×1, `.exe`×1, `.ppt`×1, `.doc`×1 | — |
| `LSR-data/rextools/RedHat9.zip` | 587.2 MB | 9 (9) | `RedHat9` | `.vmdk`×4, `.log`×2, `.nvram`×1, `.vmsd`×1, `.vmx`×1 | — |
| `LSR-data/rextools/crmerge.zip` | 10.0 MB | 47 (38) | `crmerge` | `(dir)`×9, `.cpp`×5, `.pdb`×4, `.h`×4, `.exe`×4, `.manifest`×3 | `crmerge/crmerge/Debug/crmerge.exe.embed.manifest`, `crmerge/crmerge/Debug/crmerge.exe.embed.manifest.res`, `crmerge/crmerge/Debug/crmerge.exe.intermediate.manifest`, `crmerge/crmerge/Release/crmerge.exe.intermediate.manifest` |
| `LSR-data/rextools/mrdr.zip` | 234.9 KB | 19 (19) | `sys.h`, `buf.h`, `ecode.h`, `ieeefir.c`, `ieeefir.h`, `makeUnix_mrdr.m`, … | `.h`×7, `.c`×3, `.m`×3, `.pdb`×2, `.mexa64`×1, `.mexglx`×1 | — |

#### `LSR-data/rextools/Fedora.zip`

- **Size:** 625.1 MB (655,459,424 bytes); Git LFS (`*.zip`).
- **Listing:** 11 members, 11 files.
- **Top-level:** `Fedora` (11).
- **Extension counts:** `.vmdk`×4, `.log`×4, `.nvram`×1, `.vmsd`×1, `.vmx`×1.
- **Sample members:** `Fedora/fedora.vmdk`; `Fedora/fedora-s001.vmdk`; `Fedora/fedora-s002.vmdk`; `Fedora/fedora-s003.vmdk`; `Fedora/other26xlinux.nvram`; `Fedora/other26xlinux.vmsd`; `Fedora/other26xlinux.vmx`; `Fedora/vmware.log`.
- **Note:** VMware Fedora appliance (`*.vmdk`, `*.vmx`, logs)—very large.

#### `LSR-data/rextools/MatlabRextools.zip`

- **Size:** 491.2 KB (502,946 bytes); Git LFS (`*.zip`).
- **Listing:** 66 members, 65 files.
- **Top-level:** `LSR` (44), `mrdr` (20), `Readme.txt` (1), `copywrite.txt` (1).
- **Extension counts:** `.m`×43, `.h`×8, `.txt`×3, `.c`×3, `.pdb`×2, `(dir)`×1, `(noext)`×1, `.mexa64`×1, `.mexglx`×1, `.mexw32`×1, `.mexw64`×1, `.zip`×1.
- **README/license-like:** `Readme.txt`; `LSR/copywrite.txt`; `LSR/do_install`; `LSR/Readme.m`; `copywrite.txt`
- **Sample members:** `Readme.txt`; `LSR/@Trial/`; `LSR/@Trial/a2dRate.m`; `LSR/@Trial/aEndTime.m`; `LSR/@Trial/aStartTime.m`; `LSR/@Trial/display.m`; `LSR/@Trial/Events.m`; `LSR/@Trial/fileNum.m`.

#### `LSR-data/rextools/OrbitView.zip`

- **Size:** 2.1 MB (2,154,616 bytes); Git LFS (`*.zip`).
- **Listing:** 7 members, 7 files.
- **Top-level:** `Trial3_4avgFinal.wmv` (1), `Analysis.exe` (1), `Figures.ppt` (1), `OrbitView_Author'sVersion.doc` (1), `Source1.txt` (1), `Trial1.txt` (1), `Trial3.txt` (1).
- **Extension counts:** `.txt`×3, `.wmv`×1, `.exe`×1, `.ppt`×1, `.doc`×1.
- **Sample members:** `Trial3_4avgFinal.wmv`; `Analysis.exe`; `Figures.ppt`; `OrbitView_Author'sVersion.doc`; `Source1.txt`; `Trial1.txt`; `Trial3.txt`.

#### `LSR-data/rextools/RedHat9.zip`

- **Size:** 587.2 MB (615,682,814 bytes); Git LFS (`*.zip`).
- **Listing:** 9 members, 9 files.
- **Top-level:** `RedHat9` (9).
- **Extension counts:** `.vmdk`×4, `.log`×2, `.nvram`×1, `.vmsd`×1, `.vmx`×1.
- **Sample members:** `RedHat9/redhat.nvram`; `RedHat9/redhat.vmsd`; `RedHat9/redhat.vmx`; `RedHat9/RedHat9.vmdk`; `RedHat9/RedHat9-s001.vmdk`; `RedHat9/RedHat9-s002.vmdk`; `RedHat9/RedHat9-s003.vmdk`; `RedHat9/vmware.log`.
- **Note:** VMware RedHat9 appliance bundle.

#### `LSR-data/rextools/crmerge.zip`

- **Size:** 10.0 MB (10,534,523 bytes); Git LFS (`*.zip`).
- **Listing:** 47 members, 38 files.
- **Top-level:** `crmerge` (47).
- **Extension counts:** `(dir)`×9, `.cpp`×5, `.pdb`×4, `.h`×4, `.exe`×4, `.manifest`×3, `.user`×2, `.htm`×2, `.dep`×2, `.idb`×2, `.suo`×2, `.msi`×2.
- **README/license-like:** `crmerge/crmerge/Debug/crmerge.exe.embed.manifest`; `crmerge/crmerge/Debug/crmerge.exe.embed.manifest.res`; `crmerge/crmerge/Debug/crmerge.exe.intermediate.manifest`; `crmerge/crmerge/Release/crmerge.exe.intermediate.manifest`
- **Sample members:** `crmerge/`; `crmerge/crmerge/`; `crmerge/crmerge/crmerge.cpp`; `crmerge/crmerge/crmerge.vcproj`; `crmerge/crmerge/crmerge.vcproj.LSR-JWMVEX.aajwm.user`; `crmerge/crmerge/crmerge.vcproj.LSR-JWMVEX.jwm.user`; `crmerge/crmerge/Debug/`; `crmerge/crmerge/Debug/BuildLog.htm`.

#### `LSR-data/rextools/mrdr.zip`

- **Size:** 234.9 KB (240,543 bytes); Git LFS (`*.zip`).
- **Listing:** 19 members, 19 files.
- **Top-level:** `sys.h` (1), `buf.h` (1), `ecode.h` (1), `ieeefir.c` (1), `ieeefir.h` (1), `makeUnix_mrdr.m` (1), `makeWin32_mrdr.m` (1), `mrdr.c` (1), `mrdr.h` (1), `mrdr.m` (1), `mrdr.mexa64` (1), `mrdr.mexglx` (1).
- **Extension counts:** `.h`×7, `.c`×3, `.m`×3, `.pdb`×2, `.mexa64`×1, `.mexglx`×1, `.mexw32`×1, `.mexw64`×1.
- **Sample members:** `sys.h`; `buf.h`; `ecode.h`; `ieeefir.c`; `ieeefir.h`; `makeUnix_mrdr.m`; `makeWin32_mrdr.m`; `mrdr.c`.

### `vex` zips (6)

| Path | Size | Members (files) | Top-level | Notable types | README/license hits |
| --- | ---: | ---: | --- | --- | --- |
| `LSR-data/vex/GLvex.zip` | 139.1 KB | 1 (1) | `GLvex.exe` | `.exe`×1 | — |
| `LSR-data/vex/GLvex62_sockets_Win2000.zip` | 242.5 KB | 8 (7) | `Win2000`, `GLvex.exe` | `.pdf`×1, `.h`×1, `.txt`×1, `.ico`×1, `.ps`×1, `.dll`×1 | `Win2000/README.txt` |
| `LSR-data/vex/QtGLvex77_Win32_21Dec2010.zip` | 6.6 MB | 2 (2) | `setup.exe`, `Setup.msi` | `.exe`×1, `.msi`×1 | — |
| `LSR-data/vex/QtGLvex77_Win64-2010_24Oct2012.zip` | 9.4 MB | 2 (2) | `GLvex64.msi`, `setup.exe` | `.msi`×1, `.exe`×1 | — |
| `LSR-data/vex/QtGLvex77_Win64_21Dec2010.zip` | 7.8 MB | 2 (2) | `Setup64.msi`, `setup.exe` | `.msi`×1, `.exe`×1 | — |
| `LSR-data/vex/glvex_sockets.zip` | 932.3 KB | 17 (17) | `GLcommand.h`, `glut32.dll`, `glvex.ico`, `GLvex.pdf`, `GLvex.ps`, `GLvex_com.c`, … | `.tif`×5, `.pdf`×2, `.ps`×2, `.c`×2, `.h`×1, `.dll`×1 | `README.txt` |

#### `LSR-data/vex/GLvex.zip`

- **Size:** 139.1 KB (142,446 bytes); Git LFS (`*.zip`).
- **Listing:** 1 members, 1 files.
- **Top-level:** `GLvex.exe` (1).
- **Extension counts:** `.exe`×1.
- **Sample members:** `GLvex.exe`.

#### `LSR-data/vex/GLvex62_sockets_Win2000.zip`

- **Size:** 242.5 KB (248,301 bytes); Git LFS (`*.zip`).
- **Listing:** 8 members, 7 files.
- **Top-level:** `Win2000` (7), `GLvex.exe` (1).
- **Extension counts:** `.pdf`×1, `.h`×1, `.txt`×1, `.ico`×1, `.ps`×1, `.dll`×1, `(dir)`×1, `.exe`×1.
- **README/license-like:** `Win2000/README.txt`
- **Sample members:** `Win2000/photocellSchematic.pdf`; `Win2000/GLcommand.h`; `Win2000/README.txt`; `Win2000/glvex.ico`; `Win2000/photocellSchematic.ps`; `Win2000/glut32.dll`; `Win2000/`; `GLvex.exe`.

#### `LSR-data/vex/QtGLvex77_Win32_21Dec2010.zip`

- **Size:** 6.6 MB (6,879,065 bytes); Git LFS (`*.zip`).
- **Listing:** 2 members, 2 files.
- **Top-level:** `setup.exe` (1), `Setup.msi` (1).
- **Extension counts:** `.exe`×1, `.msi`×1.
- **Sample members:** `setup.exe`; `Setup.msi`.

#### `LSR-data/vex/QtGLvex77_Win64-2010_24Oct2012.zip`

- **Size:** 9.4 MB (9,821,928 bytes); Git LFS (`*.zip`).
- **Listing:** 2 members, 2 files.
- **Top-level:** `GLvex64.msi` (1), `setup.exe` (1).
- **Extension counts:** `.msi`×1, `.exe`×1.
- **Sample members:** `GLvex64.msi`; `setup.exe`.

#### `LSR-data/vex/QtGLvex77_Win64_21Dec2010.zip`

- **Size:** 7.8 MB (8,228,264 bytes); Git LFS (`*.zip`).
- **Listing:** 2 members, 2 files.
- **Top-level:** `Setup64.msi` (1), `setup.exe` (1).
- **Extension counts:** `.msi`×1, `.exe`×1.
- **Sample members:** `Setup64.msi`; `setup.exe`.

#### `LSR-data/vex/glvex_sockets.zip`

- **Size:** 932.3 KB (954,651 bytes); Git LFS (`*.zip`).
- **Listing:** 17 members, 17 files.
- **Top-level:** `GLcommand.h` (1), `glut32.dll` (1), `glvex.ico` (1), `GLvex.pdf` (1), `GLvex.ps` (1), `GLvex_com.c` (1), `I102.tif` (1), `I103.tif` (1), `I104.tif` (1), `I105.tif` (1), `I106.tif` (1), `photocellSchematic.pdf` (1).
- **Extension counts:** `.tif`×5, `.pdf`×2, `.ps`×2, `.c`×2, `.h`×1, `.dll`×1, `.ico`×1, `.txt`×1, `.d`×1, `.exe`×1.
- **README/license-like:** `README.txt`
- **Sample members:** `GLcommand.h`; `glut32.dll`; `glvex.ico`; `GLvex.pdf`; `GLvex.ps`; `GLvex_com.c`; `I102.tif`; `I103.tif`.

## `LSR-data/` non-archive files (docs, source, binaries)

Files that are neither tarball nor zip (manuals, licenses, scripts, installers outside zip, etc.):

| Path | Size | Kind |
| --- | ---: | --- |
| `LSR-data/dex/Illchester.gpx` | 247.4 KB | `.gpx` |
| `LSR-data/dex/dex.pdf` | 1.9 MB | `.pdf` |
| `LSR-data/dex/vmwareActivation.pdf` | 162.1 KB | `.pdf` |
| `LSR-data/lsrFtpFileDetails.csv` | 20.6 KB | `.csv` |
| `LSR-data/mex/XmMex.readme` | 163 B | `.readme` |
| `LSR-data/mex/copywrite.txt` | 761 B | `.txt` |
| `LSR-data/mex/license.ps` | 17.3 KB | `.ps` |
| `LSR-data/mex/readme.txt` | 2.3 KB | `.txt` |
| `LSR-data/pyElectrode/README.txt` | 1.4 KB | `.txt` |
| `LSR-data/pyElectrode/copywrite.txt` | 788 B | `.txt` |
| `LSR-data/pyElectrode/manual_pyElectrode.pdf` | 3.5 MB | `.pdf` |
| `LSR-data/pyElectrode/pyElectrode_0.3.0.py` | 92.0 KB | `.py` |
| `LSR-data/pyElectrode/pyElectrode_0.3.0_Mac.dmg` | 27.2 MB | `.dmg` |
| `LSR-data/pyElectrode/pyElectrode_0.3.0_linux_x64` | 57.0 MB | `linux_x64_bin` |
| `LSR-data/pyElectrode/pyElectrode_0.3.0_win64.exe` | 24.0 MB | `.exe` |
| `LSR-data/rex/.DS_Store` | 6.0 KB | `(noext)` |
| `LSR-data/rex/Configuring ANTEC.doc` | 41.0 KB | `.doc` |
| `LSR-data/rex/HowToGetStartedWithRex.pdf` | 193.8 KB | `.pdf` |
| `LSR-data/rex/Install_Instructions_QNX_650.pdf` | 365.0 KB | `.pdf` |
| `LSR-data/rex/Old/Configuring ANTEC.doc` | 41.0 KB | `.doc` |
| `LSR-data/rex/Old/HowToGetStartedWithRex.pdf` | 193.8 KB | `.pdf` |
| `LSR-data/rex/Old/README_INTERRUPTS.txt` | 2.2 KB | `.txt` |
| `LSR-data/rex/Old/README_SUPPORTED.txt` | 245 B | `.txt` |
| `LSR-data/rex/README` | 595 B | `(noext)` |
| `LSR-data/rex/REX_README_FIRST_7_May_2015.pdf` | 65.1 KB | `.pdf` |
| `LSR-data/rex/REXdistributions/README.txt` | 231 B | `.txt` |
| `LSR-data/rex/RexDoc_15Oct2010.pdf` | 5.0 MB | `.pdf` |
| `LSR-data/rex/RexDoc_26Aug2016.pdf` | 5.8 MB | `.pdf` |
| `LSR-data/rex/copywrite.txt` | 761 B | `.txt` |
| `LSR-data/rex/photocellSchematic.ps` | 56.9 KB | `.ps` |
| `LSR-data/rex/rex6/README` | 6.0 KB | `(noext)` |
| `LSR-data/rex/rex6/doc/Chapter00.ps` | 6.8 KB | `.ps` |
| `LSR-data/rex/rex6/doc/Chapter01.ps` | 215.4 KB | `.ps` |
| `LSR-data/rex/rex6/doc/Chapter02.ps` | 79.8 KB | `.ps` |
| `LSR-data/rex/rex6/doc/Chapter03_intro.ps` | 7.0 KB | `.ps` |
| `LSR-data/rex/rex6/doc/Chapter03_lib.ps` | 122.8 KB | `.ps` |
| `LSR-data/rex/rex6/doc/Chapter04.ps` | 20.3 KB | `.ps` |
| `LSR-data/rex/rex6/doc/Chapter05.ps` | 17.3 KB | `.ps` |
| `LSR-data/rex/rex6/doc/Chapter06.ps` | 83.9 KB | `.ps` |
| `LSR-data/rex/rex6/doc/Chapter07.ps` | 66.7 KB | `.ps` |
| `LSR-data/rex/rex6/doc/Chapter08.ps` | 16.8 KB | `.ps` |
| `LSR-data/rex/rex6/doc/Chapter09.ps` | 339.7 KB | `.ps` |
| `LSR-data/rex/rex6/doc/rex_ataglance.ps` | 16.1 KB | `.ps` |
| `LSR-data/rex/rex7_isa/README` | 10.1 KB | `(noext)` |
| `LSR-data/rex/rex7_isa/rexDoc.pdf` | 3.3 MB | `.pdf` |
| `LSR-data/rex/rex7_isa/rex_13Oct2005.pdf` | 5.3 MB | `.pdf` |
| `LSR-data/rex/rex7_pci/Configuring ANTEC.doc` | 41.0 KB | `.doc` |
| `LSR-data/rex/rex7_pci/README_INTERRUPTS` | 2.2 KB | `(noext)` |
| `LSR-data/rex/rex7_pci/README_SUPPORTED` | 245 B | `(noext)` |
| `LSR-data/rex/rex_15Oct2010.pdf` | 5.0 MB | `.pdf` |
| `LSR-data/rex/rex_19May2009.pdf` | 5.7 MB | `.pdf` |
| `LSR-data/rex/rex_7Apr2008.pdf` | 4.7 MB | `.pdf` |
| `LSR-data/rextools/copywrite.txt` | 761 B | `.txt` |
| `LSR-data/vex/photocellSchematic.ps` | 56.9 KB | `.ps` |

Highlights:
- **pyElectrode:** `pyElectrode_0.3.0.py` plus platform binaries (`*_linux_x64`, `.dmg`, `.exe`) and `manual_pyElectrode.pdf`.
- **REX manuals / install PDFs** under `rex/` (multiple dated `rex_*.pdf`, `RexDoc_*.pdf`, QNX install instructions).
- **Licenses:** `copywrite.txt` in mex/rex/rextools/pyElectrode; MEX `license.ps`.
- **Inventory:** `lsrFtpFileDetails.csv` (legacy listing; empty descriptions).

## Tarball archives (detailed)

The following sections preserve the full per-tarball listing inventory (66 archives). Method: `tar -t` / `tar -tzf` / `gzip -dc \| tar -t` for `.tar.Z`; selective `tar -xOf` of nested README/install notes.

### Tarball headline findings

- **66 tarball archives** totaling **~0.62 GB** (of which 59 are `.tar.gz` via LFS).
- All primary archives **listed successfully** (0 list failures).
- **11 duplicate LFS payload pairs** between `REXdistributions/` and `rex7_pci/`.
- **Identical bare tars:** `rex6/config.tar` ≡ `rex7_isa/config.tar`.
- Largest tarballs: `Vex_83_source.tar.gz`, `Vex_8.3.tar.gz`, `rextools.26mar02.tar.Z`, `Dex_1.0.tar.gz`, `Rextools.tar.gz`.

## Duplicate payloads

### LFS OID duplicates (byte-identical)

- `6aee98619940…`:
  - `LSR-data/rex/REXdistributions/qnx621_Rex80_15Oct2010.tar.gz`
  - `LSR-data/rex/rex7_pci/qnx621_Rex80_15Oct2010.tar.gz`
- `52bd0c0680e1…`:
  - `LSR-data/rex/REXdistributions/qnx630Rex78_31Oct2006.tar.gz`
  - `LSR-data/rex/rex7_pci/qnx630Rex78_31Oct2006.tar.gz`
- `457f14f16259…`:
  - `LSR-data/rex/REXdistributions/qnx632_Rex79_8Oct2009.tar.gz`
  - `LSR-data/rex/rex7_pci/qnx632_Rex79_8Oct2009.tar.gz`
- `2edee69cd772…`:
  - `LSR-data/rex/REXdistributions/qnx632_Rex80_15Oct2010.tar.gz`
  - `LSR-data/rex/rex7_pci/qnx632_Rex80_15Oct2010.tar.gz`
- `e11898e192cd…`:
  - `LSR-data/rex/REXdistributions/qnx640_Rex79_8Oct2009.tar.gz`
  - `LSR-data/rex/rex7_pci/qnx640_Rex79_8Oct2009.tar.gz`
- `1ef8de341bb9…`:
  - `LSR-data/rex/REXdistributions/qnx640_Rex79smp_28Jan2011.tar.gz`
  - `LSR-data/rex/rex7_pci/qnx640_Rex79smp_28Jan2011.tar.gz`
- `62d7b16808bb…`:
  - `LSR-data/rex/REXdistributions/qnx640_Rex80_13Jan2012.tar.gz`
  - `LSR-data/rex/rex7_pci/qnx640_Rex80_13Jan2012.tar.gz`
- `4a8ac964d755…`:
  - `LSR-data/rex/REXdistributions/qnx640_Rex80smp_2May2012.tar.gz`
  - `LSR-data/rex/rex7_pci/qnx640_Rex80smp_2May2012.tar.gz`
- `0dac34d1d63e…`:
  - `LSR-data/rex/REXdistributions/rtpRex77_29Dec2005.tar.gz`
  - `LSR-data/rex/rex7_pci/rtpRex77_29Dec2005.tar.gz`
- `1a4c7662a801…`:
  - `LSR-data/rex/REXdistributions/rtpRex78_31Oct2006.tar.gz`
  - `LSR-data/rex/rex7_pci/rtpRex78_31Oct2006.tar.gz`
- `be606df2abaf…`:
  - `LSR-data/rex/REXdistributions/rtpRex79_11Jan2010.tar.gz`
  - `LSR-data/rex/rex7_pci/rtpRex79_11Jan2010.tar.gz`

### Non-LFS identical files

- `LSR-data/rex/rex6/config.tar` ≡ `LSR-data/rex/rex7_isa/config.tar` (SHA-256 `676b7dd93af65b29…`, 325.5 KB). Listing is a small QNX filesystem fragment (`bin`, `boot`, `etc`, `qnx4`, `tmp`, `usr`)—`rex6/README` notes `unzip` may live in `config.tar`.

## `dex` (9 archives)

DEX packages under `LSR-data/dex/` (platform-specific builds and related libraries such as XView). In-tree PDF `dex.pdf` exists but CSV `description` fields are empty; treat as LSR companion tooling archived beside REX.

| Path | Size | Members (files) | Top-level | Notable types | Nested README/license hits |
| --- | ---: | ---: | --- | --- | --- |
| `LSR-data/dex/Dex_1.0.tar.gz` | 46.0 MB | 1182 (999) | `Dex_1.0` | `.obj`×118, `.tlog`×87, `(noext)`×84, `.h`×83, `.c`×77, `.cpp`×74 | `Dex_1.0/libs/libTempo/ReadMe.txt`, `Dex_1.0/libs/libTempo/README`, `Dex_1.0/Dex/msvc-2010/Install/Install.isl`, `Dex_1.0/libs/libTig/hershtools/README`, `Dex_1.0/libs/libTig/hershtools/Manifest` (+6 more) |
| `LSR-data/dex/QtDex_Linux_21May2009.tar.gz` | 6.4 MB | 74 (65) | `usr` | `.f`×17, `.t`×12, `.so`×4, `.4`×2, `.5`×2, `.0`×2 | — |
| `LSR-data/dex/dex-linux-rexMatlabR12-05-09-2003.tar.gz` | 2.8 MB | 67 (64) | `rex_matlabr12` | `.f`×17, `.t`×12, `(noext)`×8, `.lp30`×2, `.d30`×2, `.iw`×1 | `rex_matlabr12/README.install` |
| `LSR-data/dex/dex-linux-rexNoMatlab-05-09-2003.tar.gz` | 2.8 MB | 67 (64) | `rex_nomatlab` | `.f`×17, `.t`×12, `(noext)`×8, `.lp30`×2, `.d30`×2, `.iw`×1 | `rex_nomatlab/README.install` |
| `LSR-data/dex/dex-linux-tempoMatlabR12-05-09-2003.tar.gz` | 2.7 MB | 64 (61) | `tempo_matlabr12` | `.f`×17, `.t`×12, `(noext)`×3, `.lp30`×2, `.d30`×2, `.iw`×1 | `tempo_matlabr12/README.install`, `tempo_matlabr12/README.install~` |
| `LSR-data/dex/dex-linux-tempoNoMatlab-05-09-2003.tar.gz` | 2.7 MB | 64 (61) | `tempo_nomatlab` | `.f`×17, `.t`×12, `(noext)`×3, `.lp30`×2, `.d30`×2, `.iw`×1 | `tempo_nomatlab/README.install`, `tempo_nomatlab/README.install~` |
| `LSR-data/dex/dex-motif-linux-16Feb2006.tar.gz` | 14.1 MB | 102 (94) | `bin`, `lib` | `.f`×17, `.so`×12, `.t`×12, `(noext)`×8, `.1`×7, `.3`×4 | — |
| `LSR-data/dex/dex_Linux_Rex_matlabr13_28Jan2005.tar.gz` | 526.6 KB | 61 (51) | `usr` | `.f`×17, `(noext)`×6, `.so`×4, `.d30`×2, `.lp30`×2, `.bp100_200`×1 | — |
| `LSR-data/dex/xview.tar.gz` | 1.9 MB | 662 (638) | `usr` | `.h`×203, `.pr`×130, `(noext)`×103, `.icon`×96, `.cursor`×30, `.h~`×25 | `usr/openwin/include/xview/notice.h`, `usr/openwin/include/xview_private/noticeimpl.h` |

### Notes per archive

#### `LSR-data/dex/Dex_1.0.tar.gz`

- **Size:** 46.0 MB (48,197,896 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1182 members, 999 files.
- **Top-level entries:** `Dex_1.0` (1182).
- **Extension counts:** `.obj`×118, `.tlog`×87, `(noext)`×84, `.h`×83, `.c`×77, `.cpp`×74, `.f`×51, `.log`×41, `.user`×38, `.pro`×32, `.ui`×27, `.hmp`×19, `.pdb`×19, `.lastbuildstate`×18, `.stash`×15.
- **README/license-like paths inside:** `Dex_1.0/libs/libTempo/ReadMe.txt`; `Dex_1.0/libs/libTempo/README`; `Dex_1.0/Dex/msvc-2010/Install/Install.isl`; `Dex_1.0/libs/libTig/hershtools/README`; `Dex_1.0/libs/libTig/hershtools/Manifest`; `Dex_1.0/libs/libTig/hershtools/README2`; `Dex_1.0/Dex/msvc-2010/Install/`; `Dex_1.0/libs/libTig/hershey/README`; `Dex_1.0/Dex/msvc-2010/Install/Install.isproj`; `Dex_1.0/libs/libTig/fonts/README`; `Dex_1.0/libs/libRex/README`
- **Sample members:** `Dex_1.0/libs/libTig/tig/BDR.f`; `Dex_1.0/libs/libTig/lib/minmax.c`; `Dex_1.0/Dex/images/exit.png`; `Dex_1.0/libs/libTempo/ReadMe.txt`; `Dex_1.0/libs/libTig/hershtools/srd.chr`; `Dex_1.0/libs/libStics/msvc64-2010/release/lregrmy.obj`; `Dex_1.0/libs/libTempo/msvc64-2010/debug/CL.read.1.tlog`; `Dex_1.0/libs/libStics/msvc64/libSticsd.vcproj`.

#### `LSR-data/dex/QtDex_Linux_21May2009.tar.gz`

- **Size:** 6.4 MB (6,698,200 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 74 members, 65 files.
- **Top-level entries:** `usr` (74).
- **Extension counts:** `.f`×17, `.t`×12, `.so`×4, `.4`×2, `.5`×2, `.0`×2, `.d30`×2, `.lp30`×2, `(noext)`×1, `.calib`×1, `.bp100_200`×1, `.bp200`×1, `.bs57_63`×1, `.bs60+120`×1, `.d100`×1.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `usr/`; `usr/local/`; `usr/local/Trolltech/`; `usr/local/Trolltech/Qt-4.5.0/`; `usr/local/Trolltech/Qt-4.5.0/lib/`; `usr/local/Trolltech/Qt-4.5.0/lib/libQtCore.so.4`; `usr/local/Trolltech/Qt-4.5.0/lib/libQtCore.4.5`; `usr/local/Trolltech/Qt-4.5.0/lib/libQtGui.so.4`.

#### `LSR-data/dex/dex-linux-rexMatlabR12-05-09-2003.tar.gz`

- **Size:** 2.8 MB (2,968,500 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 67 members, 64 files.
- **Top-level entries:** `rex_matlabr12` (67).
- **Extension counts:** `.f`×17, `.t`×12, `(noext)`×8, `.lp30`×2, `.d30`×2, `.iw`×1, `.pw`×1, `.lp13`×1, `.bs57_63`×1, `.calib`×1, `.bp200`×1, `.lphalfband`×1, `.bs60+120`×1, `.don`×1, `.dbk`×1.
- **README/license-like paths inside:** `rex_matlabr12/README.install`
- **Sample members:** `rex_matlabr12/`; `rex_matlabr12/dexlib/`; `rex_matlabr12/dexlib/fir1000.lp30.t`; `rex_matlabr12/dexlib/tmpl.iw`; `rex_matlabr12/dexlib/tmpl.pw`; `rex_matlabr12/dexlib/fir500.lp100.t`; `rex_matlabr12/dexlib/fir1000.d100.t`; `rex_matlabr12/dexlib/fir1000.bs57_63.t`.

#### `LSR-data/dex/dex-linux-rexNoMatlab-05-09-2003.tar.gz`

- **Size:** 2.8 MB (2,962,086 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 67 members, 64 files.
- **Top-level entries:** `rex_nomatlab` (67).
- **Extension counts:** `.f`×17, `.t`×12, `(noext)`×8, `.lp30`×2, `.d30`×2, `.iw`×1, `.pw`×1, `.lp13`×1, `.bs57_63`×1, `.calib`×1, `.bp200`×1, `.lphalfband`×1, `.bs60+120`×1, `.don`×1, `.dbk`×1.
- **README/license-like paths inside:** `rex_nomatlab/README.install`
- **Sample members:** `rex_nomatlab/`; `rex_nomatlab/dexlib/`; `rex_nomatlab/dexlib/fir1000.lp30.t`; `rex_nomatlab/dexlib/tmpl.iw`; `rex_nomatlab/dexlib/tmpl.pw`; `rex_nomatlab/dexlib/fir500.lp100.t`; `rex_nomatlab/dexlib/fir1000.d100.t`; `rex_nomatlab/dexlib/fir1000.bs57_63.t`.

#### `LSR-data/dex/dex-linux-tempoMatlabR12-05-09-2003.tar.gz`

- **Size:** 2.7 MB (2,828,789 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 64 members, 61 files.
- **Top-level entries:** `tempo_matlabr12` (64).
- **Extension counts:** `.f`×17, `.t`×12, `(noext)`×3, `.lp30`×2, `.d30`×2, `.iw`×1, `.pw`×1, `.lp13`×1, `.bs57_63`×1, `.calib`×1, `.bp200`×1, `.lphalfband`×1, `.bs60+120`×1, `.don`×1, `.dbk`×1.
- **README/license-like paths inside:** `tempo_matlabr12/README.install`; `tempo_matlabr12/README.install~`
- **Sample members:** `tempo_matlabr12/`; `tempo_matlabr12/dexlib/`; `tempo_matlabr12/dexlib/fir1000.lp30.t`; `tempo_matlabr12/dexlib/tmpl.iw`; `tempo_matlabr12/dexlib/tmpl.pw`; `tempo_matlabr12/dexlib/fir500.lp100.t`; `tempo_matlabr12/dexlib/fir1000.d100.t`; `tempo_matlabr12/dexlib/fir1000.bs57_63.t`.

#### `LSR-data/dex/dex-linux-tempoNoMatlab-05-09-2003.tar.gz`

- **Size:** 2.7 MB (2,822,186 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 64 members, 61 files.
- **Top-level entries:** `tempo_nomatlab` (64).
- **Extension counts:** `.f`×17, `.t`×12, `(noext)`×3, `.lp30`×2, `.d30`×2, `.iw`×1, `.pw`×1, `.lp13`×1, `.bs57_63`×1, `.calib`×1, `.bp200`×1, `.lphalfband`×1, `.bs60+120`×1, `.don`×1, `.dbk`×1.
- **README/license-like paths inside:** `tempo_nomatlab/README.install`; `tempo_nomatlab/README.install~`
- **Sample members:** `tempo_nomatlab/`; `tempo_nomatlab/dexlib/`; `tempo_nomatlab/dexlib/fir1000.lp30.t`; `tempo_nomatlab/dexlib/tmpl.iw`; `tempo_nomatlab/dexlib/tmpl.pw`; `tempo_nomatlab/dexlib/fir500.lp100.t`; `tempo_nomatlab/dexlib/fir1000.d100.t`; `tempo_nomatlab/dexlib/fir1000.bs57_63.t`.

#### `LSR-data/dex/dex-motif-linux-16Feb2006.tar.gz`

- **Size:** 14.1 MB (14,745,566 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 102 members, 94 files.
- **Top-level entries:** `lib` (91), `bin` (11).
- **Extension counts:** `.f`×17, `.so`×12, `.t`×12, `(noext)`×8, `.1`×7, `.3`×4, `.2`×3, `.map`×3, `.d30`×2, `.lp30`×2, `.o`×2, `.4`×1, `.0`×1, `.calib`×1, `.bp100_200`×1.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `lib/`; `lib/bxLibs/`; `lib/bxLibs/libChart.so`; `lib/bxLibs/libChart.so.3`; `lib/bxLibs/libChart.so.3.1`; `lib/bxLibs/libEPak.so`; `lib/bxLibs/libEPak.so.4`; `lib/bxLibs/libEPak.so.4.0`.

#### `LSR-data/dex/dex_Linux_Rex_matlabr13_28Jan2005.tar.gz`

- **Size:** 526.6 KB (539,276 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 61 members, 51 files.
- **Top-level entries:** `usr` (61).
- **Extension counts:** `.f`×17, `(noext)`×6, `.so`×4, `.d30`×2, `.lp30`×2, `.bp100_200`×1, `.bp200`×1, `.bs57_63`×1, `.bs60+120`×1, `.d100`×1, `.lphalfband`×1, `.lp13`×1, `.lp100`×1, `.d`×1, `.dbk`×1.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `usr/`; `usr/local/`; `usr/local/matlabr13/`; `usr/local/matlabr13/extern/`; `usr/local/matlabr13/extern/lib/`; `usr/local/matlabr13/extern/lib/glnx86/`; `usr/local/matlabr13/extern/lib/glnx86/libeng.so`; `usr/local/matlabr13/extern/lib/glnx86/libmat.so`.

#### `LSR-data/dex/xview.tar.gz`

- **Size:** 1.9 MB (2,035,078 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 662 members, 638 files.
- **Top-level entries:** `usr` (662).
- **Extension counts:** `.h`×203, `.pr`×130, `(noext)`×103, `.icon`×96, `.cursor`×30, `.h~`×25, `.info`×9, `.1x`×9, `.xbm`×6, `.sed`×6, `(dotfile)`×3, `.txt`×3, `.a`×2, `.so`×2, `.3`×2.
- **README/license-like paths inside:** `usr/openwin/include/xview/notice.h`; `usr/openwin/include/xview_private/noticeimpl.h`
- **Sample members:** `usr/openwin/`; `usr/openwin/include/`; `usr/openwin/include/olgx/`; `usr/openwin/include/olgx/olgx.h`; `usr/openwin/include/olgx_private/`; `usr/openwin/include/olgx_private/busy.h`; `usr/openwin/include/olgx_private/grey.h`; `usr/openwin/include/olgx_private/olgx_impl.h`.

## `mex` (6 archives)

MEX: LSR real-time multi-unit spike sorter (see `LSR-data/mex/readme.txt`). License-gated; many program files historically encrypted. Tarballs here are QNX/RTP/Linux install trees plus `mmdr`.

| Path | Size | Members (files) | Top-level | Notable types | Nested README/license hits |
| --- | ---: | ---: | --- | --- | --- |
| `LSR-data/mex/QtMex_Linux_12Jun2008.tar.gz` | 4.1 MB | 8 (7) | `Mex`, `lib` | `.3`×3, `.4`×3, `(noext)`×1 | — |
| `LSR-data/mex/mmdr.tar.gz` | 34.1 KB | 16 (14) | `mmdr` | `(noext)`×3, `.m`×3, `.c`×2, `.h`×1, `.mexw32`×1, `.mexa64`×1 | — |
| `LSR-data/mex/qnx632Mex29_22Apr2011.tar.gz` | 287.8 KB | 116 (109) | `installMex.txt`, `installMex29`, `mex2.9`, `usr` | `.c`×37, `.h`×26, `(noext)`×20, `.wgtw`×12, `.wgtd`×5, `.0`×2 | `installMex.txt`, `installMex29` |
| `LSR-data/mex/qnx640Mex29_22Apr2011.tar.gz` | 283.9 KB | 116 (109) | `installMex.txt`, `installMex29`, `mex2.9`, `usr` | `.c`×37, `.h`×26, `(noext)`×20, `.wgtw`×12, `.wgtd`×5, `.0`×2 | `installMex.txt`, `installMex29` |
| `LSR-data/mex/qnx640Mex29smp_16Jun2011.tar.gz` | 287.9 KB | 117 (110) | `installMex.txt`, `installMex29smp`, `mex2.9smp`, `usr` | `.c`×38, `.h`×26, `(noext)`×18, `.wgtw`×12, `.wgtd`×5, `.0`×2 | `installMex29smp`, `installMex.txt` |
| `LSR-data/mex/rtpMex29_22Apr2011.tar.gz` | 289.5 KB | 122 (113) | `installMex.txt`, `installMex29`, `mex2.9`, `usr` | `.c`×37, `.h`×26, `(noext)`×24, `.wgtw`×12, `.wgtd`×5, `.0`×2 | `installMex.txt`, `installMex29` |

### Notes per archive

#### `LSR-data/mex/QtMex_Linux_12Jun2008.tar.gz`

- **Size:** 4.1 MB (4,256,437 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 8 members, 7 files.
- **Top-level entries:** `lib` (7), `Mex` (1).
- **Extension counts:** `.3`×3, `.4`×3, `(noext)`×1.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `lib/`; `lib/libQtCore.so.4.2.3`; `lib/libQtGui.so.4.2.3`; `lib/libQtOpenGL.so.4.2.3`; `lib/libQtCore.so.4`; `lib/libQtGui.so.4`; `lib/libQtOpenGL.so.4`; `Mex`.

#### `LSR-data/mex/mmdr.tar.gz`

- **Size:** 34.1 KB (34,953 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 16 members, 14 files.
- **Top-level entries:** `mmdr` (16).
- **Extension counts:** `(noext)`×3, `.m`×3, `.c`×2, `.h`×1, `.mexw32`×1, `.mexa64`×1, `.mexglx`×1, `.exp`×1, `.lib`×1.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `mmdr/`; `mmdr/CVS/`; `mmdr/CVS/Root`; `mmdr/CVS/Repository`; `mmdr/CVS/Entries`; `mmdr/linetok.c`; `mmdr/makeUnix_mmdr.m`; `mmdr/makeWin32_mmdr.m`.

#### `LSR-data/mex/qnx632Mex29_22Apr2011.tar.gz`

- **Size:** 287.8 KB (294,677 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 116 members, 109 files.
- **Top-level entries:** `mex2.9` (110), `usr` (4), `installMex.txt` (1), `installMex29` (1).
- **Extension counts:** `.c`×37, `.h`×26, `(noext)`×20, `.wgtw`×12, `.wgtd`×5, `.0`×2, `.wgtm`×2, `.txt`×1, `.dfn`×1, `.wsp`×1, `.wgtp`×1, `.wgti`×1.
- **README/license-like paths inside:** `installMex.txt`; `installMex29`
- **Sample members:** `installMex.txt`; `installMex29`; `usr/`; `usr/lib/`; `usr/lib/libpwrdaq.so.1.0`; `usr/lib/libpowerdaq32.so.1.0`; `mex2.9/`; `mex2.9/abapp.dfn`.

#### `LSR-data/mex/qnx640Mex29_22Apr2011.tar.gz`

- **Size:** 283.9 KB (290,711 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 116 members, 109 files.
- **Top-level entries:** `mex2.9` (110), `usr` (4), `installMex.txt` (1), `installMex29` (1).
- **Extension counts:** `.c`×37, `.h`×26, `(noext)`×20, `.wgtw`×12, `.wgtd`×5, `.0`×2, `.wgtm`×2, `.txt`×1, `.dfn`×1, `.wsp`×1, `.wgtp`×1, `.wgti`×1.
- **README/license-like paths inside:** `installMex.txt`; `installMex29`
- **Sample members:** `installMex.txt`; `installMex29`; `usr/`; `usr/lib/`; `usr/lib/libpwrdaq.so.1.0`; `usr/lib/libpowerdaq32.so.1.0`; `mex2.9/`; `mex2.9/abapp.dfn`.

#### `LSR-data/mex/qnx640Mex29smp_16Jun2011.tar.gz`

- **Size:** 287.9 KB (294,849 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 117 members, 110 files.
- **Top-level entries:** `mex2.9smp` (111), `usr` (4), `installMex.txt` (1), `installMex29smp` (1).
- **Extension counts:** `.c`×38, `.h`×26, `(noext)`×18, `.wgtw`×12, `.wgtd`×5, `.0`×2, `.wgtm`×2, `.txt`×1, `.dfn`×1, `.wsp`×1, `.gcc`×1, `.c~`×1, `.wgtp`×1, `.wgti`×1.
- **README/license-like paths inside:** `installMex29smp`; `installMex.txt`
- **Sample members:** `installMex29smp`; `installMex.txt`; `usr/`; `usr/lib/`; `usr/lib/libpwrdaq.so.1.0`; `usr/lib/libpowerdaq32.so.1.0`; `mex2.9smp/`; `mex2.9smp/abapp.dfn`.

#### `LSR-data/mex/rtpMex29_22Apr2011.tar.gz`

- **Size:** 289.5 KB (296,493 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 122 members, 113 files.
- **Top-level entries:** `mex2.9` (116), `usr` (4), `installMex.txt` (1), `installMex29` (1).
- **Extension counts:** `.c`×37, `.h`×26, `(noext)`×24, `.wgtw`×12, `.wgtd`×5, `.0`×2, `.wgtm`×2, `.txt`×1, `.dfn`×1, `.wsp`×1, `.wgtp`×1, `.18`×1.
- **README/license-like paths inside:** `installMex.txt`; `installMex29`
- **Sample members:** `installMex.txt`; `installMex29`; `usr/`; `usr/lib/`; `usr/lib/libpowerdaq32.so.1.0`; `usr/lib/libpwrdaq.so.1.0`; `mex2.9/`; `mex2.9/abapp.dfn`.

## `rex` (38 archives)

REX: NIH LSR real-time data acquisition and lab control for QNX/RTP (see `LSR-data/rex/README`, `REXdistributions/README.txt`). Versioned OS-matched distributions; older trees under `rex4`/`rex6`/`rex7_*`.

| Path | Size | Members (files) | Top-level | Notable types | Nested README/license hits |
| --- | ---: | ---: | --- | --- | --- |
| `LSR-data/rex/REXdistributions/linux_rex822_25Oct2016.tar.gz` | 6.3 MB | 957 (882) | `rex8.2.2` | `.c`×181, `.h`×180, `.f`×102, `.cpp`×95, `(noext)`×93, `.ui`×50 | `rex8.2.2/libtig/fonts/Fonts.Sun/README`, `rex8.2.2/libtig/hershtools/README`, `rex8.2.2/libtig/fonts/README`, `rex8.2.2/libtig/hershtools/Manifest`, `rex8.2.2/libtig/hershey/README` (+3 more) |
| `LSR-data/rex/REXdistributions/linux_rex823_15Feb2017.tar.gz` | 1.9 MB | 863 (795) | `rex8.2.3` | `.c`×174, `.h`×158, `.f`×102, `(noext)`×81, `.cpp`×69, `.ui`×40 | `rex8.2.3/libtig/README`, `rex8.2.3/libtig/hershtools/README`, `rex8.2.3/libtig/fonts/Fonts.Sun/README`, `rex8.2.3/libtig/hershey/README`, `rex8.2.3/libtig/hershtools/README2` (+3 more) |
| `LSR-data/rex/REXdistributions/linux_rex82_1Sep2016.tar.gz` | 6.3 MB | 946 (871) | `rex8.2` | `.c`×181, `.h`×180, `.f`×102, `.cpp`×95, `(noext)`×87, `.ui`×50 | `rex8.2/libtig/hershtools/Manifest`, `rex8.2/libtig/fonts/Fonts.Sun/README`, `rex8.2/libtig/fonts/README`, `rex8.2/libtig/hershey/README`, `rex8.2/libtig/hershtools/README` (+3 more) |
| `LSR-data/rex/REXdistributions/qnx621_Rex80_15Oct2010.tar.gz` | 3.2 MB | 1132 (1050) | `rex8.0` | `.c`×245, `(noext)`×192, `.h`×187, `.f`×102, `.wgtd`×49, `.html`×48 | `rex8.0/hdr/README`, `rex8.0/sset/DOS/README`, `rex8.0/sset/tstVexPatterns/readme`, `rex8.0/tigLib/hershtools/README2`, `rex8.0/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/REXdistributions/qnx630Rex78_31Oct2006.tar.gz` | 2.9 MB | 1199 (1122) | `rex7.8` | `.c`×234, `(noext)`×192, `.h`×179, `.f`×102, `.wgtd`×84, `.html`×48 | `rex7.8/hdr/README`, `rex7.8/sset/DOS/README`, `rex7.8/sset/tstVexPatterns/readme`, `rex7.8/tigLib/hershtools/README2`, `rex7.8/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/REXdistributions/qnx632_Rex79_8Oct2009.tar.gz` | 3.6 MB | 1135 (1057) | `rex7.9` | `.c`×242, `(noext)`×203, `.h`×188, `.f`×102, `.wgtd`×48, `.html`×48 | `rex7.9/hdr/README`, `rex7.9/sset/DOS/README`, `rex7.9/sset/tstVexPatterns/readme`, `rex7.9/tigLib/hershtools/README2`, `rex7.9/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/REXdistributions/qnx632_Rex80_15Oct2010.tar.gz` | 3.6 MB | 1158 (1080) | `rex8.0` | `.c`×245, `(noext)`×200, `.h`×192, `.f`×102, `.wgtd`×49, `.html`×48 | `rex8.0/hdr/README`, `rex8.0/sset/DOS/README`, `rex8.0/sset/tstVexPatterns/readme`, `rex8.0/tigLib/hershtools/README2`, `rex8.0/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/REXdistributions/qnx640_Rex79_8Oct2009.tar.gz` | 3.5 MB | 1133 (1055) | `rex7.9` | `.c`×241, `(noext)`×204, `.h`×188, `.f`×102, `.wgtd`×48, `.html`×48 | `rex7.9/hdr/README`, `rex7.9/sset/DOS/README`, `rex7.9/sset/tstVexPatterns/readme`, `rex7.9/tigLib/hershtools/README2`, `rex7.9/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/REXdistributions/qnx640_Rex79smp_28Jan2011.tar.gz` | 3.9 MB | 1159 (1081) | `rex7.9smp` | `.c`×253, `(noext)`×207, `.h`×188, `.f`×102, `.wgtd`×55, `.html`×48 | `rex7.9smp/hdr/README`, `rex7.9smp/sset/DOS/README`, `rex7.9smp/sset/tstVexPatterns/readme`, `rex7.9smp/tigLib/hershtools/README2`, `rex7.9smp/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/REXdistributions/qnx640_Rex80_13Jan2012.tar.gz` | 3.5 MB | 1127 (1049) | `rex8.0` | `.c`×241, `(noext)`×205, `.h`×183, `.f`×102, `.wgtd`×48, `.html`×48 | `rex8.0/hdr/README`, `rex8.0/sset/DOS/README`, `rex8.0/sset/tstVexPatterns/readme`, `rex8.0/tigLib/hershtools/README2`, `rex8.0/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/REXdistributions/qnx640_Rex80smp_2May2012.tar.gz` | 3.7 MB | 1156 (1078) | `rex8.0smp` | `.c`×254, `(noext)`×206, `.h`×186, `.f`×102, `.wgtd`×55, `.html`×48 | `rex8.0smp/tigLib/fonts/README`, `rex8.0smp/tigLib/fonts/Fonts.Sun/README`, `rex8.0smp/tigLib/README`, `rex8.0smp/tigLib/hershtools/README`, `rex8.0smp/tigLib/hershtools/README2` (+5 more) |
| `LSR-data/rex/REXdistributions/qnx650_sp1_Rex80_17Sep2014.tar.gz` | 3.5 MB | 1128 (1050) | `rex8.0` | `.c`×242, `(noext)`×204, `.h`×183, `.f`×102, `.wgtd`×48, `.html`×48 | `rex8.0/tigLib/fonts/Fonts.Sun/README`, `rex8.0/tigLib/fonts/README`, `rex8.0/tigLib/hershtools/README2`, `rex8.0/tigLib/hershtools/README`, `rex8.0/tigLib/hershtools/Manifest` (+5 more) |
| `LSR-data/rex/REXdistributions/qnx650_sp1_Rex80smp_17Sep2014.tar.gz` | 3.7 MB | 1165 (1087) | `rex8.0smp` | `.c`×256, `(noext)`×205, `.h`×186, `.f`×102, `.wgtd`×55, `.html`×48 | `rex8.0smp/tigLib/fonts/Fonts.Sun/README`, `rex8.0smp/tigLib/fonts/README`, `rex8.0smp/tigLib/hershtools/README2`, `rex8.0smp/tigLib/hershtools/README`, `rex8.0smp/tigLib/hershtools/Manifest` (+5 more) |
| `LSR-data/rex/REXdistributions/qnx650_sp1_rex8.1smp_11May2016.tar.gz` | 3.8 MB | 1191 (1113) | `rex8.1smp` | `.c`×258, `(noext)`×209, `.h`×192, `.f`×102, `.wgtd`×55, `.html`×48 | `rex8.1smp/tigLib/fonts/Fonts.Sun/README`, `rex8.1smp/tigLib/fonts/README`, `rex8.1smp/tigLib/hershtools/README2`, `rex8.1smp/tigLib/hershtools/README`, `rex8.1smp/tigLib/hershtools/Manifest` (+5 more) |
| `LSR-data/rex/REXdistributions/rtpRex77_29Dec2005.tar.gz` | 5.6 MB | 1161 (1084) | `rex7.7` | `.c`×238, `(noext)`×183, `.h`×176, `.f`×102, `.wgtd`×84, `.html`×48 | `rex7.7/hdr/README`, `rex7.7/sset/DOS/README`, `rex7.7/sset/tstVexPatterns/readme`, `rex7.7/tigLib/hershtools/README2`, `rex7.7/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/REXdistributions/rtpRex78_31Oct2006.tar.gz` | 1.7 MB | 1122 (1045) | `rex7.8` | `.c`×235, `.h`×175, `(noext)`×167, `.f`×102, `.wgtd`×84, `.html`×48 | `rex7.8/hdr/README`, `rex7.8/tigLib/hershtools/README2`, `rex7.8/tigLib/hershtools/README`, `rex7.8/tigLib/hershtools/Manifest`, `rex7.8/tigLib/hershey/README` (+3 more) |
| `LSR-data/rex/REXdistributions/rtpRex79_11Jan2010.tar.gz` | 3.3 MB | 1140 (1058) | `rex7.9` | `.c`×245, `(noext)`×199, `.h`×188, `.f`×102, `.wgtd`×48, `.html`×48 | `rex7.9/hdr/README`, `rex7.9/sset/DOS/README`, `rex7.9/sset/tstVexPatterns/readme`, `rex7.9/tigLib/hershtools/README2`, `rex7.9/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/electrodeCntrl.tar.gz` | 34.4 KB | 112 (98) | `electrodeCntrl` | `(noext)`×43, `.h`×26, `.cc`×10, `.wgtd`×6, `.wgtp`×3, `(dotfile)`×2 | — |
| `LSR-data/rex/newDual.tar` | 500.0 KB | 14 (14) | `etc`, `lib`, `tmp`, `usr` | `(noext)`×9, `.so`×2, `.2`×2, `.conf`×1 | — |
| `LSR-data/rex/rex4/rex_4-3b.tar` | 3.3 MB | 603 (603) | `rex` | `.c`×208, `.o`×116, `(noext)`×99, `.h`×91, `.3`×21, `.d`×11 | `rex/sys/stdio/README`, `rex/sys/stdio/README_FIRST`, `rex/sset/msg_ex_dos/README`, `rex/hdr/README` |
| `LSR-data/rex/rex6/config.tar` | 325.5 KB | 13 (13) | `bin`, `boot`, `etc`, `qnx4`, `tmp`, `usr` | `(noext)`×6, `.1`×1, `.pci_safe`×1, `.aha7scsi`×1, `.mk`×1, `.pal`×1 | `boot/README_REX` |
| `LSR-data/rex/rex7_isa/config.tar` | 325.5 KB | 13 (13) | `bin`, `boot`, `etc`, `qnx4`, `tmp`, `usr` | `(noext)`×6, `.1`×1, `.pci_safe`×1, `.aha7scsi`×1, `.mk`×1, `.pal`×1 | `boot/README_REX` |
| `LSR-data/rex/rex7_pci/jed.tar.gz` | 556.5 KB | 194 (187) | `root`, `usr` | `.sl`×135, `.txt`×27, `.hlp`×9, `(noext)`×3, `.info`×3, `(dotfile)`×1 | `usr/local/jed/lib/colors/README`, `usr/local/jed/doc/README` |
| `LSR-data/rex/rex7_pci/profibus_Rex80smp_25May2011.tar.gz` | 4.0 MB | 1161 (1083) | `rex8.0smp` | `.c`×254, `(noext)`×207, `.h`×189, `.f`×102, `.wgtd`×55, `.html`×48 | `rex8.0smp/hdr/README`, `rex8.0smp/sset/DOS/README`, `rex8.0smp/sset/tstVexPatterns/readme`, `rex8.0smp/tigLib/hershtools/README2`, `rex8.0smp/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/rex7_pci/qnx621_Rex80_15Oct2010.tar.gz` | 3.2 MB | 1132 (1050) | `rex8.0` | `.c`×245, `(noext)`×192, `.h`×187, `.f`×102, `.wgtd`×49, `.html`×48 | `rex8.0/hdr/README`, `rex8.0/sset/DOS/README`, `rex8.0/sset/tstVexPatterns/readme`, `rex8.0/tigLib/hershtools/README2`, `rex8.0/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/rex7_pci/qnx630Rex78_31Oct2006.tar.gz` | 2.9 MB | 1199 (1122) | `rex7.8` | `.c`×234, `(noext)`×192, `.h`×179, `.f`×102, `.wgtd`×84, `.html`×48 | `rex7.8/hdr/README`, `rex7.8/sset/DOS/README`, `rex7.8/sset/tstVexPatterns/readme`, `rex7.8/tigLib/hershtools/README2`, `rex7.8/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/rex7_pci/qnx632_Rex79_8Oct2009.tar.gz` | 3.6 MB | 1135 (1057) | `rex7.9` | `.c`×242, `(noext)`×203, `.h`×188, `.f`×102, `.wgtd`×48, `.html`×48 | `rex7.9/hdr/README`, `rex7.9/sset/DOS/README`, `rex7.9/sset/tstVexPatterns/readme`, `rex7.9/tigLib/hershtools/README2`, `rex7.9/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/rex7_pci/qnx632_Rex80_15Oct2010.tar.gz` | 3.6 MB | 1158 (1080) | `rex8.0` | `.c`×245, `(noext)`×200, `.h`×192, `.f`×102, `.wgtd`×49, `.html`×48 | `rex8.0/hdr/README`, `rex8.0/sset/DOS/README`, `rex8.0/sset/tstVexPatterns/readme`, `rex8.0/tigLib/hershtools/README2`, `rex8.0/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/rex7_pci/qnx640_Rex79_8Oct2009.tar.gz` | 3.5 MB | 1133 (1055) | `rex7.9` | `.c`×241, `(noext)`×204, `.h`×188, `.f`×102, `.wgtd`×48, `.html`×48 | `rex7.9/hdr/README`, `rex7.9/sset/DOS/README`, `rex7.9/sset/tstVexPatterns/readme`, `rex7.9/tigLib/hershtools/README2`, `rex7.9/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/rex7_pci/qnx640_Rex79smp_28Jan2011.tar.gz` | 3.9 MB | 1159 (1081) | `rex7.9smp` | `.c`×253, `(noext)`×207, `.h`×188, `.f`×102, `.wgtd`×55, `.html`×48 | `rex7.9smp/hdr/README`, `rex7.9smp/sset/DOS/README`, `rex7.9smp/sset/tstVexPatterns/readme`, `rex7.9smp/tigLib/hershtools/README2`, `rex7.9smp/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/rex7_pci/qnx640_Rex80_13Jan2012.tar.gz` | 3.5 MB | 1127 (1049) | `rex8.0` | `.c`×241, `(noext)`×205, `.h`×183, `.f`×102, `.wgtd`×48, `.html`×48 | `rex8.0/hdr/README`, `rex8.0/sset/DOS/README`, `rex8.0/sset/tstVexPatterns/readme`, `rex8.0/tigLib/hershtools/README2`, `rex8.0/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/rex7_pci/qnx640_Rex80smp_2May2012.tar.gz` | 3.7 MB | 1156 (1078) | `rex8.0smp` | `.c`×254, `(noext)`×206, `.h`×186, `.f`×102, `.wgtd`×55, `.html`×48 | `rex8.0smp/tigLib/fonts/README`, `rex8.0smp/tigLib/fonts/Fonts.Sun/README`, `rex8.0smp/tigLib/README`, `rex8.0smp/tigLib/hershtools/README`, `rex8.0smp/tigLib/hershtools/README2` (+5 more) |
| `LSR-data/rex/rex7_pci/ras.tar` | 480.0 KB | 69 (65) | `ras` | `.c`×20, `.h`×15, `(noext)`×13, `.wgtw`×10, `.wgtm`×3, `.wgti`×1 | — |
| `LSR-data/rex/rex7_pci/rtpLocal_4Oct2002.tar` | 8.8 MB | 662 (620) | `etc`, `usr` | `.vim`×203, `.sl`×135, `.txt`×96, `(noext)`×50, `.afm`×39, `.1`×21 | `usr/local/jed/lib/colors/README`, `usr/local/jed/doc/README`, `usr/local/share/vim/vim56/tutor/README.txt`, `usr/local/share/vim/vim56/tools/ccfilter_README.txt`, `usr/local/share/vim/vim56/tools/README.txt` (+3 more) |
| `LSR-data/rex/rex7_pci/rtpRex77_29Dec2005.tar.gz` | 5.6 MB | 1161 (1084) | `rex7.7` | `.c`×238, `(noext)`×183, `.h`×176, `.f`×102, `.wgtd`×84, `.html`×48 | `rex7.7/hdr/README`, `rex7.7/sset/DOS/README`, `rex7.7/sset/tstVexPatterns/readme`, `rex7.7/tigLib/hershtools/README2`, `rex7.7/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/rex7_pci/rtpRex78_31Oct2006.tar.gz` | 1.7 MB | 1122 (1045) | `rex7.8` | `.c`×235, `.h`×175, `(noext)`×167, `.f`×102, `.wgtd`×84, `.html`×48 | `rex7.8/hdr/README`, `rex7.8/tigLib/hershtools/README2`, `rex7.8/tigLib/hershtools/README`, `rex7.8/tigLib/hershtools/Manifest`, `rex7.8/tigLib/hershey/README` (+3 more) |
| `LSR-data/rex/rex7_pci/rtpRex79_11Jan2010.tar.gz` | 3.3 MB | 1140 (1058) | `rex7.9` | `.c`×245, `(noext)`×199, `.h`×188, `.f`×102, `.wgtd`×48, `.html`×48 | `rex7.9/hdr/README`, `rex7.9/sset/DOS/README`, `rex7.9/sset/tstVexPatterns/readme`, `rex7.9/tigLib/hershtools/README2`, `rex7.9/tigLib/hershtools/README` (+5 more) |
| `LSR-data/rex/rex7_pci/rtpSpot_7Apr2008.tar.gz` | 89.3 KB | 14 (13) | `spot` | `.h`×3, `.c`×3, `.y`×2, `(dotfile)`×2, `.l`×1, `(noext)`×1 | — |

### Notes per archive

#### `LSR-data/rex/REXdistributions/linux_rex822_25Oct2016.tar.gz`

- **Size:** 6.3 MB (6,637,260 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 957 members, 882 files.
- **Top-level entries:** `rex8.2.2` (957).
- **Extension counts:** `.c`×181, `.h`×180, `.f`×102, `.cpp`×95, `(noext)`×93, `.ui`×50, `.hmp`×19, `.pro`×16, `.o`×15, `.d`×15, `.user`×14, `.f6bec2b`×13, `.chr`×11, `.h,v`×8, `(dotfile)`×8.
- **README/license-like paths inside:** `rex8.2.2/libtig/fonts/Fonts.Sun/README`; `rex8.2.2/libtig/hershtools/README`; `rex8.2.2/libtig/fonts/README`; `rex8.2.2/libtig/hershtools/Manifest`; `rex8.2.2/libtig/hershey/README`; `rex8.2.2/hdr/README`; `rex8.2.2/libtig/hershtools/README2`; `rex8.2.2/libtig/README`
- **Sample members:** `rex8.2.2/libtig/fonts/Fonts.Ascii/TB.f`; `rex8.2.2/rline_old/build-debug/mainwindow.o`; `rex8.2.2/procSwitch/processSelector.ui`; `rex8.2.2/libneuron/lib/symmQR2.c`; `rex8.2.2/hdr/lsr_driver.h`; `rex8.2.2/sset/MT_JWMSpot`; `rex8.2.2/GLewind/dataDisplay.cpp`; `rex8.2.2/libtig/hershtools/hplot.c.orig`.

#### `LSR-data/rex/REXdistributions/linux_rex823_15Feb2017.tar.gz`

- **Size:** 1.9 MB (1,995,207 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 863 members, 795 files.
- **Top-level entries:** `rex8.2.3` (863).
- **Extension counts:** `.c`×174, `.h`×158, `.f`×102, `(noext)`×81, `.cpp`×69, `.ui`×40, `.hmp`×19, `.d`×15, `.74e09ea`×13, `.user`×13, `.pro`×12, `.f6bec2b`×12, `.chr`×11, `.stash`×10, `.h,v`×8.
- **README/license-like paths inside:** `rex8.2.3/libtig/README`; `rex8.2.3/libtig/hershtools/README`; `rex8.2.3/libtig/fonts/Fonts.Sun/README`; `rex8.2.3/libtig/hershey/README`; `rex8.2.3/libtig/hershtools/README2`; `rex8.2.3/libtig/fonts/README`; `rex8.2.3/libtig/hershtools/Manifest`; `rex8.2.3/hdr/README`
- **Sample members:** `rex8.2.3/libtig/fonts/Vax.fonts/SCR.f`; `rex8.2.3/libtig/fonts/Fonts.Ascii/TR`; `rex8.2.3/librex/itoa_RL.c`; `rex8.2.3/libneuron/include/square.h`; `rex8.2.3/sset/linuxMonkGL.d`; `rex8.2.3/int/libint.pro.user.2d79748`; `rex8.2.3/libtig/hershtools/vfont.c.orig`; `rex8.2.3/libtig/fonts/Fonts.Ascii/BDR`.

#### `LSR-data/rex/REXdistributions/linux_rex82_1Sep2016.tar.gz`

- **Size:** 6.3 MB (6,602,684 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 946 members, 871 files.
- **Top-level entries:** `rex8.2` (946).
- **Extension counts:** `.c`×181, `.h`×180, `.f`×102, `.cpp`×95, `(noext)`×87, `.ui`×50, `.hmp`×19, `.pro`×16, `.o`×15, `.user`×14, `.d`×13, `.f6bec2b`×13, `.chr`×11, `.h,v`×8, `(dotfile)`×8.
- **README/license-like paths inside:** `rex8.2/libtig/hershtools/Manifest`; `rex8.2/libtig/fonts/Fonts.Sun/README`; `rex8.2/libtig/fonts/README`; `rex8.2/libtig/hershey/README`; `rex8.2/libtig/hershtools/README`; `rex8.2/libtig/README`; `rex8.2/hdr/README`; `rex8.2/libtig/hershtools/README2`
- **Sample members:** `rex8.2/libtig/fonts/Fonts.Qnx/STD.f`; `rex8.2/libtig/fonts/Fonts.Ascii/HRD`; `rex8.2/ewind/._ewind.pro`; `rex8.2/toolBar/eyeoffsetdialog.h`; `rex8.2/GLewind/ui_mainwindow.h`; `rex8.2/libneuron/include/hdr.h`; `rex8.2/libtig/fonts/Fonts.Sun/TR.f`; `rex8.2/hdr/ni.h`.

#### `LSR-data/rex/REXdistributions/qnx621_Rex80_15Oct2010.tar.gz`

- **Size:** 3.2 MB (3,404,067 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1132 members, 1050 files.
- **Top-level entries:** `rex8.0` (1132).
- **Extension counts:** `.c`×245, `(noext)`×192, `.h`×187, `.f`×102, `.wgtd`×49, `.html`×48, `.d`×28, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×15, `.chr`×11, `.gif`×10, `.wgtp`×10, `.wsp`×8.
- **README/license-like paths inside:** `rex8.0/hdr/README`; `rex8.0/sset/DOS/README`; `rex8.0/sset/tstVexPatterns/readme`; `rex8.0/tigLib/hershtools/README2`; `rex8.0/tigLib/hershtools/README`; `rex8.0/tigLib/hershtools/Manifest`; `rex8.0/tigLib/hershey/README`; `rex8.0/tigLib/README`; `rex8.0/tigLib/fonts/README`; `rex8.0/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex8.0/`; `rex8.0/Make_flags`; `rex8.0/act/`; `rex8.0/act/ramp.c`; `rex8.0/act/off_eye.c`; `rex8.0/act/ustatus.c`; `rex8.0/act/cal.c`; `rex8.0/act/wd_set.c`.

#### `LSR-data/rex/REXdistributions/qnx630Rex78_31Oct2006.tar.gz`

- **Size:** 2.9 MB (3,069,630 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1199 members, 1122 files.
- **Top-level entries:** `rex7.8` (1199).
- **Extension counts:** `.c`×234, `(noext)`×192, `.h`×179, `.f`×102, `.wgtd`×84, `.html`×48, `.wgtw`×30, `.gcc`×27, `.wgtm`×27, `.wgtp`×22, `.d`×22, `.hmp`×19, `.cc`×19, `.wgti`×14, `.o`×12.
- **README/license-like paths inside:** `rex7.8/hdr/README`; `rex7.8/sset/DOS/README`; `rex7.8/sset/tstVexPatterns/readme`; `rex7.8/tigLib/hershtools/README2`; `rex7.8/tigLib/hershtools/README`; `rex7.8/tigLib/hershtools/Manifest`; `rex7.8/tigLib/hershey/README`; `rex7.8/tigLib/README`; `rex7.8/tigLib/fonts/README`; `rex7.8/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.8/`; `rex7.8/Make_flags`; `rex7.8/act/`; `rex7.8/act/ramp.c`; `rex7.8/act/off_eye.c`; `rex7.8/act/ustatus.c`; `rex7.8/act/cal.c`; `rex7.8/act/wd_set.c`.

#### `LSR-data/rex/REXdistributions/qnx632_Rex79_8Oct2009.tar.gz`

- **Size:** 3.6 MB (3,737,482 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1135 members, 1057 files.
- **Top-level entries:** `rex7.9` (1135).
- **Extension counts:** `.c`×242, `(noext)`×203, `.h`×188, `.f`×102, `.wgtd`×48, `.html`×48, `.d`×27, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×15, `.chr`×11, `.gif`×10, `.wgtp`×10, `.wgti`×8.
- **README/license-like paths inside:** `rex7.9/hdr/README`; `rex7.9/sset/DOS/README`; `rex7.9/sset/tstVexPatterns/readme`; `rex7.9/tigLib/hershtools/README2`; `rex7.9/tigLib/hershtools/README`; `rex7.9/tigLib/hershtools/Manifest`; `rex7.9/tigLib/hershey/README`; `rex7.9/tigLib/README`; `rex7.9/tigLib/fonts/README`; `rex7.9/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.9/`; `rex7.9/Make_flags`; `rex7.9/act/`; `rex7.9/act/ramp.c`; `rex7.9/act/off_eye.c`; `rex7.9/act/ustatus.c`; `rex7.9/act/cal.c`; `rex7.9/act/wd_set.c`.

#### `LSR-data/rex/REXdistributions/qnx632_Rex80_15Oct2010.tar.gz`

- **Size:** 3.6 MB (3,799,918 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1158 members, 1080 files.
- **Top-level entries:** `rex8.0` (1158).
- **Extension counts:** `.c`×245, `(noext)`×200, `.h`×192, `.f`×102, `.wgtd`×49, `.html`×48, `.d`×28, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.gcc`×15, `.wgtm`×15, `.chr`×11, `.gif`×10, `.wgtp`×10.
- **README/license-like paths inside:** `rex8.0/hdr/README`; `rex8.0/sset/DOS/README`; `rex8.0/sset/tstVexPatterns/readme`; `rex8.0/tigLib/hershtools/README2`; `rex8.0/tigLib/hershtools/README`; `rex8.0/tigLib/hershtools/Manifest`; `rex8.0/tigLib/hershey/README`; `rex8.0/tigLib/README`; `rex8.0/tigLib/fonts/README`; `rex8.0/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex8.0/`; `rex8.0/Make_flags`; `rex8.0/act/`; `rex8.0/act/ramp.c`; `rex8.0/act/off_eye.c`; `rex8.0/act/ustatus.c`; `rex8.0/act/cal.c`; `rex8.0/act/wd_set.c`.

#### `LSR-data/rex/REXdistributions/qnx640_Rex79_8Oct2009.tar.gz`

- **Size:** 3.5 MB (3,681,342 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1133 members, 1055 files.
- **Top-level entries:** `rex7.9` (1133).
- **Extension counts:** `.c`×241, `(noext)`×204, `.h`×188, `.f`×102, `.wgtd`×48, `.html`×48, `.d`×27, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×15, `.chr`×11, `.gif`×10, `.wgtp`×10, `.wgti`×8.
- **README/license-like paths inside:** `rex7.9/hdr/README`; `rex7.9/sset/DOS/README`; `rex7.9/sset/tstVexPatterns/readme`; `rex7.9/tigLib/hershtools/README2`; `rex7.9/tigLib/hershtools/README`; `rex7.9/tigLib/hershtools/Manifest`; `rex7.9/tigLib/hershey/README`; `rex7.9/tigLib/README`; `rex7.9/tigLib/fonts/README`; `rex7.9/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.9/`; `rex7.9/Make_flags`; `rex7.9/act/`; `rex7.9/act/ramp.c`; `rex7.9/act/off_eye.c`; `rex7.9/act/ustatus.c`; `rex7.9/act/cal.c`; `rex7.9/act/wd_set.c`.

#### `LSR-data/rex/REXdistributions/qnx640_Rex79smp_28Jan2011.tar.gz`

- **Size:** 3.9 MB (4,137,108 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1159 members, 1081 files.
- **Top-level entries:** `rex7.9smp` (1159).
- **Extension counts:** `.c`×253, `(noext)`×207, `.h`×188, `.f`×102, `.wgtd`×55, `.html`×48, `.d`×27, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×16, `.wgtp`×11, `.chr`×11, `.gif`×10, `.wgti`×8.
- **README/license-like paths inside:** `rex7.9smp/hdr/README`; `rex7.9smp/sset/DOS/README`; `rex7.9smp/sset/tstVexPatterns/readme`; `rex7.9smp/tigLib/hershtools/README2`; `rex7.9smp/tigLib/hershtools/README`; `rex7.9smp/tigLib/hershtools/Manifest`; `rex7.9smp/tigLib/hershey/README`; `rex7.9smp/tigLib/README`; `rex7.9smp/tigLib/fonts/README`; `rex7.9smp/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.9smp/`; `rex7.9smp/Make_flags`; `rex7.9smp/act/`; `rex7.9smp/act/ramp.c`; `rex7.9smp/act/off_eye.c`; `rex7.9smp/act/ustatus.c`; `rex7.9smp/act/cal.c`; `rex7.9smp/act/wd_set.c`.

#### `LSR-data/rex/REXdistributions/qnx640_Rex80_13Jan2012.tar.gz`

- **Size:** 3.5 MB (3,679,356 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1127 members, 1049 files.
- **Top-level entries:** `rex8.0` (1127).
- **Extension counts:** `.c`×241, `(noext)`×205, `.h`×183, `.f`×102, `.wgtd`×48, `.html`×48, `.d`×26, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×15, `.chr`×11, `.gif`×10, `.wgtp`×10, `.wgti`×8.
- **README/license-like paths inside:** `rex8.0/hdr/README`; `rex8.0/sset/DOS/README`; `rex8.0/sset/tstVexPatterns/readme`; `rex8.0/tigLib/hershtools/README2`; `rex8.0/tigLib/hershtools/README`; `rex8.0/tigLib/hershtools/Manifest`; `rex8.0/tigLib/hershey/README`; `rex8.0/tigLib/README`; `rex8.0/tigLib/fonts/README`; `rex8.0/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex8.0/`; `rex8.0/Make_flags`; `rex8.0/act/`; `rex8.0/act/ramp.c`; `rex8.0/act/off_eye.c`; `rex8.0/act/ustatus.c`; `rex8.0/act/cal.c`; `rex8.0/act/wd_set.c`.

#### `LSR-data/rex/REXdistributions/qnx640_Rex80smp_2May2012.tar.gz`

- **Size:** 3.7 MB (3,845,849 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1156 members, 1078 files.
- **Top-level entries:** `rex8.0smp` (1156).
- **Extension counts:** `.c`×254, `(noext)`×206, `.h`×186, `.f`×102, `.wgtd`×55, `.html`×48, `.d`×27, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×16, `.wgtp`×11, `.chr`×11, `.gif`×10, `.dfn`×8.
- **README/license-like paths inside:** `rex8.0smp/tigLib/fonts/README`; `rex8.0smp/tigLib/fonts/Fonts.Sun/README`; `rex8.0smp/tigLib/README`; `rex8.0smp/tigLib/hershtools/README`; `rex8.0smp/tigLib/hershtools/README2`; `rex8.0smp/tigLib/hershtools/Manifest`; `rex8.0smp/tigLib/hershey/README`; `rex8.0smp/sset/DOS/README`; `rex8.0smp/sset/tstVexPatterns/readme`; `rex8.0smp/hdr/README`
- **Sample members:** `rex8.0smp/`; `rex8.0smp/rline/`; `rex8.0smp/rline/Makefile`; `rex8.0smp/rline/src/`; `rex8.0smp/rline/src/init.c`; `rex8.0smp/rline/src/indHfiles`; `rex8.0smp/rline/src/Makefile`; `rex8.0smp/rline/src/manageWin.c`.

#### `LSR-data/rex/REXdistributions/qnx650_sp1_Rex80_17Sep2014.tar.gz`

- **Size:** 3.5 MB (3,709,137 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1128 members, 1050 files.
- **Top-level entries:** `rex8.0` (1128).
- **Extension counts:** `.c`×242, `(noext)`×204, `.h`×183, `.f`×102, `.wgtd`×48, `.html`×48, `.d`×26, `.hmp`×19, `.wgtw`×19, `.cc`×19, `.wgtm`×15, `.chr`×11, `.gif`×10, `.wgtp`×10, `.h,v`×8.
- **README/license-like paths inside:** `rex8.0/tigLib/fonts/Fonts.Sun/README`; `rex8.0/tigLib/fonts/README`; `rex8.0/tigLib/hershtools/README2`; `rex8.0/tigLib/hershtools/README`; `rex8.0/tigLib/hershtools/Manifest`; `rex8.0/tigLib/hershey/README`; `rex8.0/tigLib/README`; `rex8.0/hdr/README`; `rex8.0/sset/DOS/README`; `rex8.0/sset/tstVexPatterns/readme`
- **Sample members:** `rex8.0/`; `rex8.0/ACUC/`; `rex8.0/ACUC/id_rsa`; `rex8.0/ACUC/id_rsa.pub`; `rex8.0/ACUC/monkeyAlert.sh`; `rex8.0/ACUC/monkeyAlert.sh~`; `rex8.0/neuronLib/`; `rex8.0/neuronLib/lib/`.

#### `LSR-data/rex/REXdistributions/qnx650_sp1_Rex80smp_17Sep2014.tar.gz`

- **Size:** 3.7 MB (3,893,073 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1165 members, 1087 files.
- **Top-level entries:** `rex8.0smp` (1165).
- **Extension counts:** `.c`×256, `(noext)`×205, `.h`×186, `.f`×102, `.wgtd`×55, `.html`×48, `.d`×32, `.hmp`×19, `.wgtw`×19, `.cc`×19, `.wgtm`×16, `.chr`×11, `.wgtp`×11, `.gif`×10, `.h,v`×8.
- **README/license-like paths inside:** `rex8.0smp/tigLib/fonts/Fonts.Sun/README`; `rex8.0smp/tigLib/fonts/README`; `rex8.0smp/tigLib/hershtools/README2`; `rex8.0smp/tigLib/hershtools/README`; `rex8.0smp/tigLib/hershtools/Manifest`; `rex8.0smp/tigLib/hershey/README`; `rex8.0smp/tigLib/README`; `rex8.0smp/hdr/README`; `rex8.0smp/sset/DOS/README`; `rex8.0smp/sset/tstVexPatterns/readme`
- **Sample members:** `rex8.0smp/`; `rex8.0smp/ACUC/`; `rex8.0smp/ACUC/id_rsa`; `rex8.0smp/ACUC/id_rsa.pub`; `rex8.0smp/ACUC/monkeyAlert.sh`; `rex8.0smp/ACUC/monkeyAlert.sh~`; `rex8.0smp/neuronLib/`; `rex8.0smp/neuronLib/lib/`.

#### `LSR-data/rex/REXdistributions/qnx650_sp1_rex8.1smp_11May2016.tar.gz`

- **Size:** 3.8 MB (3,982,461 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1191 members, 1113 files.
- **Top-level entries:** `rex8.1smp` (1191).
- **Extension counts:** `.c`×258, `(noext)`×209, `.h`×192, `.f`×102, `.wgtd`×55, `.html`×48, `.d`×36, `.hmp`×19, `.wgtw`×19, `.cc`×19, `.wgtm`×16, `.chr`×11, `.h~`×11, `.wgtp`×11, `.gif`×10.
- **README/license-like paths inside:** `rex8.1smp/tigLib/fonts/Fonts.Sun/README`; `rex8.1smp/tigLib/fonts/README`; `rex8.1smp/tigLib/hershtools/README2`; `rex8.1smp/tigLib/hershtools/README`; `rex8.1smp/tigLib/hershtools/Manifest`; `rex8.1smp/tigLib/hershey/README`; `rex8.1smp/tigLib/README`; `rex8.1smp/hdr/README`; `rex8.1smp/sset/DOS/README`; `rex8.1smp/sset/tstVexPatterns/readme`
- **Sample members:** `rex8.1smp/`; `rex8.1smp/ACUC/`; `rex8.1smp/ACUC/id_rsa`; `rex8.1smp/ACUC/id_rsa.pub`; `rex8.1smp/ACUC/monkeyAlert.sh`; `rex8.1smp/ACUC/monkeyAlert.sh~`; `rex8.1smp/neuronLib/`; `rex8.1smp/neuronLib/lib/`.

#### `LSR-data/rex/REXdistributions/rtpRex77_29Dec2005.tar.gz`

- **Size:** 5.6 MB (5,909,984 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1161 members, 1084 files.
- **Top-level entries:** `rex7.7` (1161).
- **Extension counts:** `.c`×238, `(noext)`×183, `.h`×176, `.f`×102, `.wgtd`×84, `.html`×48, `.wgtw`×30, `.wgtm`×27, `.d`×22, `.wgtp`×21, `.hmp`×19, `.cc`×19, `.chr`×11, `.gif`×10, `.wgti`×9.
- **README/license-like paths inside:** `rex7.7/hdr/README`; `rex7.7/sset/DOS/README`; `rex7.7/sset/tstVexPatterns/readme`; `rex7.7/tigLib/hershtools/README2`; `rex7.7/tigLib/hershtools/README`; `rex7.7/tigLib/hershtools/Manifest`; `rex7.7/tigLib/hershey/README`; `rex7.7/tigLib/README`; `rex7.7/tigLib/fonts/README`; `rex7.7/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.7/`; `rex7.7/Make_flags`; `rex7.7/act/`; `rex7.7/act/ramp.c`; `rex7.7/act/off_eye.c`; `rex7.7/act/ustatus.c`; `rex7.7/act/cal.c`; `rex7.7/act/wd_set.c`.

#### `LSR-data/rex/REXdistributions/rtpRex78_31Oct2006.tar.gz`

- **Size:** 1.7 MB (1,731,742 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1122 members, 1045 files.
- **Top-level entries:** `rex7.8` (1122).
- **Extension counts:** `.c`×235, `.h`×175, `(noext)`×167, `.f`×102, `.wgtd`×84, `.html`×48, `.wgtw`×30, `.wgtm`×27, `.d`×24, `.wgtp`×21, `.hmp`×19, `.cc`×19, `.chr`×11, `.gif`×10, `.wgti`×9.
- **README/license-like paths inside:** `rex7.8/hdr/README`; `rex7.8/tigLib/hershtools/README2`; `rex7.8/tigLib/hershtools/README`; `rex7.8/tigLib/hershtools/Manifest`; `rex7.8/tigLib/hershey/README`; `rex7.8/tigLib/README`; `rex7.8/tigLib/fonts/README`; `rex7.8/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.8/`; `rex7.8/Make_flags`; `rex7.8/act/`; `rex7.8/act/ramp.c`; `rex7.8/act/off_eye.c`; `rex7.8/act/ustatus.c`; `rex7.8/act/cal.c`; `rex7.8/act/wd_set.c`.

#### `LSR-data/rex/REXdistributions/rtpRex79_11Jan2010.tar.gz`

- **Size:** 3.3 MB (3,421,184 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1140 members, 1058 files.
- **Top-level entries:** `rex7.9` (1140).
- **Extension counts:** `.c`×245, `(noext)`×199, `.h`×188, `.f`×102, `.wgtd`×48, `.html`×48, `.d`×29, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×15, `.chr`×11, `.gif`×10, `.wgtp`×10, `.wsp`×8.
- **README/license-like paths inside:** `rex7.9/hdr/README`; `rex7.9/sset/DOS/README`; `rex7.9/sset/tstVexPatterns/readme`; `rex7.9/tigLib/hershtools/README2`; `rex7.9/tigLib/hershtools/README`; `rex7.9/tigLib/hershtools/Manifest`; `rex7.9/tigLib/hershey/README`; `rex7.9/tigLib/README`; `rex7.9/tigLib/fonts/README`; `rex7.9/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.9/`; `rex7.9/Make_flags`; `rex7.9/act/`; `rex7.9/act/ramp.c`; `rex7.9/act/off_eye.c`; `rex7.9/act/ustatus.c`; `rex7.9/act/cal.c`; `rex7.9/act/wd_set.c`.

#### `LSR-data/rex/electrodeCntrl.tar.gz`

- **Size:** 34.4 KB (35,248 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 112 members, 98 files.
- **Top-level entries:** `electrodeCntrl` (112).
- **Extension counts:** `(noext)`×43, `.h`×26, `.cc`×10, `.wgtd`×6, `.wgtp`×3, `(dotfile)`×2, `.dfn`×2, `.wsp`×2, `.wgtw`×2, `.wgti`×2.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `electrodeCntrl/`; `electrodeCntrl/CVS/`; `electrodeCntrl/CVS/Root`; `electrodeCntrl/CVS/Repository`; `electrodeCntrl/CVS/Entries`; `electrodeCntrl/.cdtproject`; `electrodeCntrl/.project`; `electrodeCntrl/qnx640/`.

#### `LSR-data/rex/newDual.tar`

- **Size:** 500.0 KB (512,000 bytes); kind `.tar`.
- **Git storage:** regular git object.
- **Listing:** 14 members, 14 files.
- **Top-level entries:** `usr` (6), `etc` (5), `lib` (2), `tmp` (1).
- **Extension counts:** `(noext)`×9, `.so`×2, `.2`×2, `.conf`×1.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `tmp/tar_dual`; `usr/bin/crttrap`; `lib/dll/devg-radeon.so`; `lib/dll/gri-photon.so`; `usr/photon/bin/io-graphics`; `usr/lib/libphrender.so.2`; `usr/lib/libgri.so.2`; `etc/system/enum/devices/graphics`.

#### `LSR-data/rex/rex4/rex_4-3b.tar`

- **Size:** 3.3 MB (3,452,416 bytes); kind `.tar`.
- **Git storage:** regular git object.
- **Listing:** 603 members, 603 files.
- **Top-level entries:** `rex` (603).
- **Extension counts:** `.c`×208, `.o`×116, `(noext)`×99, `.h`×91, `.3`×21, `.d`×11, `.s`×9, `.map`×8, `.bak`×5, `.err`×4, `.lib`×4, `(dotfile)`×3, `.g_sav`×2, `.h_sav`×2, `.l`×2.
- **README/license-like paths inside:** `rex/sys/stdio/README`; `rex/sys/stdio/README_FIRST`; `rex/sset/msg_ex_dos/README`; `rex/hdr/README`
- **Sample members:** `rex`; `rex/sys`; `rex/sys/stdio`; `rex/sys/stdio/Makefile.inc`; `rex/sys/stdio/README`; `rex/sys/stdio/clrerr.c`; `rex/sys/stdio/README_FIRST`; `rex/sys/stdio/fclose.c`.

#### `LSR-data/rex/rex6/config.tar`

- **Size:** 325.5 KB (333,312 bytes); kind `.tar`.
- **Git storage:** regular git object.
- **Listing:** 13 members, 13 files.
- **Top-level entries:** `boot` (3), `qnx4` (3), `usr` (3), `bin` (2), `etc` (1), `tmp` (1).
- **Extension counts:** `(noext)`×6, `.1`×1, `.pci_safe`×1, `.aha7scsi`×1, `.mk`×1, `.pal`×1, `.wgtp`×1, `.def`×1.
- **README/license-like paths inside:** `boot/README_REX`
- **Sample members:** `etc/config/sysinit.1`; `boot/README_REX`; `boot/go_kernel`; `boot/build/lsr.pci_safe`; `tmp/versions_list`; `bin/qmake`; `bin/Fsys.aha7scsi`; `usr/local/bin/zip`.

#### `LSR-data/rex/rex7_isa/config.tar`

- **Size:** 325.5 KB (333,312 bytes); kind `.tar`.
- **Git storage:** regular git object.
- **Listing:** 13 members, 13 files.
- **Top-level entries:** `boot` (3), `qnx4` (3), `usr` (3), `bin` (2), `etc` (1), `tmp` (1).
- **Extension counts:** `(noext)`×6, `.1`×1, `.pci_safe`×1, `.aha7scsi`×1, `.mk`×1, `.pal`×1, `.wgtp`×1, `.def`×1.
- **README/license-like paths inside:** `boot/README_REX`
- **Sample members:** `etc/config/sysinit.1`; `boot/README_REX`; `boot/go_kernel`; `boot/build/lsr.pci_safe`; `tmp/versions_list`; `bin/qmake`; `bin/Fsys.aha7scsi`; `usr/local/bin/zip`.

#### `LSR-data/rex/rex7_pci/jed.tar.gz`

- **Size:** 556.5 KB (569,897 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 194 members, 187 files.
- **Top-level entries:** `usr` (193), `root` (1).
- **Extension counts:** `.sl`×135, `.txt`×27, `.hlp`×9, `(noext)`×3, `.info`×3, `(dotfile)`×1, `.tm`×1, `.dat`×1, `.rc`×1, `.sl_orig`×1, `.sl~`×1, `.3in`×1, `.2in`×1, `.1in`×1, `.tex`×1.
- **README/license-like paths inside:** `usr/local/jed/lib/colors/README`; `usr/local/jed/doc/README`
- **Sample members:** `root/.jedrc`; `usr/local/jed/`; `usr/local/jed/lib/`; `usr/local/jed/lib/yankpop.sl`; `usr/local/jed/lib/wordstar.sl`; `usr/local/jed/lib/wordstar.hlp`; `usr/local/jed/lib/wmenu.sl`; `usr/local/jed/lib/wmark.sl`.

#### `LSR-data/rex/rex7_pci/profibus_Rex80smp_25May2011.tar.gz`

- **Size:** 4.0 MB (4,184,018 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1161 members, 1083 files.
- **Top-level entries:** `rex8.0smp` (1161).
- **Extension counts:** `.c`×254, `(noext)`×207, `.h`×189, `.f`×102, `.wgtd`×55, `.html`×48, `.d`×27, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×16, `.wgtp`×11, `.chr`×11, `.gif`×10, `.wgti`×8.
- **README/license-like paths inside:** `rex8.0smp/hdr/README`; `rex8.0smp/sset/DOS/README`; `rex8.0smp/sset/tstVexPatterns/readme`; `rex8.0smp/tigLib/hershtools/README2`; `rex8.0smp/tigLib/hershtools/README`; `rex8.0smp/tigLib/hershtools/Manifest`; `rex8.0smp/tigLib/hershey/README`; `rex8.0smp/tigLib/README`; `rex8.0smp/tigLib/fonts/README`; `rex8.0smp/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex8.0smp/`; `rex8.0smp/Make_flags`; `rex8.0smp/act/`; `rex8.0smp/act/ramp.c`; `rex8.0smp/act/off_eye.c`; `rex8.0smp/act/ustatus.c`; `rex8.0smp/act/cal.c`; `rex8.0smp/act/wd_set.c`.

#### `LSR-data/rex/rex7_pci/qnx621_Rex80_15Oct2010.tar.gz`

- **Size:** 3.2 MB (3,404,067 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1132 members, 1050 files.
- **Top-level entries:** `rex8.0` (1132).
- **Extension counts:** `.c`×245, `(noext)`×192, `.h`×187, `.f`×102, `.wgtd`×49, `.html`×48, `.d`×28, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×15, `.chr`×11, `.gif`×10, `.wgtp`×10, `.wsp`×8.
- **README/license-like paths inside:** `rex8.0/hdr/README`; `rex8.0/sset/DOS/README`; `rex8.0/sset/tstVexPatterns/readme`; `rex8.0/tigLib/hershtools/README2`; `rex8.0/tigLib/hershtools/README`; `rex8.0/tigLib/hershtools/Manifest`; `rex8.0/tigLib/hershey/README`; `rex8.0/tigLib/README`; `rex8.0/tigLib/fonts/README`; `rex8.0/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex8.0/`; `rex8.0/Make_flags`; `rex8.0/act/`; `rex8.0/act/ramp.c`; `rex8.0/act/off_eye.c`; `rex8.0/act/ustatus.c`; `rex8.0/act/cal.c`; `rex8.0/act/wd_set.c`.

#### `LSR-data/rex/rex7_pci/qnx630Rex78_31Oct2006.tar.gz`

- **Size:** 2.9 MB (3,069,630 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1199 members, 1122 files.
- **Top-level entries:** `rex7.8` (1199).
- **Extension counts:** `.c`×234, `(noext)`×192, `.h`×179, `.f`×102, `.wgtd`×84, `.html`×48, `.wgtw`×30, `.gcc`×27, `.wgtm`×27, `.wgtp`×22, `.d`×22, `.hmp`×19, `.cc`×19, `.wgti`×14, `.o`×12.
- **README/license-like paths inside:** `rex7.8/hdr/README`; `rex7.8/sset/DOS/README`; `rex7.8/sset/tstVexPatterns/readme`; `rex7.8/tigLib/hershtools/README2`; `rex7.8/tigLib/hershtools/README`; `rex7.8/tigLib/hershtools/Manifest`; `rex7.8/tigLib/hershey/README`; `rex7.8/tigLib/README`; `rex7.8/tigLib/fonts/README`; `rex7.8/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.8/`; `rex7.8/Make_flags`; `rex7.8/act/`; `rex7.8/act/ramp.c`; `rex7.8/act/off_eye.c`; `rex7.8/act/ustatus.c`; `rex7.8/act/cal.c`; `rex7.8/act/wd_set.c`.

#### `LSR-data/rex/rex7_pci/qnx632_Rex79_8Oct2009.tar.gz`

- **Size:** 3.6 MB (3,737,482 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1135 members, 1057 files.
- **Top-level entries:** `rex7.9` (1135).
- **Extension counts:** `.c`×242, `(noext)`×203, `.h`×188, `.f`×102, `.wgtd`×48, `.html`×48, `.d`×27, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×15, `.chr`×11, `.gif`×10, `.wgtp`×10, `.wgti`×8.
- **README/license-like paths inside:** `rex7.9/hdr/README`; `rex7.9/sset/DOS/README`; `rex7.9/sset/tstVexPatterns/readme`; `rex7.9/tigLib/hershtools/README2`; `rex7.9/tigLib/hershtools/README`; `rex7.9/tigLib/hershtools/Manifest`; `rex7.9/tigLib/hershey/README`; `rex7.9/tigLib/README`; `rex7.9/tigLib/fonts/README`; `rex7.9/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.9/`; `rex7.9/Make_flags`; `rex7.9/act/`; `rex7.9/act/ramp.c`; `rex7.9/act/off_eye.c`; `rex7.9/act/ustatus.c`; `rex7.9/act/cal.c`; `rex7.9/act/wd_set.c`.

#### `LSR-data/rex/rex7_pci/qnx632_Rex80_15Oct2010.tar.gz`

- **Size:** 3.6 MB (3,799,918 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1158 members, 1080 files.
- **Top-level entries:** `rex8.0` (1158).
- **Extension counts:** `.c`×245, `(noext)`×200, `.h`×192, `.f`×102, `.wgtd`×49, `.html`×48, `.d`×28, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.gcc`×15, `.wgtm`×15, `.chr`×11, `.gif`×10, `.wgtp`×10.
- **README/license-like paths inside:** `rex8.0/hdr/README`; `rex8.0/sset/DOS/README`; `rex8.0/sset/tstVexPatterns/readme`; `rex8.0/tigLib/hershtools/README2`; `rex8.0/tigLib/hershtools/README`; `rex8.0/tigLib/hershtools/Manifest`; `rex8.0/tigLib/hershey/README`; `rex8.0/tigLib/README`; `rex8.0/tigLib/fonts/README`; `rex8.0/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex8.0/`; `rex8.0/Make_flags`; `rex8.0/act/`; `rex8.0/act/ramp.c`; `rex8.0/act/off_eye.c`; `rex8.0/act/ustatus.c`; `rex8.0/act/cal.c`; `rex8.0/act/wd_set.c`.

#### `LSR-data/rex/rex7_pci/qnx640_Rex79_8Oct2009.tar.gz`

- **Size:** 3.5 MB (3,681,342 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1133 members, 1055 files.
- **Top-level entries:** `rex7.9` (1133).
- **Extension counts:** `.c`×241, `(noext)`×204, `.h`×188, `.f`×102, `.wgtd`×48, `.html`×48, `.d`×27, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×15, `.chr`×11, `.gif`×10, `.wgtp`×10, `.wgti`×8.
- **README/license-like paths inside:** `rex7.9/hdr/README`; `rex7.9/sset/DOS/README`; `rex7.9/sset/tstVexPatterns/readme`; `rex7.9/tigLib/hershtools/README2`; `rex7.9/tigLib/hershtools/README`; `rex7.9/tigLib/hershtools/Manifest`; `rex7.9/tigLib/hershey/README`; `rex7.9/tigLib/README`; `rex7.9/tigLib/fonts/README`; `rex7.9/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.9/`; `rex7.9/Make_flags`; `rex7.9/act/`; `rex7.9/act/ramp.c`; `rex7.9/act/off_eye.c`; `rex7.9/act/ustatus.c`; `rex7.9/act/cal.c`; `rex7.9/act/wd_set.c`.

#### `LSR-data/rex/rex7_pci/qnx640_Rex79smp_28Jan2011.tar.gz`

- **Size:** 3.9 MB (4,137,108 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1159 members, 1081 files.
- **Top-level entries:** `rex7.9smp` (1159).
- **Extension counts:** `.c`×253, `(noext)`×207, `.h`×188, `.f`×102, `.wgtd`×55, `.html`×48, `.d`×27, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×16, `.wgtp`×11, `.chr`×11, `.gif`×10, `.wgti`×8.
- **README/license-like paths inside:** `rex7.9smp/hdr/README`; `rex7.9smp/sset/DOS/README`; `rex7.9smp/sset/tstVexPatterns/readme`; `rex7.9smp/tigLib/hershtools/README2`; `rex7.9smp/tigLib/hershtools/README`; `rex7.9smp/tigLib/hershtools/Manifest`; `rex7.9smp/tigLib/hershey/README`; `rex7.9smp/tigLib/README`; `rex7.9smp/tigLib/fonts/README`; `rex7.9smp/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.9smp/`; `rex7.9smp/Make_flags`; `rex7.9smp/act/`; `rex7.9smp/act/ramp.c`; `rex7.9smp/act/off_eye.c`; `rex7.9smp/act/ustatus.c`; `rex7.9smp/act/cal.c`; `rex7.9smp/act/wd_set.c`.

#### `LSR-data/rex/rex7_pci/qnx640_Rex80_13Jan2012.tar.gz`

- **Size:** 3.5 MB (3,679,356 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1127 members, 1049 files.
- **Top-level entries:** `rex8.0` (1127).
- **Extension counts:** `.c`×241, `(noext)`×205, `.h`×183, `.f`×102, `.wgtd`×48, `.html`×48, `.d`×26, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×15, `.chr`×11, `.gif`×10, `.wgtp`×10, `.wgti`×8.
- **README/license-like paths inside:** `rex8.0/hdr/README`; `rex8.0/sset/DOS/README`; `rex8.0/sset/tstVexPatterns/readme`; `rex8.0/tigLib/hershtools/README2`; `rex8.0/tigLib/hershtools/README`; `rex8.0/tigLib/hershtools/Manifest`; `rex8.0/tigLib/hershey/README`; `rex8.0/tigLib/README`; `rex8.0/tigLib/fonts/README`; `rex8.0/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex8.0/`; `rex8.0/Make_flags`; `rex8.0/act/`; `rex8.0/act/ramp.c`; `rex8.0/act/off_eye.c`; `rex8.0/act/ustatus.c`; `rex8.0/act/cal.c`; `rex8.0/act/wd_set.c`.

#### `LSR-data/rex/rex7_pci/qnx640_Rex80smp_2May2012.tar.gz`

- **Size:** 3.7 MB (3,845,849 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1156 members, 1078 files.
- **Top-level entries:** `rex8.0smp` (1156).
- **Extension counts:** `.c`×254, `(noext)`×206, `.h`×186, `.f`×102, `.wgtd`×55, `.html`×48, `.d`×27, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×16, `.wgtp`×11, `.chr`×11, `.gif`×10, `.dfn`×8.
- **README/license-like paths inside:** `rex8.0smp/tigLib/fonts/README`; `rex8.0smp/tigLib/fonts/Fonts.Sun/README`; `rex8.0smp/tigLib/README`; `rex8.0smp/tigLib/hershtools/README`; `rex8.0smp/tigLib/hershtools/README2`; `rex8.0smp/tigLib/hershtools/Manifest`; `rex8.0smp/tigLib/hershey/README`; `rex8.0smp/sset/DOS/README`; `rex8.0smp/sset/tstVexPatterns/readme`; `rex8.0smp/hdr/README`
- **Sample members:** `rex8.0smp/`; `rex8.0smp/rline/`; `rex8.0smp/rline/Makefile`; `rex8.0smp/rline/src/`; `rex8.0smp/rline/src/init.c`; `rex8.0smp/rline/src/indHfiles`; `rex8.0smp/rline/src/Makefile`; `rex8.0smp/rline/src/manageWin.c`.

#### `LSR-data/rex/rex7_pci/ras.tar`

- **Size:** 480.0 KB (491,520 bytes); kind `.tar`.
- **Git storage:** regular git object.
- **Listing:** 69 members, 65 files.
- **Top-level entries:** `ras` (69).
- **Extension counts:** `.c`×20, `.h`×15, `(noext)`×13, `.wgtw`×10, `.wgtm`×3, `.wgti`×1, `.wgtd`×1, `.wsp`×1, `.dfn`×1.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `ras/`; `ras/src/`; `ras/src/indSfiles`; `ras/src/indOfiles`; `ras/src/indHfiles`; `ras/src/initRasters.c`; `ras/src/abevents.h`; `ras/src/fileTools.c`.

#### `LSR-data/rex/rex7_pci/rtpLocal_4Oct2002.tar`

- **Size:** 8.8 MB (9,277,440 bytes); kind `.tar`.
- **Git storage:** regular git object.
- **Listing:** 662 members, 620 files.
- **Top-level entries:** `usr` (652), `etc` (10).
- **Extension counts:** `.vim`×203, `.sl`×135, `.txt`×96, `(noext)`×50, `.afm`×39, `.1`×21, `.enc`×16, `.hlp`×9, `.hdr`×7, `.mo`×6, `.pl`×4, `.c`×4, `.cfg`×3, `.sh`×3, `.info`×3.
- **README/license-like paths inside:** `usr/local/jed/lib/colors/README`; `usr/local/jed/doc/README`; `usr/local/share/vim/vim56/tutor/README.txt`; `usr/local/share/vim/vim56/tools/ccfilter_README.txt`; `usr/local/share/vim/vim56/tools/README.txt`; `usr/local/share/vim/vim56/macros/README.txt`; `usr/local/share/vim/vim56/macros/urm/README.txt`; `usr/local/share/vim/vim56/macros/maze/README.txt`
- **Sample members:** `etc/rc.d/rc.local`; `etc/printers/lsr_pse.cfg`; `etc/printers/lsr_psj.cfg`; `etc/printcap`; `etc/exports`; `etc/passwd`; `etc/lpd_start`; `etc/profile.d/`.

#### `LSR-data/rex/rex7_pci/rtpRex77_29Dec2005.tar.gz`

- **Size:** 5.6 MB (5,909,984 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1161 members, 1084 files.
- **Top-level entries:** `rex7.7` (1161).
- **Extension counts:** `.c`×238, `(noext)`×183, `.h`×176, `.f`×102, `.wgtd`×84, `.html`×48, `.wgtw`×30, `.wgtm`×27, `.d`×22, `.wgtp`×21, `.hmp`×19, `.cc`×19, `.chr`×11, `.gif`×10, `.wgti`×9.
- **README/license-like paths inside:** `rex7.7/hdr/README`; `rex7.7/sset/DOS/README`; `rex7.7/sset/tstVexPatterns/readme`; `rex7.7/tigLib/hershtools/README2`; `rex7.7/tigLib/hershtools/README`; `rex7.7/tigLib/hershtools/Manifest`; `rex7.7/tigLib/hershey/README`; `rex7.7/tigLib/README`; `rex7.7/tigLib/fonts/README`; `rex7.7/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.7/`; `rex7.7/Make_flags`; `rex7.7/act/`; `rex7.7/act/ramp.c`; `rex7.7/act/off_eye.c`; `rex7.7/act/ustatus.c`; `rex7.7/act/cal.c`; `rex7.7/act/wd_set.c`.

#### `LSR-data/rex/rex7_pci/rtpRex78_31Oct2006.tar.gz`

- **Size:** 1.7 MB (1,731,742 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1122 members, 1045 files.
- **Top-level entries:** `rex7.8` (1122).
- **Extension counts:** `.c`×235, `.h`×175, `(noext)`×167, `.f`×102, `.wgtd`×84, `.html`×48, `.wgtw`×30, `.wgtm`×27, `.d`×24, `.wgtp`×21, `.hmp`×19, `.cc`×19, `.chr`×11, `.gif`×10, `.wgti`×9.
- **README/license-like paths inside:** `rex7.8/hdr/README`; `rex7.8/tigLib/hershtools/README2`; `rex7.8/tigLib/hershtools/README`; `rex7.8/tigLib/hershtools/Manifest`; `rex7.8/tigLib/hershey/README`; `rex7.8/tigLib/README`; `rex7.8/tigLib/fonts/README`; `rex7.8/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.8/`; `rex7.8/Make_flags`; `rex7.8/act/`; `rex7.8/act/ramp.c`; `rex7.8/act/off_eye.c`; `rex7.8/act/ustatus.c`; `rex7.8/act/cal.c`; `rex7.8/act/wd_set.c`.

#### `LSR-data/rex/rex7_pci/rtpRex79_11Jan2010.tar.gz`

- **Size:** 3.3 MB (3,421,184 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 1140 members, 1058 files.
- **Top-level entries:** `rex7.9` (1140).
- **Extension counts:** `.c`×245, `(noext)`×199, `.h`×188, `.f`×102, `.wgtd`×48, `.html`×48, `.d`×29, `.wgtw`×19, `.hmp`×19, `.cc`×19, `.wgtm`×15, `.chr`×11, `.gif`×10, `.wgtp`×10, `.wsp`×8.
- **README/license-like paths inside:** `rex7.9/hdr/README`; `rex7.9/sset/DOS/README`; `rex7.9/sset/tstVexPatterns/readme`; `rex7.9/tigLib/hershtools/README2`; `rex7.9/tigLib/hershtools/README`; `rex7.9/tigLib/hershtools/Manifest`; `rex7.9/tigLib/hershey/README`; `rex7.9/tigLib/README`; `rex7.9/tigLib/fonts/README`; `rex7.9/tigLib/fonts/Fonts.Sun/README`
- **Sample members:** `rex7.9/`; `rex7.9/Make_flags`; `rex7.9/act/`; `rex7.9/act/ramp.c`; `rex7.9/act/off_eye.c`; `rex7.9/act/ustatus.c`; `rex7.9/act/cal.c`; `rex7.9/act/wd_set.c`.

#### `LSR-data/rex/rex7_pci/rtpSpot_7Apr2008.tar.gz`

- **Size:** 89.3 KB (91,400 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 14 members, 13 files.
- **Top-level entries:** `spot` (14).
- **Extension counts:** `.h`×3, `.c`×3, `.y`×2, `(dotfile)`×2, `.l`×1, `(noext)`×1, `.lex`×1.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `spot/`; `spot/spot.h`; `spot/sp.h`; `spot/sp.l`; `spot/sp.y`; `spot/main.c`; `spot/.nfsX3`; `spot/Makefile`.

## `rextools` (6 archives)

Rextools / analysis helpers for REX data (Matlab tools, QNX/RTP tools, VMware bits). See nested Readme files and `copywrite.txt`.

| Path | Size | Members (files) | Top-level | Notable types | Nested README/license hits |
| --- | ---: | ---: | --- | --- | --- |
| `LSR-data/rextools/MatlabRextools.tar.gz` | 475.3 KB | 69 (65) | `LSR`, `Readme.txt`, `copywrite.txt`, `mrdr` | `.m`×43, `.h`×8, `.txt`×3, `.c`×3, `.pdb`×2, `(noext)`×1 | `LSR/do_install`, `LSR/Readme.m`, `LSR/copywrite.txt`, `copywrite.txt`, `Readme.txt` |
| `LSR-data/rextools/Rextools.tar.gz` | 42.3 MB | 2366 (2008) | `Rextools` | `.o`×250, `(noext)`×246, `.obj`×236, `.c`×197, `.h`×148, `.tlog`×144 | `Rextools/libs/libTempo/README`, `Rextools/Qt541/libs/libTempo/ReadMe.txt`, `Rextools/libs/libTig/hershtools/README2`, `Rextools/Qt541/libs/libTig/hershtools/Manifest`, `Rextools/libs/libTig/hershey/README` (+13 more) |
| `LSR-data/rextools/cpu_conv.tar.gz` | 151.0 KB | 58 (52) | `cpu_conv` | `(noext)`×28, `.c`×11, `.h`×7, `.c~`×2, `.h~`×1, `.c-`×1 | — |
| `LSR-data/rextools/lsrForVMware.tar.gz` | 1.2 MB | 61 (53) | `usr` | `.f`×17, `(noext)`×8, `.so`×4, `.d30`×2, `.lp30`×2, `.bp100_200`×1 | — |
| `LSR-data/rextools/rextools.26mar02.tar.Z` | 56.2 MB | 594 (520) | `..`, `Makefile`, `Readme`, `brdd`, `cpu_conv`, `grdd`, `include`, `lib`, … | `(noext)`×172, `.m`×93, `.c`×68, `.h`×32, `.m,v`×14, `(dotfile)`×13 | `Readme`, `lib/README`, `mark/Sgi/do_install`, `mark/Sgi4/README`, `mark/Sparc/do_install` (+11 more) |
| `LSR-data/rextools/rtpRextools_19Nov2004.tar.gz` | 103.7 KB | 95 (80) | `README.rextools`, `grdd`, `installRextools`, `librex`, `srdd`, `trdd` | `.h`×30, `(noext)`×20, `.c`×13, `(dotfile)`×8, `.mk`×4, `.rextools`×1 | `README.rextools`, `installRextools` |

### Notes per archive

#### `LSR-data/rextools/MatlabRextools.tar.gz`

- **Size:** 475.3 KB (486,679 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 69 members, 65 files.
- **Top-level entries:** `LSR` (45), `mrdr` (22), `Readme.txt` (1), `copywrite.txt` (1).
- **Extension counts:** `.m`×43, `.h`×8, `.txt`×3, `.c`×3, `.pdb`×2, `(noext)`×1, `.mexw32`×1, `.zip`×1, `.mexw64`×1, `.mexglx`×1, `.mexa64`×1.
- **README/license-like paths inside:** `LSR/do_install`; `LSR/Readme.m`; `LSR/copywrite.txt`; `copywrite.txt`; `Readme.txt`
- **Sample members:** `LSR/`; `LSR/@Trial/`; `LSR/@Trial/a2dRate.m`; `LSR/@Trial/aEndTime.m`; `LSR/@Trial/aStartTime.m`; `LSR/@Trial/display.m`; `LSR/@Trial/Events.m`; `LSR/@Trial/fileNum.m`.

#### `LSR-data/rextools/Rextools.tar.gz`

- **Size:** 42.3 MB (44,358,576 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 2366 members, 2008 files.
- **Top-level entries:** `Rextools` (2366).
- **Extension counts:** `.o`×250, `(noext)`×246, `.obj`×236, `.c`×197, `.h`×148, `.tlog`×144, `.f`×102, `.log`×64, `.pro`×58, `.user`×57, `.hmp`×38, `(dotfile)`×38, `.pdb`×37, `.lastbuildstate`×24, `.release`×22.
- **README/license-like paths inside:** `Rextools/libs/libTempo/README`; `Rextools/Qt541/libs/libTempo/ReadMe.txt`; `Rextools/libs/libTig/hershtools/README2`; `Rextools/Qt541/libs/libTig/hershtools/Manifest`; `Rextools/libs/libTig/hershey/README`; `Rextools/libs/libTig/fonts/README`; `Rextools/libs/libRex/README`; `Rextools/Qt541/libs/libTig/hershey/README`; `Rextools/Qt541/Grdd/msvc64/debug/Grdd_debug.intermediate.manifest`; `Rextools/Qt541/libs/libTig/fonts/README`; `Rextools/Qt541/libs/libTig/hershtools/README`; `Rextools/libs/libTempo/ReadMe.txt`; …
- **Sample members:** `Rextools/Qt541/Grdd/KeyDisplay.h`; `Rextools/Qt541/libs/libTig/lib/msvc64-2010/release/Lib-link.read.1.tlog`; `Rextools/libs/libTempo/msvc64-2010/release/libTempo.lib`; `Rextools/Qt541/libs/libTig/lib/Linux64/debug/ncvt.o`; `Rextools/Qt541/libs/libTig/hershey/romancs.hmp`; `Rextools/Qt541/libs/libTig/lib/msvc64-2010/release/numnice.obj`; `Rextools/Qt541/libs/libStics/msvc64/moc_dir/`; `Rextools/Qt541/libs/libTempo/msvc64-2010/debug/SignalList.obj`.

#### `LSR-data/rextools/cpu_conv.tar.gz`

- **Size:** 151.0 KB (154,631 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 58 members, 52 files.
- **Top-level entries:** `cpu_conv` (58).
- **Extension counts:** `(noext)`×28, `.c`×11, `.h`×7, `.c~`×2, `.h~`×1, `.c-`×1, `.exe`×1, `.src`×1.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `cpu_conv/`; `cpu_conv/RCS`; `cpu_conv/Sgi/`; `cpu_conv/Sgi/r2s`; `cpu_conv/Sgi/pcr2s`; `cpu_conv/Sgi/rexprint`; `cpu_conv/Sgi/parchk`; `cpu_conv/Sgi/Makefile~`.

#### `LSR-data/rextools/lsrForVMware.tar.gz`

- **Size:** 1.2 MB (1,259,144 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 61 members, 53 files.
- **Top-level entries:** `usr` (61).
- **Extension counts:** `.f`×17, `(noext)`×8, `.so`×4, `.d30`×2, `.lp30`×2, `.bp100_200`×1, `.bp200`×1, `.bs57_63`×1, `.bs60+120`×1, `.d100`×1, `.lphalfband`×1, `.lp13`×1, `.lp100`×1, `.d`×1, `.dbk`×1.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `usr/local/matlabr13/`; `usr/local/matlabr13/extern/`; `usr/local/matlabr13/extern/lib/`; `usr/local/matlabr13/extern/lib/glnx86/`; `usr/local/matlabr13/extern/lib/glnx86/libeng.so`; `usr/local/matlabr13/extern/lib/glnx86/libmat.so`; `usr/local/matlabr13/extern/lib/glnx86/libmx.so`; `usr/local/matlabr13/extern/lib/glnx86/libut.so`.

#### `LSR-data/rextools/rextools.26mar02.tar.Z`

- **Size:** 56.2 MB (58,961,631 bytes); kind `.tar.Z`.
- **Git storage:** regular git object (not covered by `.gitattributes` LFS patterns).
- **Listing:** 594 members, 520 files.
- **Top-level entries:** `matlab` (201), `mark` (99), `cpu_conv` (66), `lib` (42), `grdd` (31), `trdd` (27), `rexsamphdr` (21), `brdd` (20), `mrdd` (20), `srdd` (19), `include` (18), `rexpr` (16), `rexecc` (10), `..` (1), `Makefile` (1).
- **Extension counts:** `(noext)`×172, `.m`×93, `.c`×68, `.h`×32, `.m,v`×14, `(dotfile)`×13, `.ps`×9, `.fit`×9, `.a`×7, `.datc`×7, `.exe`×6, `.h~`×6, `.so`×6, `.c~`×5, `.s`×5.
- **README/license-like paths inside:** `Readme`; `lib/README`; `mark/Sgi/do_install`; `mark/Sgi4/README`; `mark/Sparc/do_install`; `mark/Linux/README`; `matlab/LSR/Readme.m`; `matlab/LSR/do_install`; `matlab/Spkdenlat/Readme`; `matlab/mark8p/README`; `matlab/LibBlas/old/libblas/README.libblas_mp.so`; `matlab/LibBlas/old/README.libblas_mp.so`; …
- **Sample members:** `to.rexusers`; `Readme`; `../Makefile.src.master`; `Makefile`; `brdd/`; `brdd/RCS`; `brdd/Sgi/`; `brdd/Sgi/brdd`.

#### `LSR-data/rextools/rtpRextools_19Nov2004.tar.gz`

- **Size:** 103.7 KB (106,158 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 95 members, 80 files.
- **Top-level entries:** `grdd` (40), `librex` (19), `trdd` (19), `srdd` (15), `README.rextools` (1), `installRextools` (1).
- **Extension counts:** `.h`×30, `(noext)`×20, `.c`×13, `(dotfile)`×8, `.mk`×4, `.rextools`×1, `.dfn`×1, `.wsp`×1, `.wgtw`×1, `.wgtd`×1.
- **README/license-like paths inside:** `README.rextools`; `installRextools`
- **Sample members:** `README.rextools`; `installRextools`; `librex/`; `librex/x86/`; `librex/x86/a/`; `librex/x86/a/Makefile`; `librex/x86/Makefile`; `librex/.cdtproject`.

## `vex` (7 archives)

VEX / GLvex visual-stimulus / OpenGL display software trees (Linux binaries, Qt builds, large Vex 8.3 source/binary bundles). Nearby `photocellSchematic.ps` and GLvex READMEs.

| Path | Size | Members (files) | Top-level | Notable types | Nested README/license hits |
| --- | ---: | ---: | --- | --- | --- |
| `LSR-data/vex/GLvex70_Linux_24Jul2003.tar.gz` | 486.5 KB | 9 (9) | `Linux` | `.tif`×5, `(noext)`×2, `.pdf`×1, `.ps`×1 | — |
| `LSR-data/vex/GLvex75_Linux_19May2009.tar.gz` | 625.5 KB | 11 (11) | `GLvex`, `README.txt`, `libglut.a`, `libglut.so`, `libglut.so.3`, `libglut.so.3.7`, `libglut.so.3.7.0`, `photocellSchematic.pdf`, … | `(noext)`×1, `.a`×1, `.so`×1, `.3`×1, `.7`×1, `.0`×1 | `README.txt` |
| `LSR-data/vex/GLvex_source.tar.gz` | 94.3 KB | 72 (72) | `GLvex.ico`, `glass.c`, `glutKeyComm.h`, `glutRexComm.h`, `glutVexDisplay.h`, `glutVexTerm.h`, `glutVexWindow.h`, `keyComm.cpp`, … | `.h`×41, `.cpp`×29, `.c`×1, `.ico`×1 | — |
| `LSR-data/vex/QtGLvex74_Linux_24Sep2008.tar.gz` | 4.0 MB | 10 (8) | `Linux` | `.3`×3, `.4`×3, `(noext)`×2 | — |
| `LSR-data/vex/QtGLvex75_Linux_19May2009.tar.gz` | 5.7 MB | 14 (8) | `usr` | `.0`×3, `.4`×3, `(noext)`×2 | — |
| `LSR-data/vex/Vex_8.3.tar.gz` | 133.7 MB | 3329 (3148) | `Vex_8.3` | `.c`×760, `.obj`×561, `.dsp`×354, `.h`×211, `(noext)`×158, `.tlog`×100 | `Vex_8.3/libs/glut-3.7.6/progs/texfont/README`, `Vex_8.3/libs/glut-3.7.6/lib/glut/Win32/Debug/glut32.dll.embed.manifest`, `Vex_8.3/libs/glut-3.7.6/progs/perf_harness/README`, `Vex_8.3/libs/Win32/DLL_Debug/zlib1d.dll.intermediate.manifest`, `Vex_8.3/libs/glut-3.7.6/README.xinput` (+35 more) |
| `LSR-data/vex/Vex_83_source.tar.gz` | 138.5 MB | 3392 (3205) | `Vex_8.3` | `.c`×760, `.obj`×561, `.dsp`×354, `.h`×211, `(noext)`×160, `.o`×126 | `Vex_8.3/libs/glut-3.7.6/progs/texfont/README`, `Vex_8.3/libs/glut-3.7.6/lib/glut/Win32/Debug/glut32.dll.embed.manifest`, `Vex_8.3/libs/glut-3.7.6/progs/perf_harness/README`, `Vex_8.3/libs/Win32/DLL_Debug/zlib1d.dll.intermediate.manifest`, `Vex_8.3/libs/glut-3.7.6/README.xinput` (+35 more) |

### Notes per archive

#### `LSR-data/vex/GLvex70_Linux_24Jul2003.tar.gz`

- **Size:** 486.5 KB (498,183 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 9 members, 9 files.
- **Top-level entries:** `Linux` (9).
- **Extension counts:** `.tif`×5, `(noext)`×2, `.pdf`×1, `.ps`×1.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `Linux/I102.tif`; `Linux/I103.tif`; `Linux/I104.tif`; `Linux/I105.tif`; `Linux/I106.tif`; `Linux/photocellSchematic.pdf`; `Linux/photocellSchematic.ps`; `Linux/GLvex`.

#### `LSR-data/vex/GLvex75_Linux_19May2009.tar.gz`

- **Size:** 625.5 KB (640,502 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 11 members, 11 files.
- **Top-level entries:** `GLvex` (1), `README.txt` (1), `libglut.a` (1), `libglut.so` (1), `libglut.so.3` (1), `libglut.so.3.7` (1), `libglut.so.3.7.0` (1), `photocellSchematic.pdf` (1), `photocellSchematic.ps` (1), `runVex.bash` (1), `runVex.csh` (1).
- **Extension counts:** `(noext)`×1, `.a`×1, `.so`×1, `.3`×1, `.7`×1, `.0`×1, `.pdf`×1, `.ps`×1, `.txt`×1, `.bash`×1, `.csh`×1.
- **README/license-like paths inside:** `README.txt`
- **Sample members:** `GLvex`; `libglut.a`; `libglut.so`; `libglut.so.3`; `libglut.so.3.7`; `libglut.so.3.7.0`; `photocellSchematic.pdf`; `photocellSchematic.ps`.

#### `LSR-data/vex/GLvex_source.tar.gz`

- **Size:** 94.3 KB (96,574 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 72 members, 72 files.
- **Top-level entries:** `GLvex.ico` (1), `glass.c` (1), `glutKeyComm.h` (1), `glutRexComm.h` (1), `glutVexDisplay.h` (1), `glutVexTerm.h` (1), `glutVexWindow.h` (1), `keyComm.cpp` (1), `keyComm.h` (1), `ntMessage.cpp` (1), `ntMessage.h` (1), `pcsSocket.cpp` (1), `pcsSocket.h` (1), `qtKeyComm.h` (1), `qtRexComm.h` (1).
- **Extension counts:** `.h`×41, `.cpp`×29, `.c`×1, `.ico`×1.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `vexWalsh.h`; `vexGrating.h`; `vexRgbUser.h`; `vexGlass.h`; `vexCalibrate.cpp`; `glutRexComm.h`; `vexSound.h`; `vexPng.h`.

#### `LSR-data/vex/QtGLvex74_Linux_24Sep2008.tar.gz`

- **Size:** 4.0 MB (4,159,245 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 10 members, 8 files.
- **Top-level entries:** `Linux` (10).
- **Extension counts:** `.3`×3, `.4`×3, `(noext)`×2.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `Linux/`; `Linux/lib/`; `Linux/lib/libQtCore.so.4.2.3`; `Linux/lib/libQtGui.so.4.2.3`; `Linux/lib/libQtOpenGL.so.4.2.3`; `Linux/lib/libQtCore.so.4`; `Linux/lib/libQtGui.so.4`; `Linux/lib/libQtOpenGL.so.4`.

#### `LSR-data/vex/QtGLvex75_Linux_19May2009.tar.gz`

- **Size:** 5.7 MB (5,944,481 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 14 members, 8 files.
- **Top-level entries:** `usr` (14).
- **Extension counts:** `.0`×3, `.4`×3, `(noext)`×2.
- **README/license-like paths inside:** none detected by filename heuristics.
- **Sample members:** `usr/`; `usr/local/`; `usr/local/Trolltech/`; `usr/local/Trolltech/Qt-4.5.0/`; `usr/local/Trolltech/Qt-4.5.0/lib/`; `usr/local/Trolltech/Qt-4.5.0/lib/libQtCore.so.4.5.0`; `usr/local/Trolltech/Qt-4.5.0/lib/libQtGui.so.4.5.0`; `usr/local/Trolltech/Qt-4.5.0/lib/libQtOpenGL.so.4.5.0`.

#### `LSR-data/vex/Vex_8.3.tar.gz`

- **Size:** 133.7 MB (140,160,950 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 3329 members, 3148 files.
- **Top-level entries:** `Vex_8.3` (3329).
- **Extension counts:** `.c`×760, `.obj`×561, `.dsp`×354, `.h`×211, `(noext)`×158, `.tlog`×100, `.man`×98, `.sgi`×70, `.o`×70, `.lib`×58, `.bw`×58, `.cpp`×40, `.pdb`×36, `.dll`×33, `.idb`×29.
- **README/license-like paths inside:** `Vex_8.3/libs/glut-3.7.6/progs/texfont/README`; `Vex_8.3/libs/glut-3.7.6/lib/glut/Win32/Debug/glut32.dll.embed.manifest`; `Vex_8.3/libs/glut-3.7.6/progs/perf_harness/README`; `Vex_8.3/libs/Win32/DLL_Debug/zlib1d.dll.intermediate.manifest`; `Vex_8.3/libs/glut-3.7.6/README.xinput`; `Vex_8.3/libs/glut-3.7.6/README.ada`; `Vex_8.3/libs/glut-3.7.6/progs/bucciarelli/README`; `Vex_8.3/libs/x64/DLL_Release/libpng13.dll.intermediate.manifest`; `Vex_8.3/libs/glut-3.7.6/README.inventor`; `Vex_8.3/libs/glut-3.7.6/progs/tiff/README`; `Vex_8.3/libs/glut-3.7.6/lib/glut/x64/Debug/glut32.dll.embed.manifest.res`; `Vex_8.3/libs/Win32/DLL_Release/zlib1.dll.intermediate.manifest`; …
- **Sample members:** `Vex_8.3/libs/glut-3.7.6/lib/glut/x64/Release/glut32.exp`; `Vex_8.3/libs/glut-3.7.6/test/glut/cursor_test.dsp`; `Vex_8.3/libs/Win32/Debug/glut32.lib`; `Vex_8.3/libs/glut-3.7.6/progs/texfont/_all.dsp`; `Vex_8.3/libs/glut-3.7.6/progs/data/f15.data`; `Vex_8.3/libs/tiff-v3.6.1/libtiff/x64/Debug/tif_zip.obj`; `Vex_8.3/libs/glut-3.7.6/progs/redbook/_all.dsp`; `Vex_8.3/libs/tiff-v3.6.1/Qt-4.7.1-msvc64-2010/Win32/Release/libtiff.Build.CppClean.log`.

#### `LSR-data/vex/Vex_83_source.tar.gz`

- **Size:** 138.5 MB (145,178,638 bytes); kind `.tar.gz`.
- **Git storage:** Git LFS (`*.gz`).
- **Listing:** 3392 members, 3205 files.
- **Top-level entries:** `Vex_8.3` (3392).
- **Extension counts:** `.c`×760, `.obj`×561, `.dsp`×354, `.h`×211, `(noext)`×160, `.o`×126, `.tlog`×100, `.man`×98, `.sgi`×70, `.lib`×58, `.bw`×58, `.cpp`×41, `.pdb`×36, `.dll`×33, `.idb`×29.
- **README/license-like paths inside:** `Vex_8.3/libs/glut-3.7.6/progs/texfont/README`; `Vex_8.3/libs/glut-3.7.6/lib/glut/Win32/Debug/glut32.dll.embed.manifest`; `Vex_8.3/libs/glut-3.7.6/progs/perf_harness/README`; `Vex_8.3/libs/Win32/DLL_Debug/zlib1d.dll.intermediate.manifest`; `Vex_8.3/libs/glut-3.7.6/README.xinput`; `Vex_8.3/libs/glut-3.7.6/README.ada`; `Vex_8.3/libs/glut-3.7.6/progs/bucciarelli/README`; `Vex_8.3/libs/x64/DLL_Release/libpng13.dll.intermediate.manifest`; `Vex_8.3/libs/glut-3.7.6/README.inventor`; `Vex_8.3/libs/glut-3.7.6/progs/tiff/README`; `Vex_8.3/libs/Win32/DLL_Release/zlib1.dll.intermediate.manifest`; `Vex_8.3/libs/glut-3.7.6/progs/demos/walker/README`; …
- **Sample members:** `Vex_8.3/libs/tiff-v3.6.1/Qt-4.7.1-msvc64-2010/libtiff/Win32/Release/tif_jpeg.obj`; `Vex_8.3/libs/glut-3.7.6/lib/glut/x64/Release/glut32.exp`; `Vex_8.3/libs/glut-3.7.6/test/glut/cursor_test.dsp`; `Vex_8.3/libs/Win32/Debug/glut32.lib`; `Vex_8.3/libs/glut-3.7.6/progs/texfont/_all.dsp`; `Vex_8.3/libs/glut-3.7.6/progs/data/f15.data`; `Vex_8.3/GLvex/Linux64/debug/debug/`; `Vex_8.3/libs/tiff-v3.6.1/libtiff/x64/Debug/tif_zip.obj`.


## Related: `.tar.zip` wrappers

ZIP files whose primary payload is a single `.tar`. Also included in the ZIP section above.

### `LSR-data/rex/Old/antec.tar.zip`

- **ZIP size:** 782,676 bytes.
- Nested tar listing unavailable.

### `LSR-data/rex/rex6/rex5.5_08Sep99.tar.zip`

- **ZIP size:** 1,349,449 bytes.
- Nested tar listing unavailable.

### `LSR-data/rex/rex7_isa/qnxRex7.3_dist_17Aug2001.tar.zip`

- **ZIP size:** 4,024,750 bytes.
- Nested tar listing unavailable.

### `LSR-data/rex/rex7_pci/antec.tar.zip`

- **ZIP size:** 782,676 bytes.
- Nested tar listing unavailable.

### `LSR-data/rex/rex7_pci/rtpRex76_25Apr2003.tar.zip`

- **ZIP size:** 2,751,174 bytes.
- Nested tar listing unavailable.

## Uncertainty / limits

- `LSR-data/lsrFtpFileDetails.csv` has an empty `description` column for all rows.
- DEX’s exact product role lacks a short plaintext README beside the archives (`dex.pdf` exists).
- Hong 2012 folder has **no README**; roles are filename-inferred only.
- Yadav README names `NonO-KD-RNA-seq-rep2-ctr.bam`; verify presence against the live tree (may be absent).
- Large Vex/Rextools/Dex trees include build artifacts; zip MSI installers are opaque beyond member names.
- Nested licenses must be respected; MEX/REX redistribution may require NIH license agreements.
- OS junk (`.DS_Store`, `Thumbs.db`) is not scientific content.

## Counts summary

- **Whole repo files (excl. `.git`):** 183
- **NNRL:** 26 files, 11.4 GB
- **LSR-data:** ~2.0 GB across software areas
- **Tarballs:** 66 (~0.62 GB listed content)
- **Zips (incl. `.tar.zip`):** 34 (~1.3 GB)
- **LSR non-archive files:** 54
