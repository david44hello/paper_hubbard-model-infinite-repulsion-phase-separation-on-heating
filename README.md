# Heating First Separates the Lightly Doped Hubbard Model at Infinite Repulsion into Two Phases, Then Dissolves the Hole-Rich One

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-24)  
**Permanent record:** https://mathpreprints.org/FZDMS.BNVQS  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25607655  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25607654

## Abstract

We consider the t-J model on the square and on the simple cubic lattice, close to half filling. For J = 0 it is the Hubbard model with an infinite repulsion. In a companion paper it was proved for the Hubbard model, and the proof holds for this model too, that at every sufficiently low positive temperature T it separates into a phase with few holes and a phase that is rich in holes, also for J = 0, where only the entropy of the spins drives the separation. Here we find the lower end of this two-phase region, and we describe the system above the upper end. The density of the holes in the phase with few holes is exp(-(D_d + o(1)) a^(2/(d+2))/T) for small J and T, where d is the dimension, -a is the free energy per site without holes, and D_d is a constant that is given by a variational problem for small groups of free fermions, each in its own region. This has the form of the density of an activated gas. The picture is that a hole can leave the other phase only together with its own region of parallel spins, and D_d a^(2/(d+2)) is the price of the cheapest group of holes. At small densities that are larger than the one of the phase rich in holes by any fixed factor, the holes are distributed homogeneously and the spins are nearly parallel, in windows of a fixed size, measured in units of the distance of the holes. For J = 0 this gives the phase diagram at low doping δ and low temperature, to leading order. There are two lines T_1(δ) ~ δ^((d+2)/d) and T_2(δ) ~ (log(1/δ))^(-(d+2)/d) with factors that are explicit, for T_2 up to the constant D_d. Below T_1 the holes are homogeneous and the spins are nearly parallel, in the same windows. Between T_1 and T_2 there are two phases. Above T_2, as long as T is small, the phase that is rich in holes is absent. So heating first separates the system into two phases, and at a much higher temperature it removes one of them.

## Contents

- `paper/hubbard_model_infinite_repulsion_phase_separation_on_heating_v1.pdf`: the paper (v1, 21 pages).
- `paper/hubbard_model_infinite_repulsion_phase_separation_on_heating_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-24 17:20:34 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981465** (`2026-12-24 19:41:33 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
