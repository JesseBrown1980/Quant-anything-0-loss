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

## Larger Wikipedia benchmark: individually verified completed cells

[Hosted run 46338579814](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46338579814). All listed cells report exact restoration with paid FNL1 framing. This is an individually verified snapshot, not a completed global fan-in. The enwik8 and 10 MB enwik9-prefix arm rosters are complete; the 1 GB enwik9 roster remains partial (Crown still running and two download failures at extraction).

| Corpus | Archive | Bytes | BPC |
|---|---|---:|---:|
| enwik8 | Crown | 20,190,492 | 1.615239 |
| enwik8 | XZ | 24,865,300 | 1.989224 |
| enwik8 | Zstandard | 26,944,285 | 2.155543 |
| enwik8 | BZIP2 | 29,008,817 | 2.320705 |
| enwik8 | GZIP | 36,445,299 | 2.915624 |
| enwik8 | Quant stream | 42,550,887 | 3.404071 |
| enwik8 | Quant rooms | 42,946,121 | 3.435690 |
| enwik8 | Raw framed | 100,000,057 | 8.000005 |
| enwik9 prefix 10 MB | Crown | 2,171,131 | 1.736905 |
| enwik9 prefix 10 MB | XZ | 2,721,336 | 2.177069 |
| enwik9 prefix 10 MB | Quant stream | 4,711,136 | 3.768909 |
| enwik9 prefix 10 MB | P-NP Omnibit | 34,971,749 | 27.977399 |
| enwik9 partial | XZ | 213,370,956 | 1.706968 |
| enwik9 partial | Zstandard | 235,328,997 | 1.882632 |
| enwik9 partial | GZIP | 322,592,046 | 2.580736 |
| enwik9 partial | Quant stream | 422,911,701 | 3.383294 |
| enwik9 partial | Raw framed | 1,000,000,057 | 8.000000 |

[enwik8 receipts](RESULT-ENWIK8-20261129.hbp) · [enwik9 prefix receipts](RESULT-ENWIK9-PREFIX-20261129.hbp) · [partial enwik9 receipts](RESULT-ENWIK9-PARTIAL-20261129.hbp).

The public 10 GB GitRAM source acquired SHA-256 b7419346497fd83c3eb6db5069b6c5f001fd28f6ff3791bbb08c29cd21c6a729, distinct from historical enwik10. No full 10 GB score until ordered inverse fan-in passes.

New [P-NP predictive gate](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/pull/4) and [Brown Ledger residual gate](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/pull/5) remain unaccepted experiments.

## P-NP predictive transfer: completed 95.8 MB cell (2026-11-30)

[Hosted run 46342337874](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46342337874), completed job 141596660827; [exact receipt](RESULT-PNP-PREDICTIVE-95MB-20261130.hbp). Partial run snapshot: 1 MB and 10 MB cells and global fan-in not complete at extraction. All four arms restored the original 95,823,079-byte source hash 65775c95ba220e9cc45bf6f2e80ce2ab738a78e1bb89ed9dbfa29f8a5980835b with source removed before decoding; six negative controls passed. Original P-NP fit/predict/range/Omega functions are called in a test-only adapter, not a new native acceptance.

| Arm | Archive bytes | BPC |
|---|---:|---:|
| identity-reset | 72,604,965 | 6.061585 |
| identity-carry | 72,603,641 | 6.061474 |
| omega-carry | 72,826,076 | 6.080045 |
| xz | 22,842,780 | 1.907080 |

