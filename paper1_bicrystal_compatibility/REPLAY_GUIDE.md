# Portable Clean-Room Replay Guide — Companion Paper 1

- **Attributed PDF (`< 0.9 MB`)**: [`Martensitic_Grain_Boundary_Compatibility_attributed.pdf`](Martensitic_Grain_Boundary_Compatibility_attributed.pdf)
- **Sealed Archival PDF (`46` pp., `853,605` B)**: [`Martensitic_Grain_Boundary_Compatibility.pdf`](Martensitic_Grain_Boundary_Compatibility.pdf) (`71e84a1e18324fc93aaef1b6a5b72c5ee6c244f70408bc7e40de65185ab4add4`)
- **Verification Archive (`178` members, `6,517,162` B)**: [`martensite-certificates.zip`](martensite-certificates.zip) (`330e5dafa09640a37d9d07ec2ec8acecc7de17c4032d96fa3c8b2c5727117971`)

## Unpack-and-Run Verification

1. Extract `martensite-certificates.zip` into a fresh writable folder `unpacked_p1/`.
2. Inside `unpacked_p1/polycrystal_martensite/outputs/paper/`, see `SUPPLEMENT_README.md` for full component details and run under Python 3.12+ (`python-flint`, `sympy`, `numpy`, `scipy`, `mpmath`, `h5py`, `matplotlib`, `pypdf`, `PyMuPDF`, plus `pdflatex`):

```bash
cd unpacked_p1/polycrystal_martensite/outputs/paper
python -B make_supplement.py --output rebuilt.zip
python -B release_check.py --archive rebuilt.zip --portable --replay
python -B build_manuscript.py --install
```

*(Optional raw HDF5 mesh check)*: Download `SmallIN100_MeshStats.dream3d` (`176,411,524` bytes, SHA-256 `21e59d9b6655411efaaa39ae4b5717ac28318f7943a3bbfd59745f98a046866f`) from https://github.com/mtex-toolbox/mtex/blob/08457dad8dbfd27d47072e7587e395e62951950a/data/EBSD/SmallIN100_MeshStats.dream3d and pass `--raw-data /path/to/SmallIN100_MeshStats.dream3d` to `release_check.py`.
