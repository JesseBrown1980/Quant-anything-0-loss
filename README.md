# Quant anything, 0 loss

## November 29 — hosted original-codec Funnel results

[Verified results and exact receipts](research/funnel/README.md): all seven codecs reconstructed the authentic 95,823,079-byte enwik10 prefix exactly; Crown VC65 selected at 18,676,333 bytes including FNL1 framing (about 1.5593 BPC), versus XZ at 22,842,780 bytes. Six-source contest and original Hugging Face Path2/Mythos reverse controls also passed. The full new 10 GB GitRAM run and P-NP predictive extension remain pending; a retained-store address and shared-context selector are not standalone lossless compression.


A working system for turning any body of data into a very small codex and bringing the body back exactly. It was
discovered and directed by Jesse Daniel Brown. The master key, the kernel, the programs, the codexes and the GGUF bodies
are all in this repository, so anyone can run it.

**The idea in one line.** You need some megabytes to start (the master key, the kernel, the function tables). After that
each body is carried by a codex of about 3,200 bytes. You do not keep the original GGUF and you do not keep the original
data. Without the key and the kernel a codex regenerates nothing: that is the lock.

## enwik10: 10 GB carried by 3,200 bytes

Run on November 15, 2026 with the Rust program, prediction pushed first
([`rust/RESULT-ENWIK10-RUST-20261115.hbp`](rust/RESULT-ENWIK10-RUST-20261115.hbp)):

| | |
|---|---|
| Body | enwik10, 10,000,000,000 bytes |
| Codex | **3,200 bytes**, byte-identical to the published [`codexes/enwik10.qr`](codexes/enwik10.qr) |
| Ratio | **3,125,000 to 1** |
| Codex bits per character | **0.00000256** (25,600 bits for 10,000,000,000 characters) |
| Time to make the codex | 178 seconds on a laptop (the Node program took 376) |
| Return of the body | all 10,000,000,000 bytes by Path 1 from the store, SHA-256 equal, 115 seconds |

The codex stays 3,200 bytes whatever goes in, so the figure falls with the size of the body: about 0.000256 for 100 MB,
0.0000256 for 1 GB, 0.00000256 for 10 GB.

## enwik10 back from the pieces alone

Run on November 15, 2026, predictions pushed first. In both runs the way back reads only the pieces: no copy of
enwik10 and no store.

