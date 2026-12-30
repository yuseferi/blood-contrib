# ulid

Encodes, decodes, compares, and monotonically increments 128-bit ULIDs using Crockford Base32.

Maintainer: @PriyanujBora

```sh
blood pkg add github:yuseferi/blood-contrib@v0.3.0 --path packages/ulid
```

```blood
let u = ulid.from_parts(1_700_000_000_000, 0x1234, 0x5678_9ABC_DEF0_1234)?
let text = u.encode()
let round = ulid.parse(text)?
assert round == u

let next = u.next_monotonic(1_700_000_000_000, 0, 0)?
assert ulid.Ulid.compare(u, next) == .Less
```

Fallible functions fail with `ulid.Error { at: u64, reason: str }`.

## Functions

- `MAX_TIMESTAMP`: `0x0000_FFFF_FFFF_FFFF` (maximum 48-bit Unix millisecond timestamp).
- `nil() -> Ulid`: all-zero ULID (`00000000000000000000000000`).
- `from_parts(timestamp_ms: u64, rand_hi: u16, rand_lo: u64) -> Ulid fails { Error }`: fails if `timestamp_ms > MAX_TIMESTAMP`.
- `from_bytes(bytes: [u8; 16]) -> Ulid` / `Ulid.to_bytes() -> [u8; 16]`: big-endian 16-byte conversion.
- `Ulid.timestamp_ms() -> u64`, `Ulid.random_hi() -> u16`, `Ulid.random_lo() -> u64`: field accessors.
- `Ulid.encode() -> str`: canonical 26-character uppercase Crockford Base32 string.
- `parse(s: str) -> Ulid fails { Error }`: case-insensitive Crockford Base32 parser (`I`/`L` -> `1`, `O` -> `0`). Rejects wrong lengths, `U`, hyphens, non-ASCII bytes, and values overflowing 128 bits (first char > `'7'`).
- `Ulid.compare(a: Ulid, b: Ulid) -> std.Ordering`: chronological order (matching lexicographic order of `encode()`).
- `Ulid.next_monotonic(prev: Ulid, now_ms: u64, rand_hi: u16, rand_lo: u64) -> Ulid fails { Error }`: returns fresh parts if `now_ms > prev.timestamp_ms()`, otherwise increments the 80-bit random component by 1 (failing with `Error` on 80-bit overflow).

## Limits

- Pure codec and monotonic helper (`caps: []`): does not read the system clock or OS random source. Callers pass `now_ms`, `rand_hi`, and `rand_lo`.
- Does not generate UUID strings or convert to/from `std.Uuid` automatically (though `to_bytes()` / `from_bytes()` provide the exact 16-byte representation).

## How it was tested

- **Python 3.14 reference implementation:** compared via a temporary harness (`examples/tmp-ulid`, deleted before commit) with seed `20261230`:
  - `encode`: **2,002** values (including all-zero, all-`0xFF`, and 2,000 random 128-bit values) — **0 mismatches**.
  - `parse`: **1,514** strings (including spec boundaries, lowercase, `I`/`i`/`L`/`l`/`O`/`o` variants, `U`, `-`, non-ASCII, wrong lengths, and overflow; 783 accepted, 731 rejected) — **0 mismatches**.
- **Unit tests:** `packages/ulid/ulid_tests.blood` covers nil/max/overflow vectors, Crockford normalization, byte round-trips, ordering, monotonic increment/carry/clock rollback/80-bit overflow, and malformed inputs.

Not tested: integration with OS clock/CSPRNG sources or performance benchmarks.