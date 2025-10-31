
See [this RDKit blog post](XXX) for more information about how this information is generated.

| Date | Operation | Release | Machine | Time | Command | Notes |
|------|---------|---------|---------|------|---------|-------|
| 31.10.2025 | parse smiles | 2025.09.1 | stoat | `1.2 s ± 11.6 ms` | `[Chem.MolFromSmiles(smi) for smi,cid in data]` ||
| 31.10.2025 | generate smiles | 2025.09.1 | stoat | `658 ms ± 2.92 ms` | `[Chem.MolToSmiles(m) for m in ms]` ||
| 31.10.2025 | generate 2D coords | 2025.09.1 | stoat | `47.4 s ± 482 ms` | `[rdDepictor.Compute2DCoords(m) for m in ms]` | no coordgen |
| 31.10.2025 | generate 2D coords | 2025.09.1 | stoat | `1min 55s ± 334 ms` | `[rdDepictor.Compute2DCoords(m) for m in ms]` | with coordgen |
| 31.10.2025 | generate mol block | 2025.09.1 | stoat | `877 ms ± 9.83 ms` | `[Chem.MolToMolBlock(m) for m in ms2d]` | molecules have 2D coords|
| 31.10.2025 | generate v3000 mol block | 2025.09.1 | stoat | `1.08 s ± 11.9 ms` | `[Chem.MolToV3KMolBlock(m) for m in ms2d]` | molecules have 2D coords|
| 31.10.2025 | parse mol block | 2025.09.1 | stoat | `1.71 s ± 17.8` | `[Chem.MolFromMolBlock(m) for m in mbs]` | |
| 31.10.2025 | parse v3000 mol block | 2025.09.1 | stoat | `1.87 s ± 16.3 ms` | `[Chem.MolFromMolBlock(m) for m in mbs]` | |
| 31.10.2025 | add Hs | 2025.09.1 | stoat | `456 ms ± 2.34 ms` | `[Chem.AddHs(m) for m in ms]` | includes sanitization |
| 31.10.2025 | remove Hs | 2025.09.1 | stoat | `1.52 s ± 5.47 ms` | `[Chem.RemoveHs(m) for m in ms]` | includes sanitization |
| 31.10.2025 | generate DG conformers | 2025.09.1 | stoat | `44.1 s ± 170 ms` | `[rdDistGeom.EmbedMolecule(m,ps) for m in mhs]` | only 1000 molecules |
| 31.10.2025 | generate ETKDGv3 conformers | 2025.09.1 | stoat | `1min 5s ± 245 ms` | `[rdDistGeom.EmbedMolecule(m,ps) for m in mhs]` | only 1000 molecules |
| 31.10.2025 |  | 2025.09.1 | stoat | `` | `` ||
| 31.10.2025 |  | 2025.09.1 | stoat | `` | `` ||
| 31.10.2025 |  | 2025.09.1 | stoat | `` | `` ||
| 31.10.2025 |  | 2025.09.1 | stoat | `` | `` ||



## Machines
- Stoat: Intel i9-12900K, 64GB of RAM, Ubuntu