Context carry saved 1,324 bytes versus same-model identity reset. Omega validation chose operator 12, but its held-out archive was 222,435 bytes larger than identity carry. All predictive arms lost substantially to the matched XZ control and previously verified original Crown archive (18,676,333 bytes on the same SHA). Preserve this NO_GAIN result; it does not establish trained model compression. The combined hard-residual/Brown/Crown gate is separate [PR #6](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/pull/6), still pending. Context carry does not mean a single uninterrupted arithmetic interval or cross-worker predictor state.

## Complete predictive fan-in and full-scale HOLD (2026-11-30)

[Run 46342337874](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46342337874) passed all four jobs including independent fan-in. [Twelve exact archive receipts](RESULT-PNP-PREDICTIVE-COMPLETE-20261130.hbp) supersede the prior partial snapshot. Same-model carry saves 13, 149 and 1324 bytes at 1MB, 10MB and 95.8MB respectively. Validation-selected Omega operator 12 loses to identity carry at every size. All three predictive archives lose to XZ; no standalone predictive gain. Preserve this negative result.

| Source bytes | Identity reset | Identity carry | Omega carry | XZ |
|---:|---:|---:|---:|---:|
| 1000000 | 761570 | 761557 | 762703 | 276968 |
| 10000000 | 7558940 | 7558791 | 7582236 | 2565984 |
| 95823079 | 72604965 | 72603641 | 72826076 | 22842780 |

Operator HOLD: [public 10GB run 46340956447](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46340956447) confirmed cancelled (21 cancelled jobs, one successful source job, no active jobs); [source branch PR #2](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/pull/2) disables further source-stage execution. No full 10GB BPC. Prior verified historical prefix results preserved. New priority: [corrected match predictor and four-floor Q-PRISM hierarchy](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/pull/7), then [bounded memory](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/pull/8). No unverified new compression gains promoted. The [combined gate](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/pull/6) required a filename correction and has not passed yet.

## First memory-bounded Crown results and Brown NO_GAIN (2026-11-30)

[Bounded run 46346995417](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46346995417), completed widths 24 and 26 only, [exact receipts](RESULT-CROWN-BOUNDED-PARTIAL-20261130.hbp). 12/12 archives restore the exact authenticated 1,000,000-byte historical enwik10 prefix (SHA a74116640350872f17ef8c9adbdf6940c221e3ccfae7f7599a3c88cd65837b05). Original compress() parity and 65,536 PRISM two-byte checks per cell passed. Width 27 and global fan-in remain pending at extraction.

| Mode | Width 24 archive bytes | Width 26 archive bytes |
|---|---:|---:|
| Original match logic, no hierarchy | 224456 | 222799 |
| Repaired unbounded match, no hierarchy | 220719 | 219722 |
| Repaired unbounded match + four floors | 224602 | 223504 |
| Bounded 2^20 + four floors | 224585 | 223485 |
| Bounded 2^14 + four floors | 224412 | 223230 |
| Bounded 2^20, no hierarchy | 220706 | 219709 |

Best completed configuration 26-bit bounded match/no hierarchy 219709 bytes (1.757672 BPC). Compared to original same-width archive, saves 3090 bytes; compared to prior raw Crown 28-bit Brown-control archive 222251 bytes, saves 2542 bytes (framing differs slightly). The repaired unbounded match activates on 790488 symbols vs original zero, and the 2^20 table on 784621 symbols (activation counts, not correct prediction counts), rejecting one mismatched context. The naive hierarchy worsens both paired repaired controls; preserve this NO_GAIN. Main 26-bit context tables allocate 2617245696 bytes vs 10468982784 at 28 bits; 2^20 tagged table 8388608 bytes, not total measured process RSS. History remains unbounded. Full shared decoder binary is 3779744 bytes separately from archive; no Hutter eligibility or no-float certification asserted.

[Brown run 46344769330](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46344769330) completed 1MB cell: [five results and 80 negative controls](RESULT-BROWN-1MB-20261130.hbp). Raw Crown 222251, raw XZ 276972, original slices+XZ 2180987, compact columns+XZ 822552, compact columns+Crown 825314 bytes. All restore exactly. No Brown preprocessing gain; likely loss of original byte/word context, not separately proven causal attribution. 10MB and fan-in pending. Combined and full-width hierarchy results not yet verified. 10GB remains suspended.

## Full bounded-memory fan-in and full enwik9 decision gate (2026-11-30)

[Bounded-memory run 46346995417](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46346995417) completed all four jobs, including independent fan-in. [18 exact archive results](RESULT-CROWN-BOUNDED-COMPLETE-20261130.hbp) supersede partial 24/26-bit snapshot. Best verified 1MB configuration: 27-bit bounded match/no hierarchy, 219496 bytes (1.755968 BPC); 26-bit equivalent 219709 bytes (1.757672 BPC), with half main context-table allocation. Native wrapper baseline parity passed. Old four-floor frequency mixer loses on this small source; this is not evidence sufficient to reject the architecture at scale.

Operator decision: small prefixes are correctness smoke tests; performance decision requires canonical full enwik9. [Full-stream depth experiment PR #10](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/pull/10), [run 46348594785](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46348594785), compares repaired 26-bit bounded Crown with zero, one, two, three and four active calibrated Q-PRISM expert floors over the entire ordered billion-byte source. No source partition or state reset; checkpoints at 10/100/250/500/750/1000 MB. Fresh archive-only reverse jobs and fan-in required. [Calibrated mixer PR #9](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/pull/9) smoke tests remain pending. No full enwik9 gain claimed yet. The public 10GB HOLD remains in force.

## First calibrated Crown gain, Brown complete, full enwik9 active (2026-11-30)

[Calibrated run 46348346936](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46348346936), completed 1MB cell 141615858008; [seven exact receipts and meters](RESULT-CROWN-CALIBRATED-1MB-20261130.hbp). Same authenticated historical enwik10 prefix and 26-bit table width. All seven archives restore exactly. 10MB cell and global fan-in pending at extraction.

| Mode | Archive bytes | BPC |
|---:|---:|---:|
| 0 original | 222799 | 1.782392 |
| 8 old frequency hierarchy | 223485 | 1.787880 |
| 10 corrected bounded fallback | 219709 | 1.757672 |
| 11 calibrated four floors | 219251 | 1.754008 |
| 12 match-gated calibration | 219453 | 1.755624 |
| 13 direct-byte routing | 219257 | 1.754056 |
| 14 calibrated 256 floor | 219273 | 1.754184 |

Mode 11 saves 458 bytes (about 0.2085%) against its matched mode 10 control; just 22 bytes against mode 14 and 6 bytes against direct-byte mode 13. No meaningful large-scale ranking yet. Expert state allocation 179200 bytes, shared decoder executable 3789560 bytes separately. This is a finite-precision causal calibration result, not proof of a compression guarantee or Hutter eligibility. All five full enwik9 depth encoders are active in [run 46348594785](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46348594785); authenticated source job passed. Live logs not accessible at this snapshot, so no full-stream score or checkpoint rank is reported.

[Brown complete fan-in 46344769330](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46344769330) passed all three jobs; [10 exact receipts](RESULT-BROWN-COMPLETE-20261130.hbp). Direct Crown wins both tested sizes; 10MB raw Crown 2049115 bytes versus compact Brown+Crown 8282223 bytes. Whole-source Brown preprocessing NO_GAIN on these sources.

[Combined run 46347591934](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46347591934) completed 1MB cell 141613435120; [10 exact receipts](RESULT-COMBINED-1MB-20261130.hbp), including 30 mutation checks. Direct Crown 222251 bytes beats all transformed arms, including residual+Crown 244408 and Omega-residual-Brown-Crown 855033 bytes. 10MB and fan-in pending. These preprocessing results do not decide the separate predictive hierarchy at 1GB. Full 10GB remains suspended.

## Full enwik9 depth tournament and strict integer gate — PASS (2026-11-30)

[Full tournament 46348594785](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46348594785) passed all 12 jobs (source, five encoders, five fresh archive-only decoders, fan-in). [Five full results and 30 checkpoints](RESULT-ENWIK9-CROWN-FLOORS-20261130.hbp). Canonical enwik9 SHA-256 159b85351e5f76e60cbe32e04c677847a9ecba3adc79addab6f4c6c7aa3744bc. All archives restore exactly, one continuous stream per configuration, 26-bit context width, bounded match dictionary.

| Active calibration floors | Archive bytes | BPC |
|---|---:|---:|
| 0 | 170037375 | 1.360299000 |
| 256 | 169908189 | 1.359265512 |
| 256 + 1024 | 169909019 | 1.359272152 |
| 256 + 1024 + 4096 | 169905953 | 1.359247624 |
| All four through 16384 | 169898306 | 1.359186448 |

Four floors save 139069 bytes versus matched control; 9883 bytes versus single floor. Improvement is small, not monotone across every floor and checkpoint. Single floor is better at 250MB; four floors win at 500MB, 750MB and 1GB. Full tournament completed 08:02 UTC after source acquisition at 03:41 UTC, about 4h21m. Legacy source includes floating expressions, so this is reference evidence only, NOT strict integer-only full-scale acceptance.

[Strict integer gate 46350707633](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean/actions/runs/46350707633) passed. [Three crate gates and seven exact archive receipts](RESULT-CROWN-INTEGER-GATE-20261130.hbp). Rust 1.81 Clippy forbids unsafe and float arithmetic, checked project source and emitted LLVM IR have no rejected float operations; integer replacement 19660, legacy reporting CLI removed. Seven archive hashes equal earlier 1MB reference. Scope is compiled project crates, not whole OS or standard library; full-scale strict run remains open. No speedup claimed. Next target: exact integer-native transition/address acceleration with measured archive parity, not another unchanged full-scale run. 10GB remains suspended.
