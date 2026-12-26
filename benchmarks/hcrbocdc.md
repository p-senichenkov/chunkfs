# HcrboCDC independent edits

Run `cargo run --release --locked --features chunkers --example hcrbocdc-compare > benchmarks/hcrbocdc.csv`.

Each sample starts with a fresh chunker and the same 16 MiB StdRng file (seed 42).
The second version is an exact copy, a one-byte insertion at offset zero, a
4096-byte deletion starting at the midpoint, or a bitwise inversion of the same
4096 bytes. Each version is passed in one buffer. All three algorithms use
2/8/64 KiB minimum/target/maximum sizes and their default masks.

Time is the median of seven second-version runs, including HcrboCDC index
promotion and SHA-256 verification. Data preparation, initial chunking and
exact byte comparison are outside the timer. Reused byte fraction counts bytes
in chunks present anywhere in the original version, including matches found by
scanning. Reused boundaries count verified jumps including the final chunk.
Scanned bytes count fallback boundary search only. SHA-256 input is counted
separately and can overlap scanned bytes. Empty counters are inapplicable.

On this input HcrboCDC scanned at most 28,339 bytes for boundaries per edit
but still hashed each version in full. Gear and FastCDC both achieved higher
throughput. The baselines only perform chunking, so these timings do not
isolate the speedup from historical jumps within HcrboCDC.
