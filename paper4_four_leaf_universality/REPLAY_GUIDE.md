# Portable Clean-Room Replay Guide — Companion Paper 4

- **Attributed PDF (`< 0.7 MB`)**: [`Martensitic_Four_Leaf_Universality_attributed.pdf`](Martensitic_Four_Leaf_Universality_attributed.pdf)
- **Sealed Archival PDF (`31` pp., `671,250` B)**: [`Martensitic_Four_Leaf_Universality.pdf`](Martensitic_Four_Leaf_Universality.pdf) (`b57c749d1d3e340601b7774bf18466859e6c9d4b835ce55c73c94f6b8e07a9f9`)
- **Verification Archive (`43` ZIP entries = `42` files + `sha256_manifest.json`, `924,746` B)**: [`martensite-four-leaf-universality-certificates.zip`](martensite-four-leaf-universality-certificates.zip) (`3b449aab1e736c9a02581d6cf9ad10e95663dc6c414dbc744a57a2818368101f`)

## Unpack-and-Run Standalone Verification (For External Clones)

1. Extract `martensite-four-leaf-universality-certificates.zip` into a fresh writable folder `unpacked_p4/`.
2. Under Python 3.12+ (`sympy`, plus `numpy`, `matplotlib`, `pypdf`, `pdflatex` for figure/manuscript regeneration, and a C# compiler—`%SystemRoot%\Microsoft.NET\Framework64\v4.0.30319\csc.exe` on Windows or Mono `mcs` with `System.Numerics` and `System.Web.Extensions`—for the independent arbitrary-precision interval cover verifier), run the standalone mathematical and refinement verifiers directly inside the extracted tree:

```bash
cd unpacked_p4
python -B polycrystal_martensite/outputs/sprint5/verify_evidence_paper4.py --work-dir checks
python -B polycrystal_martensite/outputs/paper4/verify_refinements_paper4.py

# Optional independent rebuild of all four vector figures and the 31-page PDF:
python -B polycrystal_martensite/outputs/paper4/make_figures_paper4.py --out polycrystal_martensite/outputs/paper4/figures
python -B polycrystal_martensite/outputs/paper4/build_paper4.py --scratch tex_scratch --out Martensitic_Four_Leaf_Universality.pdf
```

*(Note: `release_check_paper4.py --clean-replay` inside the extracted `SUPPLEMENT_README.md` additionally checks nanosecond `st_mtime_ns` seals on `379` historical files in the maintainer's original host workspace; external users verifying from this repository or ZIP should run the standalone unpacked commands above, which execute all symbolic, four-atom, Sturm–Tarski real-algebraic, quadratic-field seam, and Python/C# outward-interval checks with zero external data or network dependencies.)*
