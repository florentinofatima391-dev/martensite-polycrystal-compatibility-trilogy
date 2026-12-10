# Portable Clean-Room Replay Guide — Companion Paper 2

- **Attributed PDF (`< 1.2 MB`)**: [`Martensitic_Polycrystal_Network_Mechanics_attributed.pdf`](Martensitic_Polycrystal_Network_Mechanics_attributed.pdf)
- **Sealed Archival PDF (`26` pp., `1,135,410` B)**: [`Martensitic_Polycrystal_Network_Mechanics.pdf`](Martensitic_Polycrystal_Network_Mechanics.pdf) (`0cd06c093048ea3163ac524e9e7fccd05b7aca6d8499afcdb255e32e155616c4`)
- **Verification Archive (`142` members, `18,067,846` B)**: [`martensite-network-certificates.zip`](martensite-network-certificates.zip) (`d6f09f093d6910bb1e78b024cf203eb83b7c97ba10a23146b9d826f25a2c521d`)

## Unpack-and-Run Verification

1. Extract `martensite-network-certificates.zip` into a fresh writable folder `unpacked_p2/`. (All relative links inside the bundled `paper2/SUPPLEMENT_README.md` resolve inside `unpacked_p2/`.)
2. Under Python 3.12+ (`numpy`, `scipy`, `h5py`, `sympy`, `python-flint`, `pypdf`, `matplotlib`, plus `pdflatex`), run the standalone unpacked checks from `unpacked_p2/`:

```bash
cd unpacked_p2
python -B sprint3/triple_junction_kinematics/verify_junction.py --check
python -B sprint3/triple_junction_kinematics/check_interval_engine.py
python -B sprint3/triple_junction_kinematics/measured_four_leaf.py --check
python -B sprint3/triple_junction_kinematics/measured_face_boxes.py --check
python -B sprint3/polycrystal_network_census/verify_three_hull_junctions.py
python -B sprint3/verify_evidence.py
```

3. For full 3D mesh & `100^3`-voxel FFT replay against the upstream DREAM.3D HDF5 volume, download `SmallIN100_MeshStats.dream3d` (`176,411,524` B, SHA-256 `21e59d9b6655411efaaa39ae4b5717ac28318f7943a3bbfd59745f98a046866f`) from https://github.com/mtex-toolbox/mtex/blob/08457dad8dbfd27d47072e7587e395e62951950a/data/EBSD/SmallIN100_MeshStats.dream3d and run:

```bash
python -B sprint3/polycrystal_network_census/verify_all_regular_junctions.py --raw-data /path/to/SmallIN100_MeshStats.dream3d --check
python -B sprint3/grain_size_and_3d_fft_mechanics/fft_replay.py --data sprint3/grain_size_and_3d_fft_mechanics --volume /path/to/SmallIN100_MeshStats.dream3d
```
*(Note: Passing `--workspace` to `paper2/release_check_paper2.py` is an internal maintainer seal check against the original local build workspace; external users run `release_check_paper2.py` without `--workspace` or run the unpacked verifiers above.)*
