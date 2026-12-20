# Enes Subas

Offensive Security & Software Engineer working across application security, AI-assisted mobile/security tooling, elliptic-curve & post-quantum cryptography (`secp256k1`, `BN254`, `BLS12-381`, `ML-KEM`), zero-knowledge circuits (`gnark`), and formal verification (`Lean 4`).

---

### Security & Developer Tooling

- **[`mobiloop-mcp`](https://github.com/enessubass/mobiloop-mcp)** — Guarded MCP tooling for automated mobile build, Appium execution, security checks, and verification loops (`TypeScript`).

### Zero-Knowledge Circuits & Formal Verification (`gnark` · `Lean 4`)

- **[`secp256k1-zk-gnark-ivc`](https://github.com/enessubass/secp256k1-zk-gnark-ivc)** [![CI](https://github.com/enessubass/secp256k1-zk-gnark-ivc/actions/workflows/ci.yml/badge.svg)](https://github.com/enessubass/secp256k1-zk-gnark-ivc/actions/workflows/ci.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25203344.svg)](https://doi.org/10.5281/zenodo.25203344) — Native `secp256k1` R1CS & Plonk circuits (`451`-R1CS Eisenstein fixed-base, Karatsuba divisor ECDSA), `secp256k1 <-> secq256k1` Nova IVC + `O(1)` BN254 Decider, and `25` standalone `Lean 4.36.0` proofs (`0 sorry`).
- **[`hardened-j0-gnark-batch-plume`](https://github.com/enessubass/hardened-j0-gnark-batch-plume)** [![CI](https://github.com/enessubass/hardened-j0-gnark-batch-plume/actions/workflows/ci.yml/badge.svg)](https://github.com/enessubass/hardened-j0-gnark-batch-plume/actions/workflows/ci.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25450605.svg)](https://doi.org/10.5281/zenodo.25450605) — `CVE-2025-57801` / `GHSA-7fx8-hmgc-82jp` hardened `secp256k1` ECDSA (`101k` R1CS, `8/8` adversarial rejections) and Poseidon2 GLV-RLC `Batch-PLUME` nullifiers on `BN254`, with `49` `Lean 4.36.0` proofs (`0 sorry`).

### Side-Channel Cryptanalysis, Post-Quantum & Quantum Circuits (`C11/NEON` · `OpenQASM` · `Lean 4`)

- **[`aniso-w1-secp256k1-frost-mlkem`](https://github.com/enessubass/aniso-w1-secp256k1-frost-mlkem)** [![CI](https://github.com/enessubass/aniso-w1-secp256k1-frost-mlkem/actions/workflows/ci.yml/badge.svg)](https://github.com/enessubass/aniso-w1-secp256k1-frost-mlkem/actions/workflows/ci.yml) — Anisotropic principal-axis whitening (`Aniso-W1`) & 8-core C11 BDD (`57.1 Mnodes/s`): sub-2-bit `secp256k1` `xpub`, BIP-340 / RFC 9591 FROST & BIP-327 MuSig2 `even-y` audit + `r_mask` defense (`0/4 KILL`), structural Ring/Module-LWE `ML-KEM`, and `16` `Lean 4.36.0` proofs (`0 sorry`).
- **[`ecdsa-beyond-lll-sidechannel`](https://github.com/enessubass/ecdsa-beyond-lll-sidechannel)** [![CI](https://github.com/enessubass/ecdsa-beyond-lll-sidechannel/actions/workflows/ci.yml/badge.svg)](https://github.com/enessubass/ecdsa-beyond-lll-sidechannel/actions/workflows/ci.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25450042.svg)](https://doi.org/10.5281/zenodo.25450042) — Zero-dependency 8-core C11/NEON Schroeppel–Shamir (`2^68` in `26.3 MB` RAM, `6^24` in `2.88 s`) and hybrid BKZ + Curve-MITM `secp256k1` ECDSA recovery (`+40` bits beyond classical LLL/BKZ).
- **[`hexagonal-glv-minerva-xpub`](https://github.com/enessubass/hexagonal-glv-minerva-xpub)** — `libsecp256k1` `100k` Voronoi audit, zero-reuse `xpub` Hexagonal 2D `GLV-Minerva` ECDSA/BIP-340/FROST/MuSig2 analysis, and `48` `Lean 4.36.0` proofs (`0 sorry`).
- **[`secp256k1-quantum-solinas-regev`](https://github.com/enessubass/secp256k1-quantum-solinas-regev)** [![CI](https://github.com/enessubass/secp256k1-quantum-solinas-regev/actions/workflows/ci.yml/badge.svg)](https://github.com/enessubass/secp256k1-quantum-solinas-regev/actions/workflows/ci.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25451004.svg)](https://doi.org/10.5281/zenodo.25451004) — Gate-level 256-bit reversible `secp256k1` quantum adder (`0` dirty ancillas, C11 bit-simulated), `7.36 MB` OpenQASM 2.0/3.0 export, and multi-target Batch GLV-Regev surface-code analysis.

### Elliptic-Curve & Pairing Cryptanalysis (`C11/NEON` · `SageMath` · `Lean 4`)

- **[`v4-syms5-artin-dixon-fq4`](https://github.com/enessubass/v4-syms5-artin-dixon-fq4)** [![CI](https://github.com/enessubass/v4-syms5-artin-dixon-fq4/actions/workflows/ci.yml/badge.svg)](https://github.com/enessubass/v4-syms5-artin-dixon-fq4/actions/workflows/ci.yml) — Equivariant Artin–Dixon resultants: Twisted Edwards `10×10` (`13.49 µs`), `SymS_5` $V_4$ `88×88` (`11.5 ms`, `62.5%` Landen 2-isogeny volcano, live blind `k=6444`) & $\mathbb{Z}/2\mathbb{Z}$ `168×168` over $\mathbb{F}_{q^4}$, Genus-2 `6×6` Static Schur ARM64 NEON4x (`1.966 µs/cand`, `13,351.6×` vs Singular), and `92/156` `Lean 4.36.0` theorems (`0 sorry`).
- **[`pinpoint-hex-kangaroo-secp256k1`](https://github.com/enessubass/pinpoint-hex-kangaroo-secp256k1)** [![CI](https://github.com/enessubass/pinpoint-hex-kangaroo-secp256k1/actions/workflows/ci.yml/badge.svg)](https://github.com/enessubass/pinpoint-hex-kangaroo-secp256k1/actions/workflows/ci.yml) — Real 256-bit `secp256k1` 8-core Batch-64 2D Hexagonal-Eisenstein $\mu_6$-Kangaroo (`30.2 Mops/s`, Euler–Lagrange infimum `0.660001√W`, 64-target `0.1187√W`, `1D -> 2D` GLV phase diagram) and `34` `Lean 4.36.0` theorems (`0 sorry`).
- **[`pairing-g2-skew-hermitian-symy3`](https://github.com/enessubass/pairing-g2-skew-hermitian-symy3)** [![CI](https://github.com/enessubass/pairing-g2-skew-hermitian-symy3/actions/workflows/ci.yml/badge.svg)](https://github.com/enessubass/pairing-g2-skew-hermitian-symy3/actions/workflows/ci.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25451536.svg)](https://doi.org/10.5281/zenodo.25451536) — Skew-Hermitian Rank-12 matrix pencils, Order-4 Galois collapse (`BLS24-315`), 5-curve certification (`BN254`, `BLS12-381`, `BLS12-377`, `BW6-761`, `BLS24-315`), and 8-core C11 Block-Wiedemann + 62-bit NTT.
- **[`pfaffian-schur-dixon-syms4`](https://github.com/enessubass/pfaffian-schur-dixon-syms4)** — Universal short-Weierstrass `20x20 -> 12x12` Pfaffian–Schur Dixon reduction, 30-bit NEON4x solver, and `46` `Lean 4.36.0` proofs (`0 sorry`).
- **[`j0-universal-tm-radical-free`](https://github.com/enessubass/j0-universal-tm-radical-free)** — Universal all-$m$ $j=0$ radical-free elimination, C11 `BN254`/`BLS12-381` benchmarks, and `63` `Lean 4.36.0` proofs (`0 sorry`).
- **[`genus2-sqrt-pi-A-bicyclic-ic`](https://github.com/enessubass/genus2-sqrt-pi-A-bicyclic-ic)** — Genus-2 $\sqrt{\pi A}$ bicyclic index calculus, 8-core 46-bit C11 solver, and `46` `Lean 4.36.0` proofs (`0 sorry`).

---

### Technical Stack

- **Security & Software Engineering:** Application Security (AppSec), Offensive Security, AI-driven DevSecOps, TypeScript, Go, C#/.NET, C/C++ (`arm64` NEON), Python, Mobile/Appium & MCP tooling
- **Cryptography & Formal Methods:** Elliptic-curve, pairing & lattice arithmetic (`secp256k1`, `BN254`, `BLS12-381`, `ML-KEM`), ZK proof systems (`consensys/gnark`), `Lean 4`, `SageMath`, `OpenQASM`
