# Strictly 2D $G_0W_0$ with Numerical Atomic Orbitals — Benchmark Inputs & Outputs

Reproducible input files, convergence datasets, and quasiparticle band-structure outputs for all thirteen 2D monolayers reported in:

> H. Gong, M.-Y. Zhang, P. Lin, and X. Ren, *"Strictly two-dimensional $G_0W_0$ with numerical atomic orbitals: Two-dimensional Ewald summation and analytic long-wavelength screening"*.

Structured following the layout conventions of [`AESM-Group/abacus-librpa-g0w0-nao-pp-benchmarks`](https://github.com/AESM-Group/abacus-librpa-g0w0-nao-pp-benchmarks).

## Repository Structure

```text
reproducibility_2d_gw_benchmarks/
├── README.md                  # This file
├── LICENSE                    # MIT License
├── summary.csv                # Complete Table I & Appendix E (Tables II–III) parameters, band gaps, and effective masses
├── MANIFEST.tsv               # SHA-256 checksums and file sizes for all archived files
├── scripts/
│   └── verify_gaps.py         # Standard-library script to verify PBE/G0W0 gaps and SHA-256 checksums
├── convergence/
│   ├── vacuum/                # Vacuum-height & EXX convergence data (Figs. 2 & 3)
│   └── kmesh/                 # In-plane k-mesh, MoS2 CP2K comparison & SOC effective-mass convergence (Figs. 4 & 7)
└── materials/
    ├── 01_mos2/               # Monolayer MoS2 (SOC, GTH, 10 bohr)
    ├── 02_mose2/              # Monolayer MoSe2 (SOC, GTH, 8 bohr, on-the-fly ABF)
    ├── 03_ws2/                # Monolayer WS2 (SOC, GTH, 8/10 bohr, on-the-fly ABF)
    ├── 04_wse2/               # Monolayer WSe2 (SOC, GTH, 8 bohr, on-the-fly ABF)
    ├── 05_hbn/                # Monolayer h-BN (scalar-relativistic, GTH, 10 bohr)
    ├── 06_phosphorene/        # Monolayer phosphorene (SOC, GTH, 10 bohr)
    ├── 07_tis3/               # Monolayer TiS3 (SOC, GTH, 10 bohr)
    ├── 08_gete/               # Monolayer GeTe (SOC, GTH, 10 bohr)
    ├── 09_snse/               # Monolayer SnSe (SOC, GTH, 10 bohr)
    ├── 10_inse/               # Monolayer InSe (SOC, GTH, 10 bohr)
    ├── 11_gate/               # Monolayer GaTe (SOC, GTH, 10 bohr)
    ├── 12_in2se3/             # Polar monolayer In2Se3 (SOC, GTH, 10 bohr, Bengtsson dipole correction in PBE)
    └── 13_cuinp2se6/          # Polar ferroelectric monolayer CuInP2Se6 (SOC, PseudoDojo-FR, 8 bohr, Bengtsson dipole correction in PBE)
```

Each material directory `materials/<id>_<name>/` is self-contained and directly runnable:
- `abacus_scf/`: `INPUT` (`pseudo_dir ./`, `orbital_dir ./`), `KPT`, `STRU`, plus all required pseudopotential (`.upf`), valence NAO (`.orb`), and pre-generated ABF (`.abfs`, where applicable) files.
- `abacus_nscf/`: `INPUT` (configured with relative paths to `../abacus_scf/`), `KPT` for the ABACUS non-self-consistent band-path calculation along the high-symmetry path.
- `librpa_gw/`: `librpa.in` (`input_dir = ./input_librpa/`) for the LibRPA space–time $G_0W_0$ (+ analytic 2D central-cell $W^c$ average) calculation.
- `outputs/`: Full execution logs (`abacus_scf.log`, `abacus_nscf.log`, `LibRPA.out`) and quasiparticle band-structure outputs (`KS_band_spin_1.dat`, `GW_band_spin_1.dat`, plus `band_kpath_info` where applicable).

## Reproduction Workflow

1. **ABACUS SCF & 2D Ewald export**: Run `abacus` inside `abacus_scf/` using `INPUT`, `KPT`, and `STRU` (all `.upf`, `.orb`, and pre-generated `.abfs` files are already present in `abacus_scf/`).
2. **ABACUS NSCF band path**: Run `abacus` using `abacus_nscf/{INPUT,KPT}` (reusing the converged charge density from step 1) to export Kohn–Sham eigenstates along the high-symmetry path.
3. **LibRPA strict-2D $G_0W_0$**: Place or symlink the exported ABACUS-to-LibRPA interface files into `./input_librpa/` and run `chi0_main.exe` (LibRPA) with `librpa_gw/librpa.in`. The resulting `KS_band_spin_1.dat` and `GW_band_spin_1.dat` reproduce the band structures in Figs. 5 and 6 and the gaps/masses in Table I (`summary.csv`).

## Quick Verification

Verify all archived PBE and $G_0W_0$ fundamental band gaps against `summary.csv` (and optionally check all SHA-256 hashes in `MANIFEST.tsv`) using Python 3 standard library only:

```bash
python3 scripts/verify_gaps.py --check-manifest
```

## Summary of Benchmark Results (`summary.csv`)

| System | PP | Valence NAO ($r_c$ in bohr) | Default $\mathbf{k}$ mesh | PBE / $G_0W_0$ $E_g$ (eV) |
| :--- | :--- | :--- | :--- | :---: |
| MoS$_2$ | GTH-SOC | Mo 4s2p2d1f (10), S 2s2p2d1f (10) | $12\times12$ ($21\times21$ SOC) | 1.594 / 2.355 |
| MoSe$_2$ | GTH-SOC | Mo 6s3p3d2f (8), Se 3s3p3d2f (8) | $12\times12$ | 1.326 / 1.967 |
| WS$_2$ | GTH-SOC | W 6s3p3d2f (8), S 2s2p2d1f (10) | $12\times12$ | 1.524 / 2.461 |
| WSe$_2$ | GTH-SOC | W 6s3p3d2f (8), Se 3s3p3d2f (8) | $12\times12$ | 1.248 / 1.909 |
| h-BN (no SOC) | GTH-SR | B 3s3p2d (10), N 3s3p2d (10) | $12\times12$ ($18\times18$) | 4.688 / 6.994 |
| phosphorene | GTH-SOC | P 2s2p1d (10) | $10\times14$ | 0.923 / 2.100 |
| TiS$_3$ | GTH-SOC | Ti 4s2p2d1f (10), S 2s2p2d1f (10) | $8\times12$ | 0.280 / 1.481 |
| GeTe | GTH-SOC | Ge 2s2p1d (10), Te 2s2p2d1f (10) | $12\times12$ | 0.817 / 1.250 |
| SnSe | GTH-SOC | Sn 2s2p1d (10), Se 2s2p2d1f (10) | $12\times12$ | 0.581 / 1.135 |
| InSe | GTH-SOC | In 2s2p2d1f (10), Se 2s2p2d1f (10) | $12\times12$ | 1.265 / 2.387 |
| GaTe | GTH-SOC | Ga 2s2p2d1f (10), Te 2s2p2d1f (10) | $12\times12$ | 1.183 / 2.135 |
| In$_2$Se$_3$* | GTH-SOC | In 2s2p2d1f (10), Se 2s2p2d1f (10) | $12\times12$ | 0.763 / 1.533 |
| CuInP$_2$Se$_6$* | PseudoDojo-FR | Cu 4s2p2d1f, In/Se 2s2p2d1f, P 2s2p1d (8) | $8\times8$ | 0.879 / 1.864 |

*\*Polar monolayers computed with a Bengtsson out-of-plane dipole correction (`efield_flag 1`, `dip_cor_flag 1`) in the 3D-periodic PBE step while keeping the many-body Coulomb interaction strictly 2D. For MoS$_2$, `01_mos2/outputs/` archives the $12\times12$ full-zone SOC band run (2.330 eV), while the table lists the $21\times21$ SOC converged gap (2.355 eV; see `convergence/kmesh/fig7_mos2_soc_effmass_kmesh.csv`).*
