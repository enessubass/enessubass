# Enes Subas

Offensive Security & Software Engineer working across application security, AI-assisted mobile/security tooling, elliptic-curve cryptography (`secp256k1`, `gnark`), and formal verification (`Lean 4`).

### Open-Source Projects

- **[`mobiloop-mcp`](https://github.com/enessubass/mobiloop-mcp)** — Guarded MCP tooling for automated mobile build, Appium execution, security checks, and verification loops (TypeScript).
- **[`secp256k1-zk-gnark-ivc`](https://github.com/enessubass/secp256k1-zk-gnark-ivc)** [![CI](https://github.com/enessubass/secp256k1-zk-gnark-ivc/actions/workflows/ci.yml/badge.svg)](https://github.com/enessubass/secp256k1-zk-gnark-ivc/actions/workflows/ci.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25203344.svg)](https://doi.org/10.5281/zenodo.25203344) — Native `secp256k1` R1CS & Plonk circuits in Go (`gnark`), `secp256k1 <-> secq256k1` Nova IVC with an `O(1)` BN254 Decider, and a standalone `Lean 4.36.0` formalization (`25` theorems, `0 sorry`).
- **[`ecdsa-beyond-lll-sidechannel`](https://github.com/enessubass/ecdsa-beyond-lll-sidechannel)** [![CI](https://github.com/enessubass/ecdsa-beyond-lll-sidechannel/actions/workflows/ci.yml/badge.svg)](https://github.com/enessubass/ecdsa-beyond-lll-sidechannel/actions/workflows/ci.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25450042.svg)](https://doi.org/10.5281/zenodo.25450042) — Zero-dependency 8-core C11/NEON Schroeppel–Shamir (`2^68` in `26.3 MB` RAM) and hybrid BKZ + Curve-MITM `secp256k1` ECDSA key recovery beyond classical LLL/BKZ bounds.
- **[`hardened-j0-gnark-batch-plume`](https://github.com/enessubass/hardened-j0-gnark-batch-plume)** [![CI](https://github.com/enessubass/hardened-j0-gnark-batch-plume/actions/workflows/ci.yml/badge.svg)](https://github.com/enessubass/hardened-j0-gnark-batch-plume/actions/workflows/ci.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25450605.svg)](https://doi.org/10.5281/zenodo.25450605) — `CVE-2025-57801` / `GHSA-7fx8-hmgc-82jp` hardened `secp256k1` ECDSA and Poseidon2 Batch-PLUME nullifier circuits in `gnark`, with `49` standalone `Lean 4.36.0` proofs (`0 sorry`).

### Technical Stack

- **Security & Software Engineering:** Application Security (AppSec), Offensive Security, AI-driven DevSecOps, TypeScript, Go, C#/.NET, C/C++, Python, Mobile/Appium & MCP tooling
- **Cryptography & Formal Methods:** Elliptic-curve arithmetic (`secp256k1`), ZK proof systems (`consensys/gnark`), `Lean 4`, `SageMath`
