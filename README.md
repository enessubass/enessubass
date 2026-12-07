# Enes Subas

**Independent Cryptography Researcher** — *Zero-Knowledge Circuits (`gnark`), Formal Verification (`Lean 4`), Elliptic Curve & Pairing Cryptanalysis, Reversible Quantum Circuits, and Side-Channel Engineering.*

---

### Research Focus

I build and formally verify high-performance cryptographic systems grounded in arithmetic geometry, with a strict **Zero-Illusion Engineering** standard: every algorithmic claim is backed by reproducible open-source code, unplanted cryptographic test vectors, adversarial negative soundness suites, and end-to-end wall-clock measurements.

- **Zero-Knowledge Arithmetic Circuits:** Near-lower-bound `secp256k1` / `secq256k1` R1CS & Plonk (KZG) circuits, Karatsuba principal-divisor MSMs, and friendly-cycle Nova IVC.
- **Mechanized Formal Verification:** Standalone, Mathlib-free `Lean 4` (`0 sorry`, `0` custom axioms) soundness proofs for elliptic-curve gadgets and folding schemes.
- **Elliptic Curve & Pairing Cryptanalysis:** Matrix-pencil Weil descent, skew-Hermitian rank collapse on pairing-friendly $\mathbb{G}_2$ twists, and multi-core C11 Block-Wiedemann linear algebra.
- **Quantum Circuit Synthesis & Side-Channel Security:** Bit-level simulated 256-bit reversible elliptic-curve adders (OpenQASM 2.0/3.0, zero dirty ancillas) and low-memory C11/NEON attacks beyond classical lattice barriers.

---

### Featured Research & Open-Source Releases

| Project | Domain | Key Verified Results | Status |
| :--- | :--- | :--- | :---: |
| **[`secp256k1-zk-gnark-ivc`](https://github.com/enessubass/secp256k1-zk-gnark-ivc)** | ZK-SNARKs · `gnark` · `Lean 4` | **451-R1CS** fixed-base (`444` proven lower bound) · **91.67× faster Plonk KZG ECDSA** (`219 ms` vs `20.1 s`) & **103× less RAM** (`52.6 MB` vs `5.43 GB`) · **37.99× faster Groth16** · **64-sig** zero-non-native `secp256k1 ↔ secq256k1` Nova IVC (`5.41 s`, `2 ms` verify) · **25 `Lean 4.36.0` theorems (`0 sorry`)** | [![CI](https://github.com/enessubass/secp256k1-zk-gnark-ivc/actions/workflows/ci.yml/badge.svg)](https://github.com/enessubass/secp256k1-zk-gnark-ivc/actions/workflows/ci.yml) · [`v1.0.0`](https://github.com/enessubass/secp256k1-zk-gnark-ivc/releases/tag/v1.0.0) |
| **Bit-Level Reversible 256-Bit `secp256k1` Quantum Adder & Batch GLV-Regev** | Quantum Circuits · OpenQASM 3.0 | Gate-level synthesized & C11 bit-simulated 256-bit `EC_MIXED_ADD_JACOBIAN_256` (`21.62M` gates, `0` dirty ancillas, `36–43%` fewer CCZ, `52–56%` lower depth vs Montgomery) + OpenQASM 2.0/3.0 + surface-code batch footprint | *Preprint & Artifact — Wave 2 (Upcoming)* |
| **Beyond the LLL/BKZ Barrier on `secp256k1` ECDSA** | Side-Channel · HNP · C11/NEON | Lock-free 8-core C11/NEON 4-list Schroeppel–Shamir (`2^{68}` in `26.3 MB` RAM, `19,914×` savings; `6^{24}` $\mu_6$-spin in `2.88 s`) & hybrid BKZ + Curve-MITM breaking `+40` bits beyond the 256-bit HNP lattice wall | *Preprint & Artifact — Wave 3 (Upcoming)* |
| **Skew-Hermitian Rank-12 Pencils & Order-4 Galois Collapse on Pairing $\mathbb{G}_2$** | Pairing Cryptanalysis · C11 BW | Bit-exact Rank `12` certification on **BN254, BLS12-381, BLS12-377, BW6-761, BLS24-315** ($\mathbb{F}_{p^4}$) + 8-core C11 Coppersmith Block-Wiedemann (`q = 230,683`, `9.5×–13.5×` Krylov+Eval, `30.37×` combined speedup) | *Preprint & Artifact — Wave 4 (Upcoming)* |

---

### Core Engineering & Verification Stack

- **ZK & Proof Systems:** Go (`consensys/gnark`), R1CS, Plonk (KZG), Groth16, Nova IVC / Relaxed R1CS
- **Formal Methods:** `Lean 4` (standalone kernel-checked proofs, `0 sorry`, zero external axioms)
- **High-Performance Cryptanalysis:** C11 (`arm64` NEON, `pthreads`, Montgomery/Barrett NTT, Block-Wiedemann), Python, `SageMath` / `Singular` / `fpylll`
- **Quantum Circuit Engineering:** Reversible gate synthesis (`X`/`CNOT`/`CCX`/Gidney `AND`), C11 bit-sliced simulation, OpenQASM 2.0 & 3.0

---

### Collaboration

Open to **ZK research grants**, **upstream circuit engineering (`gnark` / Halo2 / Noir)**, **formal verification**, and **cryptographic security collaborations**. Feel free to open an issue or discussion in any public repository.
