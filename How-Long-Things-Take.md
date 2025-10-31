
See [this RDKit blog post](XXX) for more information about how this information is generated.

| Date | Release | Machine | Operation 1 | Operation 2 | Operation 3 | Operation 4 | Operation 5 | Operation 6 | Operation 7 | Operation 8 | Operation 9 | Operation 10  | Operation 11 | Operation 12 | Operation 13 | Operation 14 | Operation 15 | Operation 16 | Operation 17 | Operation 18 | Operation 19 |
|------|---------|---------|------|------|------|------|------|------|------|------|------|--------|-------|-------|-------|-------|-------|-------|-------|-------|--|
| 31.10.2025 | 2025.09.1 | stoat | `1.2 s ± 11.6 ms` | `658 ms ± 2.92 ms`  | `47.4 s ± 482 ms`   | `1min 55s ± 334 ms` | `877 ms ± 9.83 ms`  | `1.08 s ± 11.9 ms`  | `1.71 s ± 17.8`     | `1.87 s ± 16.3 ms`  | `456 ms ± 2.34 ms`  | `1.52 s ± 5.47 ms`  | `44.1 s ± 170 ms`   | `1min 5s ± 245 ms`  | `497 ms ± 3.53 ms`  | `379 ms ± 4.65 ms`  | `13.1 s ± 71.8 ms`  | `4.48 s ± 27.7 ms`  | `1.65 s ± 8.14 ms`  | `1.36 s ± 4.22 ms`  | `2.49 s ± 39.5 ms` |

## Key to the operations

| Index | Operation | Command | Notes |
|-------|-----------|---------|-------|
| 1 | parse smiles | `[Chem.MolFromSmiles(smi) for smi,cid in data]` ||
| 2 | generate smiles | `[Chem.MolToSmiles(m) for m in ms]` ||
| 3 | generate 2D coords | `[rdDepictor.Compute2DCoords(m) for m in ms]` | no coordgen |
| 4 | generate 2D coords | `[rdDepictor.Compute2DCoords(m) for m in ms]` | with coordgen |
| 5 | generate mol block | `[Chem.MolToMolBlock(m) for m in ms2d]` | molecules have 2D coords|
| 6 | generate v3000 mol block | `[Chem.MolToV3KMolBlock(m) for m in ms2d]` | molecules have 2D coords|
| 7 | parse mol block | `[Chem.MolFromMolBlock(m) for m in mbs]` | |
| 8 | parse v3000 mol block | `[Chem.MolFromMolBlock(m) for m in mbs3k]` | |
| 9 | add Hs | `[Chem.AddHs(m) for m in ms]` | includes sanitization |
| 10 | remove Hs | `[Chem.RemoveHs(m) for m in ms]` | includes sanitization |
| 11 | generate DG conformers | `[rdDistGeom.EmbedMolecule(m,ps) for m in mhs]` | only 1000 molecules |
| 12 | generate ETKDGv3 conformers | `[rdDistGeom.EmbedMolecule(m,ps) for m in mhs]` | only 1000 molecules |
| 13 | generate MFP3 fingerprints | `fpg = rdFingerprintGenerator.GetMorganGenerator(radius=3);fpg.GetFingerprints(ms)` ||
| 14 | generate MFP2 fingerprints | `fpg = rdFingerprintGenerator.GetMorganGenerator(radius=2);fpg.GetFingerprints(ms)` ||
| 15 | generate RDKit fingerprints | `fpg = rdFingerprintGenerator.GetRDKitFPGenerator();fpg.GetFingerprints(ms)` ||
| 16 | generate RDKit5 fingerprints | `fpg = rdFingerprintGenerator.GetRDKitFPGenerator(maxPath=5);fpg.GetFingerprints(ms)` ||
| 17 | generate AtomPair fingerprints | `fpg = rdFingerprintGenerator.GetAtomPairGenerator();fpg.GetFingerprints(ms)` ||
| 18 | generate Topological Torsion fingerprints | `fpg = rdFingerprintGenerator.GetTopologicalTorsionGenerator();fpg.GetFingerprints(ms)` ||
| 19 | generate Pattern fingerprints | `[Chem.PatternFingerprint(m) for m in ms]` ||

## Machines
- Stoat: Intel i9-12900K, 64GB of RAM, Ubuntu

