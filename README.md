<img src="./lime-llama.svg" width="76" alt="SOLAMA AI">

# SOLAMA AI

We publish model weights in Solana transaction data and build tools to recover the original files. Our work covers archive formats, packet recovery and experimental inference in the Solana Virtual Machine.

[Website](https://solama.tech) · [X](https://x.com/Solama_ai)

## Verify the work

| Repository | What you can reproduce |
| --- | --- |
| [archive-verifier](https://github.com/solama-inference/archive-verifier) | Check 105 signed transactions offline or reconstruct the V1 weights from 6,630 signed transactions. |
| [recovery-proof](https://github.com/solama-inference/recovery-proof) | Remove each of 64 V3 data packets in turn, reconstruct it with XOR parity and check the recovery theorem in Lean. |

Both projects include signed transaction samples and run offline with Node.js 24. Neither requires a wallet.

## Research

**SOLAMA CORE** explores how to execute a transformer across multiple Solana transactions. The current V1 experiment runs in a local SVM. The public archive records model data. It makes no claim that validators have executed the inference workload on mainnet.

