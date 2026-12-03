# AGENTS.md

Guidance for coding agents working in this repository.

## What this project is

`datashare` is a **data and software-archive mirror**, not an application codebase. Contents were moved from the deprecated site <https://datashare.nei.nih.gov> (National Eye Institute / NIH).

There is no package manifest, no build system, no CI, and no automated tests at the repo root. Most work here is inventory, documentation, Git LFS hygiene, or careful addition/replacement of archived files.

Root `README.md` is the human-facing description and includes the [HHS Vulnerability Disclosure](https://www.hhs.gov/vulnerability-disclosure-policy/index.html) link. Prefer updating that README only when the mirror’s purpose or provenance changes.

## Repository layout

```
.
├── README.md                 # Short provenance note + HHS disclosure link
├── .gitattributes            # Git LFS tracking rules
├── LSR-data/                 # Laboratory of Sensorimotor Research archives
│   ├── lsrFtpFileDetails.csv # Inventory/metadata from the old FTP/datashare listing
│   ├── dex/                  # DEX distributions and related docs
│   ├── mex/                  # MEX (multi-unit spike sorter) archives + license docs
│   ├── pyElectrode/          # pyElectrode source/binaries + README
│   ├── rex/                  # REX real-time lab control system trees + manuals
│   ├── rextools/             # Rextools and related archives
│   └── vex/                  # VEX / GLvex archives
└── NNRL/                     # Publication-associated genomics datasets
    ├── Hong-PLoS-Genet-2012/  # ChIP-related .fastq.gz / .csfasta.gz / .bed.gz
    └── Yadav-Hum-Mol-Gen-2013/# ChIP-seq / RNA-seq beds, bams, FPKM and DE tables
```

Nested `README` / `README.txt` / `copywrite.txt` / `license.*` files under `LSR-data/` and `NNRL/` describe the **archived packages**, not this Git repo’s tooling. Read those before redistributing or claiming license terms.

## Tooling reality check

| Concern | Status in this repo |
| --- | --- |
| Install / run / test / lint / build (repo root) | **None.** Do not invent npm/pip/make/CI workflows unless explicitly asked to add them. |
| Language runtime for the mirror itself | N/A |
| Nested software (e.g. `LSR-data/pyElectrode/`) | Historical; pyElectrode README targets **Python 2.7** and old SciPy/PyQt stacks. Treat as archival, not a supported modern app. |
| CI (`.github/workflows`, etc.) | Not present |
| Agent/docs conventions (`CLAUDE.md`, `.cursor/rules`, `CONTRIBUTING`) | Not present beyond this file |

## Git and Git LFS (required)

Large binaries are stored with **Git LFS**. Root `.gitattributes` tracks:

- `*.gz`
- `*.zip`
- `*.bed`
- `*.bam`

That means `.tar.gz` archives match `*.gz` and are LFS-backed. Plain `*.tar`, `*.tar.Z`, `.exe`, `.dmg`, PDFs, TSVs, and similar paths are **not** covered by those rules unless `.gitattributes` is updated.

### Clone / materialize content

A normal `git clone` (or a shallow checkout) may leave LFS paths as **pointer stubs** (small ASCII files mentioning `oid sha256:…`). In this environment many LFS objects appear that way until pulled.

```bash
git lfs install
git lfs pull
# or pull a subset:
git lfs pull --include="NNRL/**"
```

Before analyzing “empty” or tiny `.gz` / `.zip` / `.bed` / `.bam` files, verify they are real payloads (`file path` / `git lfs ls-files`) rather than pointers.

### Adding or replacing large files

1. Ensure Git LFS is installed and filters are active (`git lfs env`).
2. Keep new archives under the existing top-level trees (`LSR-data/…` or `NNRL/…`) unless there is a clear new provenance bucket.
3. If you introduce large extensions outside `gz|zip|bed|bam`, **update `.gitattributes`** so they go through LFS; do not commit multi‑hundred‑MB blobs into ordinary Git history.
4. Prefer updating `LSR-data/lsrFtpFileDetails.csv` (or documenting why not) when LSR inventory changes.
5. Do not strip nested license / copyright notices (`copywrite.txt`, `license.ps`, README license sections).

## Conventions for agents

- **Preserve archive fidelity.** Prefer additive docs or inventory fixes over rewriting historical package trees.
- **Do not “modernize” nested software** (Python 2 → 3, QNX rebuilds, decrypting MEX, etc.) unless the user explicitly requests that work; many packages are license-gated or platform-specific.
- **REX / MEX / related LSR software** historically used NIH license agreements; MEX archives may be encrypted pending license completion (see `LSR-data/mex/readme.txt`). Do not invent redistributable rebuild instructions that bypass those terms.
- **Ignore OS junk** (`.DS_Store`, `Thumbs.db`) unless asked to clean it up; do not treat those as data products.
- **Keep changes small and path-accurate.** Cite real directories from this tree; do not assume a `src/`, `tests/`, or `package.json` layout.
- Vulnerability reports for NIH-related assets should follow the HHS policy linked from `README.md`.

## Practical gotchas

1. **LFS pointers look like broken data.** Tiny ASCII `.bam` / `.gz` / `.zip` files usually mean LFS was not pulled—not corruption of the scientific payload.
2. **No single “run the app” entrypoint.** Executable-ish paths (e.g. `pyElectrode_0.3.0.py`, platform `.exe` / `.dmg` / `*_linux_x64`) live inside archives or as archived binaries with their own READMEs.
3. **Mixed compression / packaging.** Expect `.zip`, `.tar.gz`, bare `.tar`, and at least one `.tar.Z` under `LSR-data/`.
4. **Publication folders are named after papers** (`Hong-PLoS-Genet-2012`, `Yadav-Hum-Mol-Gen-2013`); use those READMEs for file-role mapping (control vs experiment, FPKM tables, DESeq outputs).
5. **Default branch is `main`.** There is no other documented release or packaging branch convention.

## Suggested first steps for a new agent task

1. Read `README.md` and this file.
2. Confirm whether the task needs real binary payloads; if yes, run `git lfs pull` (scoped if possible).
3. Locate the relevant subtree under `LSR-data/` or `NNRL/` and read the nearest nested README / license file.
4. Make the minimal change; avoid wholesale reformatting of binary-adjacent trees or inventing build/test scripts for the mirror.
