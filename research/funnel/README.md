# Original codec comparison — verified hosted results, 2026-11-29

All scores count bytes of actual archives, not an address to retained data. BPC = 8 * archive_bytes / original_bytes. Decoder binaries and evidence storage are separate costs. No claim of arbitrary lossless compression below information-theoretic limits.

## Completed experiments

- [Six common-source contest, 7/7 jobs PASS](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46338073681): [78 exact result rows](RESULT-SIX-SOURCES-20261129.hbp). Original Crown VC65 beat the best tested conventional codec on four of six inputs, including real text and code. Original P-NP Omnibit40 and Quant room/stream arms were measured unchanged with explicit framing, master-key and stub charges.
- [Authentic enwik10 prefix, 8/8 jobs PASS](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46339308723): [seven exact results and fan-in](RESULT-ENWIK10-PREFIX-20261129.hbp). All restore 95,823,079 bytes with SHA-256 65775c95ba220e9cc45bf6f2e80ce2ab738a78e1bb89ed9dbfa29f8a5980835b. This is NOT the full 10 GB experiment.

| Codec + FNL1 framing | Bytes |
|---|---:|
| Crown VC65 k=10 | 18,676,333 |
| XZ -9 | 22,842,780 |
| Zstd -19 | 24,689,770 |
| Bzip2 -9 | 26,507,439 |
| Gzip -9 | 32,755,994 |
| Original Quant stream + master key | 45,045,073 |
| Original Quant rooms + stubs + master key | 45,461,193 |

- [Hugging Face and Mythos original reverse controls, 2/2 jobs PASS](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46341303452): [receipts](RESULT-HF-MYTHOS-20261129.hbp). Both HF repositories contain the same selected 3,174-byte DOUBLE-RAINBOW-OIL GGUF body (same SHA); the three paid Path2 leaves and metadata total 4,807 bytes, not compression. Two leaves held without output. Original Mythos forward/reverse native replay passed; it reconstructs trit state, not inverse of lossy trit extraction and not Wikipedia inference.

## Outstanding scope

[Full 20-leaf public 10 GB GitRAM benchmark](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46340956447) is in progress at the source stage; no full-corpus score. The dated public dump may not match the historical 10 GB source. [Original P-NP README](https://github.com/JesseBrown1980/P-NP/blob/f4c73fb630c38fc05628be2e6ff7a78643167867/README.md) defines the native source-bound continuous causal coder, 40 reversible transformations, independent fabric, and verification policy. The new predictive adapter is a separate research experiment; no arbitrary-source predictive win or GNN forward parity is claimed here. The existing original legacy Crown source has float initializers and is not newly native-certified by these measurements.
