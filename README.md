![SOLAMA AI — Solana model archives](banner.png)

We publish model weights in Solana transactions and build tools for reconstructing the original files, checking signatures and recovering missing data.

[Website](https://solama.tech) · [Research updates](https://x.com/Solama_ai)

## Public verification tools

| Repository | Offline check | Latest runs |
| --- | --- | --- |
| [**Archive Verifier**](https://github.com/solama-inference/archive-verifier) | Verify 105 signed V1 transactions. Rebuild all 65 pieces with the optional mirror command. | [![verify](https://github.com/solama-inference/archive-verifier/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/solama-inference/archive-verifier/actions/workflows/verify.yml) [![mainnet](https://github.com/solama-inference/archive-verifier/actions/workflows/mainnet.yml/badge.svg?branch=main)](https://github.com/solama-inference/archive-verifier/actions/workflows/mainnet.yml) |
| [**V2 Verifier**](https://github.com/solama-inference/v2-verifier) | Check the 84,872-entry V2 index and authenticate 15 signed transactions. | [![verify](https://github.com/solama-inference/v2-verifier/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/solama-inference/v2-verifier/actions/workflows/verify.yml) [![mainnet](https://github.com/solama-inference/v2-verifier/actions/workflows/mainnet.yml/badge.svg?branch=main)](https://github.com/solama-inference/v2-verifier/actions/workflows/mainnet.yml) |
| [**Recovery Proof**](https://github.com/solama-inference/recovery-proof) | Test 64 single-packet erasures and check the XOR theorem in Lean. | [![verify](https://github.com/solama-inference/recovery-proof/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/solama-inference/recovery-proof/actions/workflows/verify.yml) [![mainnet](https://github.com/solama-inference/recovery-proof/actions/workflows/mainnet.yml/badge.svg?branch=main)](https://github.com/solama-inference/recovery-proof/actions/workflows/mainnet.yml) |

The original verifier code is MIT-licensed. Offline tests use Node.js 24. Each mainnet badge links to a two-transaction sample checked against public Solana RPC. Open a successful run to inspect the slots and signatures.

## Inference research

**SOLAMA CORE** investigates how to run a transformer across a sequence of Solana transactions. Our local V1 implementation reads weights from 38 separate accounts and computes all six transformer layers inside the Solana Virtual Machine.

In a local Agave test, all 243 transactions in an eight-character generation run finalized. The job account matched the LiteSVM reference after every transaction. This result covers local execution only.
