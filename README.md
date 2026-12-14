![SOLAMA AI — Solana model archives](banner.png)

We publish model weights in Solana transactions and build tools for reconstructing the original files, checking signatures and recovering missing data.

[Website](https://solama.tech) · [Research updates](https://x.com/Solama_ai)

## Start with the evidence

| Project | Reproduce the result |
| --- | --- |
| [**Archive Verifier**](https://github.com/solama-inference/archive-verifier) | Verify 105 signed transactions offline, or reconstruct the V1 weights from all 6,630 transactions. |
| [**Recovery Proof**](https://github.com/solama-inference/recovery-proof) | Recover each of 64 missing packets in separate trials and check the XOR theorem in Lean. |

Both projects include signed samples. Run the offline checks with Node.js 24 and no wallet.

## Inference research

**SOLAMA CORE** investigates how to run a transformer across a sequence of Solana transactions. Our local V1 implementation reads weights from 38 separate accounts and computes all six transformer layers inside the Solana Virtual Machine.

In a local Agave test, all 243 transactions in an eight-character generation run finalized. The job account matched the LiteSVM reference after every transaction. This result covers local execution only.
