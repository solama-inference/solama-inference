![SOLAMA AI — Solana model archives](banner.png)

We publish model weights in Solana transactions and build tools for reconstructing the original files, checking signatures and recovering missing data.

[Website](https://solama.tech) · [Research updates](https://x.com/Solama_ai)

## [SOLAMA CORE](https://github.com/solama-inference/solama-core)

**Can a Solana program run all 28 layers of a 1.5B-parameter model and remember a previous message?** Our Rust decoder generated two replies on a private Agave validator. The experiment used 289,422 transactions. We compared 911,616 prediction scores and 15,147 intermediate checkpoint hashes against an independent WebAssembly implementation.

[Explore the program](https://github.com/solama-inference/solama-core/tree/main/program/src) · [Verify the signed capture](https://github.com/solama-inference/solama-core/blob/main/EVIDENCE.md) · [Read the research history](https://github.com/solama-inference/solama-core/blob/main/docs/RESEARCH.md)

Solana mainnet holds the model archives. The inference experiments run locally.

## Public verification tools

| Repository | Offline check | Latest runs |
| --- | --- | --- |
| [**Archive Verifier**](https://github.com/solama-inference/archive-verifier) | Verify 105 signed V1 transactions. Rebuild all 65 pieces with the optional mirror command. | [![verify](https://github.com/solama-inference/archive-verifier/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/solama-inference/archive-verifier/actions/workflows/verify.yml) [![mainnet](https://github.com/solama-inference/archive-verifier/actions/workflows/mainnet.yml/badge.svg?branch=main)](https://github.com/solama-inference/archive-verifier/actions/workflows/mainnet.yml) |
| [**V2 Verifier**](https://github.com/solama-inference/v2-verifier) | Check the 84,872-entry V2 index and authenticate 15 signed transactions. | [![verify](https://github.com/solama-inference/v2-verifier/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/solama-inference/v2-verifier/actions/workflows/verify.yml) [![mainnet](https://github.com/solama-inference/v2-verifier/actions/workflows/mainnet.yml/badge.svg?branch=main)](https://github.com/solama-inference/v2-verifier/actions/workflows/mainnet.yml) |
| [**Recovery Proof**](https://github.com/solama-inference/recovery-proof) | Test 64 single-packet erasures and check the XOR theorem in Lean. | [![verify](https://github.com/solama-inference/recovery-proof/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/solama-inference/recovery-proof/actions/workflows/verify.yml) [![mainnet](https://github.com/solama-inference/recovery-proof/actions/workflows/mainnet.yml/badge.svg?branch=main)](https://github.com/solama-inference/recovery-proof/actions/workflows/mainnet.yml) |

The original verifier code is MIT-licensed. Offline tests use Node.js 24. Each mainnet badge links to a two-transaction sample checked against public Solana RPC. Open a successful run to inspect the slots and signatures.