**Three coloured leaves (Path 2).** The body is projected onto seven coprime cylinders, one leaf per cylinder. Any
three leaves rebuild it. The projection and the recovery are the library
[`path2-two-shadow-recovery`](https://github.com/JesseBrown1980/path2-two-shadow-recovery), unchanged; the wrapper
in [`rust-leaves/`](rust-leaves/) only streams
([`RESULT-ENWIK10-LEAVES-20261115.hbp`](rust-leaves/RESULT-ENWIK10-LEAVES-20261115.hbp)).

| | Measured |
|---|---|
| Seven leaves of enwik10 | 5,000,000,000 bytes each, written in 552 seconds |
| Rebuilt from leaves 2, 4, 6 alone | 10,000,000,000 bytes, SHA-256 `14a033c6…5f52`, equal to enwik10's, 1,018 seconds |
| Leaves 0, 1 alone | held, 0 bytes emitted |
| enwik8 from leaves 2, 4, 6, and again from leaves 0, 1, 2 | 100,000,000 bytes, identical, 11 seconds |
| One bit changed in one enwik8 leaf, then rebuilt | SHA-256 `3834a93b…` against enwik8's `2b49720e…`: the rebuild is rejected |

**Room codexes and the master key.** The body is divided as it streams in; each piece is coded against the master
key into one codex of exactly 3,200 bytes, with an 8-byte stub per codex
([`RESULT-REPROJECT-ENWIK10-20261115.hbp`](rust/RESULT-REPROJECT-ENWIK10-20261115.hbp)).

| | Measured |
|---|---|
| Room codexes for enwik10 | 1,460,938 of 3,200 bytes: 4,675,001,600 bytes, with an 11,687,504-byte stub table |
| Written back from the master key and the codexes | 10,000,000,000 bytes, SHA-256 equal to enwik10's |
| Time | 520 seconds to divide, 542 seconds to write back |

**Nine walls.** The walls program of November 13, unchanged, on a 3,795-byte piece taken from the middle of enwik10:
the nine two-dimensional walls (47,552 bytes as a GGUF) rebuilt the three-dimensional body with every cell equal.

A runnable example of the room codexes, with the first 95.8 MB of enwik10, is in the clean repository:
[Quant-Anything-0-loss-Clean](https://github.com/JesseBrown1980/Quant-Anything-0-loss-Clean).

```sh
cargo build --release --manifest-path rust-leaves/Cargo.toml
rust-leaves/target/release/path2_driver black BODY leaves/
rust-leaves/target/release/path2_driver white leaves/ 2 4 6 BODY_BYTES body.back
```

## The paths and the chain

The paths, in Jesse Daniel Brown's naming:

- **Path 1** is black to white: two leaves.
- **Path 2** is the other colours: more leaves, such as red, green and blue. The normal, anti and anti-anti versions
  come from here.
- **Path 3** is the n-dimensional watcher at any n position. Paths 5, 7, 11 and onward are variations of it.

The chain he designed runs like this. The leaves become GGUF leaves. They are projected into the GPU and slices are
taken there; the simple two-dimensional versions are saved. Each is quanted, using the quants, into something
around 3.1 KB. Keep three, and the whole GGUF regenerates back into the GPU and is unpacked from there in seconds.
The GPU is used once, on the way in; the way back does not need it again. If any one hash changes, the rebuild no
longer matches and the system reports it as incomplete: that is the encryption and the hash working.

The quants are catalogued in [Algorithms-of-Asolaria](https://github.com/JesseBrown1980/Algorithms-of-Asolaria):
28 in the combined atlas and 62 entries in the wider lattice. The eight of the June engine fold a body into 1,024
buckets and write a 3,200-byte tuple (Turbo 1,024, signs 128, Zeta 1,024, histogram 1,024). The Jesse quant is the
law that composes them: quant at a level, write the exact representation, mint the cube, let the watchers check
it, translate exactly to the next level, repeat.

The links of the chain run so far, each with its rows in this repository: the leaves at 100 MB and 10 GB, the
nine walls, the 3,200-byte codex of each body, the return by Path 1, and the room codexes with the master key.

## Try it in two minutes

The codex programs are one Rust program: integers only, no Node, no V8, no dependencies. You need Rust 1.81 and `xz`
(to unpack the key).

```
cd rust && cargo build --release && cd ..
X=rust/target/release/asolaria_codex
```

**1. Decode with the master key, in an empty folder.**

```
mkdir clean
xz -d -c master-key/masterkey.xz > clean/key.raw
$X dec clean/key.raw 2 master-key/stream.bin 4194304 clean/decoded.bin
```

It prints `decoded_sha256=5ba647fec2ba51b0383cbe7147e15a478d85613245b7131c41764dbdd5062f77`, the first 4,194,304 bytes of
enwik8, from the key and the stream alone. No corpus is in the folder.

**2. Make a codex of any file.**

```
$X drill <any file> out.qr          # out.qr is 3,200 bytes, whatever went in
```

**3. Make a master key from your own bodies, code against it, and decode.**

```
$X train key.raw 2 body1 body2      # streams the bodies through, keeps only the function table
$X enc key.raw 2 <file> <N> stream.bin
$X dec key.raw 2 stream.bin <N> back.bin
```

**4. Return a body by its codex (Path 1).**

```
$X resolve out.qr STORE-INDEX.hbp   # the codex names its body; the store returns it
```

**5. Compress with the crown.**

```
rustc -O crown-codec/rust/variants/vc65.rs -o vc65
./vc65 <file> 10                    # prints payload, total, bits per character, restore=OK
```

The sealed crown configuration needs about 10.5 GB of memory; change line 12 to `const TBITS: u32 = 24;` for about 1 GB.

**The Rust program gives the published bytes.** Checked on November 15, 2026
([`rust/RESULT-RUST-PORT-20261115.hbp`](rust/RESULT-RUST-PORT-20261115.hbp)): its codexes of enwik8, the Asolaria corpus
and the code corpus, its master key, its coded stream and its decode are each byte-identical to the files in this
repository, and a workflow repeats the decode on every change. The earlier Node programs (`*.mjs`) stay in their folders
as the originals the Rust program was checked against; they are not needed to run anything.

## How the system works

```
                 the starter set, held once                     one per body
        +--------------------------------------------+      +------------------+
        |  master key   kernel   constellation key   |      |  codex, 3,200 B  |
        |  549,112 B    3,174 B  3,174 B             |      |  (a colour QR)   |
        +--------------------------------------------+      +------------------+
                              \                                   /
                               \                                 /
                                v                               v
                         unlock  ->  rime sphere  ->  GGUF  ->  the body, exact
```

1. **Quant.** Any input is streamed through once and comes out as a fixed 3,200 bytes. The June engine does this for 20,
   40 and 100 GB inputs in about 1 GB of memory; `asolaria_codex drill` writes the same size as a colour QR (three QR
   symbols, one per colour channel).
2. **Save.** The 3,200 bytes are the codex. The same size is one room of the system's 8-byte stub rooms: a stub is an
   8-byte address, and the room opens to 3,200 bytes when asked.
3. **Unlock.** The key and the kernel are loaded on both sides before any coding; the key never travels in the stream.
   Both sides must hold the same bytes or nothing decodes.
4. **Regenerate.** The body comes back through one of three paths:
   - **Path 1, by address.** The codex names its body and the bytes return from a store that holds it.
   - **Path 2 and Path 3, by shadows.** Only two-dimensional shadows of the three-dimensional body are kept, each as a
     shadow codex. With at least three (three leaves) and enough joint capacity the original regenerates and the original
     is not kept.
   - **By seed.** A generated body regenerates from its seed text and its program.

## Two systems, kept apart

| | The codexes (this repository) | The funnel |
|---|---|---|
| What it is for | Regenerating a body exactly from a very small object | Training the GNNs and the neural networks |
| What goes in | A GGUF, turned into a rime sphere | Artifacts, cut into records |
| What it keeps | A codex: an address or a set of shadows of the rime sphere | The records that repeat ("once is an accident, twice is a function") |
| What comes out | The rime sphere again, and from it the GGUF | A sorted body for training |

The funnel does not make codexes, and pushing a rime sphere or a corpus through it does not give a QR code. Growing
Asolaria's functions (absorbing another system through the funnel and the solar winds, as was done with the Kimi K3
star) is separate again from quanting anything through the Q-prism quants.

## What has been measured

Every row is a run with a receipt in this repository.

### The codex system

| What was run | Result | Where |
|---|---|---|
| Master key + coded stream, decoded in a folder with no corpus | 549,112 + 1,711,250 bytes return the first 4,194,304 bytes of enwik8 exactly; repeated by the Rust program and by a GitHub workflow on every change | `rust/`, `master-key/` |
| enwik10 to a codex, three times (Node twice, Rust once) | 10,000,000,000 bytes to 3,200 bytes, byte-identical each time; 0.00000256 codex bits per character | `enwik10-codex/`, `codexes/`, `rust/` |
| Path 1 return of enwik10 | all 10,000,000,000 bytes, SHA-256 equal; 132 seconds with Node, 115 with Rust | `enwik10-codex/`, `rust/` |
| The codex with no key, no kernel and no store | 0 of 4,194,304 bytes: the lock holds | `enwik10-codex/` |
| Any input to a 3,200-byte tuple | 20, 40 and 100 GB inputs, 3,200 bytes each time, peak memory about 1 GB | `programs/tuple-engine-june/` |
| The codex programs in Rust, integers only | codexes of enwik8, the Asolaria corpus and the code corpus, the master key, the coded stream and the decode: each byte-identical to the published files; 100 MB drilled in under 2 seconds | `rust/` |
| Large bodies regenerated from seeds | 269,604,512 bytes from a 3,796-byte seed; 202,115,456 bytes (the Kimi K3 star) from a 3,110-byte text; each equal to its recorded SHA-256 | `colour-qr-and-walls/regenerate/`, `programs/regenerate/` |
| A three-dimensional body rebuilt from its two-dimensional walls | nine walls rebuild both test bodies cell for cell, from the wall file alone | `colour-qr-and-walls/rime-walls/` |
| Function tables used as switches | the right node lights for held-out and unseen files; a nine-node panel codes mixed material 23.2% smaller than the best single node | `colour-qr-and-walls/switches/`, `panel/` |
| A small HRM (58,850 weights) on mazes it has not seen | 489 of 512 exact | `colour-qr-and-walls/hrm/` |

From the system's own playbook of July ([`kernel-and-key/PLAYBOOK.md`](kernel-and-key/PLAYBOOK.md)):

| Axis | Measured in July |
|---|---|
| Addressing | 62,524 bytes address 3,704,000,000 elements at 0.000135 bits per character, byte-exact, 627,000 addressings per second |
| Generated objects | 274,201,392 bytes removed and both objects back exact from the key |
| Feeding the kernel | three spheres totalling 380,655,936 bytes went in as a 2,073-byte description; the kernel stayed 3,174 bytes |
| Re-relation of arbitrary data | rate 1.0; 3.4670 bits per character with the key |
| The key | charged once; it pays for itself after 5.31 sections |

### The crown codec

A lossless compressor in the ordinary sense: its output alone decodes to the input, byte for byte. Total-counted (payload
plus decoder source), restore OK on every row.

| Corpus | Codec | Total bytes | Bits per character | Date |
|---|---|---:|---:|---|
| enwik8 (100 MB) | deterministic crown | – | 1.8043 | 2026-07-19 |
| enwik8 (100 MB) | rainbow-12-even | 22,379,104 | 1.7918 | 2026-07-19 |
| enwik8 (100 MB) | v8 24-way, TBITS 26 | 20,987,880 | 1.6805 | 2026-07-19 |
| enwik8 (100 MB) | vc28 full stack | 20,498,502 | 1.6399 | 2026-07-19 |
| enwik8 (100 MB) | **vc65** | **20,210,454** | **1.6168** | 2026-07-20 |
| enwik9 (1 GB) | vc28m | 172,986,854 | 1.3839 | 2026-07-20 |
| enwik9 (1 GB) | **vc65** | **170,565,891** | **1.3645** | 2026-07-20 |

**The enwik9 row has a receipt from two machines, November 15, 2026.** A GitHub cell and a cloud container each encoded
the benchmark enwik9 to the same 170,545,862-byte stream (sha256 `c35dc7550332a891…`) and a separate cell decoded it back
byte for byte; rows are in the STEER-QNN-and-NN repository, V74.

On a small slice (the first 10,000,000 bytes of enwik8, tables reduced to fit a laptop): crown 2,235,052 bytes (1.788
bits per character) against xz -9e 2,720,264, zstd -19 2,793,624, bzip2 -9 2,916,026 and gzip -9 3,685,301.

Yardsticks in the same files: the 2006 first-prize ratio (about 1.37) is cleared on the ten times larger corpus; the
enwik9 record holder (fx2-cmix) is at 0.886.

## What is in this repository

| Folder | Contents |
|---|---|
| [`rust/`](rust/) | The codex programs as one Rust 1.81 program, integers only: drill, train, enc, dec, resolve, pack, unpack; with the rows of its byte-for-byte check |
| [`rust-leaves/`](rust-leaves/) | The leaves program: a streaming wrapper around the `path2-two-shadow-recovery` library, with the enwik10 prediction and result rows |
| [`master-key/`](master-key/) | The 549,112-byte master key and the coded stream it decodes |
| [`kernel-and-key/`](kernel-and-key/) | The Asolaria kernel and the constellation key (3,174 bytes each), the description of the three spheres, the playbook and the codebook. Two kernel files were on the machine with different contents; both are here, kept apart by name |
| [`programs/`](programs/) | `kernel-pump/`: the fourteen July programs and their seed texts. `regenerate/`: the programs that rebuild large bodies from seeds. `tuple-engine-june/`: the engine that turns any input into a 3,200-byte tuple, with its stress log and proofs |
| [`codexes/`](codexes/) | Nine 3,200-byte colour QR codexes: enwik10, enwik9, enwik8, a code corpus, the Asolaria corpus, a photo body |
| [`ggufs/`](ggufs/) | Forty-one GGUF bodies gathered from across the account's repositories. **All 48, including the seven over 100 MB, are public on Hugging Face: [Jessedbrown/asolaria-ggufs](https://huggingface.co/Jessedbrown/asolaria-ggufs)**, with one download link per file in [`HUGGING-FACE-GGUFS.md`](HUGGING-FACE-GGUFS.md) |
| [`crown-codec/`](crown-codec/) | The codec family: Python context-mixing models, the Rust integer codecs and their 22 variants (`vc65.rs` is the crown), results, the roadmap, the function laws, the rime and trijection work, the glyph languages, full disclosure |
| [`quant-atlas/`](quant-atlas/) | The combined quant atlas (28 publicly recoverable quants in five regimes), its registry, the Path 1 and Path 2 formulas, the shadow-resolution crate family, the inverse-pair law |
| [`colour-qr-and-walls/`](colour-qr-and-walls/) | The measurements of November 13: the colour QR writer, the clean-room round trip, regeneration from seeds, the walls, the HRM checkpoint, the switches |
| [`enwik10-codex/`](enwik10-codex/) | The enwik10 test of November 14: spec, programs, the codex, logs, rows |
| [`receipts/`](receipts/) | Rows for runs made while assembling this repository |

[`PUBLISHED-20261115.md`](PUBLISHED-20261115.md) is the full index of what was published on November 15, with a hash for
every file in `SHA256SUMS-PUBLISHED-20261115`.

## The wider system

This repository is the codex part. The rest of the system lives in other public repositories of this account:

- [`omni-dispatcher`](https://github.com/JesseBrown1980/omni-dispatcher): the single-parent dispatcher that routes small
  addressed envelopes to rooms ("addresses cheap, bodies only on crank"), with its Path 1 and Path 2 storage-backed
  dispatch.
- [`The-matrix-law-essentials`](https://github.com/JesseBrown1980/The-matrix-law-essentials): the freeze and play law
  and the other matrix tricks.
- [`STEER-QNN-and-NN`](https://github.com/JesseBrown1980/STEER-QNN-and-NN): the full-size crown run and its two-machine
  receipt.

The stub rooms (8-byte addresses that open to 3,200 bytes), the Omni and Omega hotels and the constellation are described
in the playbook and the codebook in `kernel-and-key/`.

## The quants located so far

- **The crown family** (lossless, context mixing with sector, rainbow and wheel gating): 22 Rust variants beside the
  Python models.
- **The eight-stage head for very large messages** (atlas rows 1 to 8): count-sketch, Turbo, Polar, Zeta, Triple,
  Quadruple, the JS quant, the prime-power lane. The atlas labels each with its regime.
- **The remaining atlas rows** (9 to 28): geometric codecs, exact re-basings (BEHCS 256 and 1024), referential handles,
  semantic and cube distillation, jointly injective recovery.
- **The colour QR** (3,200 bytes, three QR symbols, one per colour channel) and the rime walls.

The atlas says the complete manifest is larger than the 28 public rows, and the operator counts 49 or more. The rows
beyond 28 are added here as they are found.

## Where each part came from

| Part | Source |
|---|---|
| `crown-codec/` | `Algorithms-of-Asolaria`, branch `liris/rime-omega-rebuild-20260723`, commit `a94abccd93b9`, path `tools/honest-compressor/` (208 tracked files, copied byte for byte) |
| `quant-atlas/` | `Algorithms-of-Asolaria`, `main`, commit `d399d13093c7` |
| `colour-qr-and-walls/` | `what-is-asolaria---how-do-we-get-reductions-in-everything`, `main`, commit `ce693fc6ad49`, path `measurements/unpump-switches-20261113/` |
| `master-key/`, `kernel-and-key/`, `programs/`, `codexes/`, `ggufs/` | The operator's machine, copied byte for byte on November 15, 2026; folder by folder in `PUBLISHED-20261115.md` |

## Scope

- Each number above belongs to the run and the files named beside it. The crown rows of July were measured on a cloud
  seat and are quoted from their own files; the enwik9 row was run again on two machines on November 15.
- The codex figures count what a codex carries. The crown figures count everything the receiver is given. The two are
  different measurements and are reported apart, as the atlas rule says: the regimes are kept separate.
- The codex program in `rust/` and the Rust crown codecs are integer programs. The earlier Node and Python programs are
  kept in their folders as the originals; some of them use floating point in training or rendering.
- The earlier README, as it stood before this rewrite, is kept in
  [`docs/README-BEFORE-20261115-REWRITE.md`](docs/README-BEFORE-20261115-REWRITE.md).
