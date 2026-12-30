# stun

Encodes, decodes, and verifies STUN messages (RFC 8489) for IPv4 and IPv6.

Maintainer: @PriyanujBora

```sh
blood pkg add github:yuseferi/blood-contrib@v0.3.0 --path packages/stun
```

```blood
let tid: [u8; 12] = [0x78, 0xad, 0x34, 0x33, 0xc6, 0xad, 0x72, 0xc0, 0x29, 0xda, 0x41, 0x2e]
let req = stun.binding_request(tid)
req.attrs.push(stun.text_attr(stun.ATTR_SOFTWARE, "demo-client"))
let raw = stun.encode(req)?
let signed = stun.append_message_integrity(raw.view_of(), std.bytes.of_str("secret").view_of())?
let wire = stun.append_fingerprint(signed.view_of())?

let msg = stun.decode(wire.view_of())?
assert (stun.verify_message_integrity(wire.view_of(), std.bytes.of_str("secret").view_of())?)
assert (stun.verify_fingerprint(wire.view_of())?)
```

All fallible functions fail with `stun.Error { at: u64, reason: str }`, where `at` is the byte offset where the problem starts.

## Functions

- **Header and framing:** `is_stun(bytes)`, `encode_type(class, method)`, `decode_type(raw)`, `binding_request(transaction_id)`, `encode(msg)`, `decode(bytes)`.
- **Attributes:**
  - `xor_mapped_address_attr(addr, tid)` / `decode_xor_mapped_address(val, tid)` (IPv4 and IPv6)
  - `mapped_address_attr(kind, addr)` / `decode_mapped_address(val)` (also for `ALTERNATE-SERVER`)
  - `text_attr(kind, text)` / `decode_text(val)` (validates UTF-8)
  - `error_code_attr(code, reason)` / `decode_error_code(val)` (classes 3..=6, numbers 0..=99)
  - `unknown_attributes_attr(kinds)` / `decode_unknown_attributes(val)`
  - `Message.find_attr(kind)`, `Message.xor_mapped_address()`, `unknown_comprehension_required(msg, known)`
- **Credentials, integrity, and fingerprint:**
  - `long_term_key_md5(username, realm, password) -> [u8; 16]`
  - `long_term_key_sha256(username, realm, password) -> [u8; 32]`
  - `append_message_integrity(bytes, key)` / `verify_message_integrity(bytes, key)` (HMAC-SHA1, constant-time compare)
  - `append_message_integrity_sha256(bytes, key)` / `verify_message_integrity_sha256(bytes, key)` (HMAC-SHA256, constant-time compare)
  - `append_fingerprint(bytes)` / `verify_fingerprint(bytes)` (IEEE CRC-32 XOR `0x5354554E`)

## The rules it follows

- Enforces the RFC 8489 20-byte header: top two bits zero, magic cookie `0x2112A442`, body length a multiple of 4, and exact frame length match (no truncated or trailing bytes).
- Encodes attributes with zero padding to 4-byte boundaries; decoding accepts any padding byte values (such as RFC 5769's `0x20` space padding).
- `verify_message_integrity`, `verify_message_integrity_sha256`, and `verify_fingerprint` scan the raw wire bytes directly (with the 2-byte header length field patched to the attribute end) so non-zero padding and trailing `FINGERPRINT` attributes verify accurately.
- `verify_fingerprint` requires `FINGERPRINT` to be the final attribute with length 4.
- `unknown_comprehension_required` returns any attribute with `kind < 0x8000` not in `known`.

## Limits

- Message codec only: no UDP socket client, retransmission timers, or DNS/SRV resolution yet.
- No SASLprep or OpaqueString normalization in `long_term_key_md5` / `long_term_key_sha256` — inputs are hashed as given.
- No RFC 3489 backwards-compatibility mode for packets without the magic cookie `0x2112A442`.
- `verify_message_integrity` checks the first `MESSAGE-INTEGRITY` attribute found and does not reject unknown attributes placed after it.

## How it was tested

- **RFC 5769 official test vectors:** all four vectors (§2.1 Sample Request, §2.2 IPv4 Response, §2.3 IPv6 Response, §2.4 Long-Term Auth Request) pass decode, `XOR-MAPPED-ADDRESS`, `MESSAGE-INTEGRITY`, and `FINGERPRINT` verification; §2.4 also re-encodes byte-for-byte identically.
- **Python 3.14 (`struct`, `hmac`, `hashlib`, `zlib.crc32`):** compared via a temporary harness (`examples/tmp-stun`, deleted before commit) with seed `20261230`:
  - `decode` + verify (1,500 generated messages with random classes, methods, attributes, `0x00`/`0x20`/`0xAB` padding, integrity/fingerprint flags, and 20% bit-flip tampering): **1,500/1,500**, **0 mismatches**.
  - Random/malformed frames: **600/600** matched Python accept/reject, no traps.
  - `encode` (including `append_message_integrity`, `append_message_integrity_sha256`, `append_fingerprint`): **1,500/1,500** byte-for-byte identical, **0 mismatches**.
- **Unit tests:** `packages/stun/stun_tests.blood` covers all four RFC 5769 vectors, type encoding/decoding across all four classes, `MESSAGE-INTEGRITY-SHA256`, `MAPPED-ADDRESS`, `ERROR-CODE`, `UNKNOWN-ATTRIBUTES`, `unknown_comprehension_required`, tampered frames, and malformed inputs.

Not tested: live STUN servers, UDP sockets/NAT traversal, ICE/TURN-specific attributes beyond those in RFC 5769, or performance.