# Portable Clean-Room Replay Guide — Companion Paper 3

- **Attributed PDF (`< 0.8 MB`)**: [`Martensitic_Orthorhombic_and_Uncertainty_Mechanics_attributed.pdf`](Martensitic_Orthorhombic_and_Uncertainty_Mechanics_attributed.pdf)
- **Sealed Archival PDF (`28` pp., `723,801` B)**: [`Martensitic_Orthorhombic_and_Uncertainty_Mechanics.pdf`](Martensitic_Orthorhombic_and_Uncertainty_Mechanics.pdf) (`ce904b49858bc6b7c97ff979ec38d434f2db0984ddd61367eb50dd4d078400b3`)
- **Verification Archive (`52` members, `3,680,867` B)**: [`martensite-orthorhombic-uncertainty-certificates.zip`](martensite-orthorhombic-uncertainty-certificates.zip) (`5b481226755f969ba63d1f465536505f01a4ff58cdc40ed277414607c330ad35`)

## Unpack-and-Run Standalone Verification (For External Clones)

1. Extract `martensite-orthorhombic-uncertainty-certificates.zip` into a fresh writable folder `unpacked_p3/`.
2. Under Python 3.12+ (`numpy`, `sympy`, `mpmath`, `matplotlib`, `pypdf`, plus `pdflatex`), run the standalone scientific component and manuscript verifiers directly inside the extracted tree:

```bash
cd unpacked_p3/polycrystal_martensite/outputs/sprint4
python -B orthorhombic/verify_orth.py --check
python -B resonant_limit.py
python -B uncertainty/verify_balls.py --check
python -B experiments/verify_experiments.py --check
python -B phasefield/verify_phasefield.py --check
python -B verify_integrations.py

cd ../paper3
python -B make_figures_paper3.py --out figures
python -B build_paper3.py --scratch /tmp/p3_tex --out Martensitic_Orthorhombic_and_Uncertainty_Mechanics.pdf
```

*(Note: `release_check_paper3.py --workspace ...` inside `SUPPLEMENT_README.md` additionally checks nanosecond `st_mtime_ns` seals on `330` historical files in the maintainer's original host workspace; external users verifying from this repository or ZIP should run the standalone unpacked commands above, which execute all six scientific verification suites and rebuild all four figures and the 28-page PDF from source.)*
