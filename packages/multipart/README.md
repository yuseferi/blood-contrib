# multipart

Reads and writes `multipart/form-data` bodies (RFC 7578) with size and part limits.

Maintainer: @PriyanujBora

```sh
blood pkg add github:yuseferi/blood-contrib@v0.3.0 --path packages/multipart
```

```blood
let raw = "--b\r\nContent-Disposition: form-data; name=\"title\"\r\n\r\nhello world\r\n--b--\r\n"
let form = multipart.parse("multipart/form-data; boundary=b", raw)?
let title = form.text("title")? // .Some("hello world")

let parts: Vec<multipart.Part> = [
    multipart.Part {
        name: "note",
        filename: .None,
        content_type: "text/plain",
        headers: [],
        body: std.bytes.of_str("line 1\r\nline 2\r\n"),
    },
]
let encoded = multipart.encode("----test-bound", parts)?
```

All fallible functions fail with `multipart.Error { at: u64, reason: str }`, where `at` is the byte offset where the problem starts.

## Functions

- `default_limits() -> Limits`: conservative defaults (`max_parts: 64`, `max_headers_per_part: 32`, `max_header_bytes: 8192`, `max_part_bytes: 10485760`, `max_total_bytes: 33554432`).
- `boundary_from_content_type(header: str) -> str fails { Error }`: extracts and validates the RFC 2046 `boundary` parameter from a `multipart/form-data` `Content-Type` header.
- `parse(content_type: str, body: [u8]) -> Form fails { Error }`: parses with `default_limits()`.
- `parse_with_limits(content_type: str, body: [u8], limits: Limits) -> Form fails { Error }`: parses with caller-supplied limits.
- `parse_with_boundary(boundary: str, body: [u8], limits: Limits) -> Form fails { Error }`: parses when the boundary string is already known.
- `encode(boundary: str, parts: Vec<Part>) -> Vec<u8> fails { Error }`: encodes parts as canonical RFC 7578 bytes. Rejects control characters (`\r`, `\n`, `\0`) in framing fields and rejects any part body containing a real delimiter (`\r\n--<boundary>` followed by `--`, `[ \t]*\r\n`, or `[ \t]*` at end of body).
- `Part.text() -> str fails { Error }`: decodes a part's body as UTF-8.
- `Part.header(name: str) -> Option<str>`: ASCII case-insensitive lookup on a part's headers.
- `Form.get(name: str) -> Option<Part>`, `Form.get_all(name: str) -> Vec<Part>`, `Form.text(name: str) -> Option<str> fails { Error }`: field lookups preserving wire order.

## The rules it follows

- Media type and disposition type must be `multipart/form-data` and `form-data` (ASCII case-insensitive).
- Boundaries must be 1..=70 bytes of RFC 2046 §5.1.1 `bchars` and must not end with a space. Duplicate `boundary` parameters are rejected.
- Part headers must use `\r\n` line endings, valid HTTP token names, and valid UTF-8. Obsolete folded headers and duplicate `Content-Disposition` headers are rejected.
- If a part omits `Content-Type`, it defaults to `"text/plain"` (RFC 7578 §4.4).
- If RFC 5987 `filename*` is present with `UTF-8''...` percent-encoding, it is decoded and preferred over `filename`. Non-UTF-8 charsets in `filename*` are rejected.
- Optional preamble before the opening delimiter, optional space/tab transport padding after a delimiter, and optional epilogue after the closing `--<boundary>--` are accepted.
- Part bodies keep arbitrary binary bytes (including NUL and invalid UTF-8) untouched. Only the `\r\n` immediately preceding `--<boundary>` is stripped as part of the delimiter.
- All five fields of `Limits` are enforced strictly (`0` allows zero bytes/parts/headers, not unlimited).

## Limits

- Does not handle `multipart/mixed`, nested multiparts, `Content-Transfer-Encoding` decoding (e.g., `base64`/`quoted-printable`), or non-UTF-8 `filename*` charsets.
- Operates on in-memory `[u8]` slices; there is no streaming parser or HTTP server integration.
- Obsolete bare `\n` line endings and folded headers are rejected.
- `encode` rejects part bodies that contain the chosen boundary as a delimiter rather than picking a new boundary automatically.

## How it was tested

- **Python 3.14 `email.parser.BytesParser(policy=email.policy.default)`:** compared via a temporary harness (`examples/tmp-multipart`, deleted before commit) with seed `20261230`:
  - `parse`: 1,500 generated valid forms (including random binary bytes, NULs, quoted boundaries, escaped filenames, preambles/epilogues, and boundary-like decoys inside bodies) — **1,500/1,500** matched ground truth, **0 mismatches**. (67 cases differed from Python only because `email.policy.default` strips leading/trailing spaces on `filename`; 264 cases were skipped by Python with `is_multipart() == False` — e.g. empty 0-part forms `--b--` — and verified against ground truth.)
  - Malformed inputs: 515 cases (15 hand-picked + 500 random byte blobs) — **515/515** rejected with `Error`, no traps.
  - `encode` round-trip into Python `email.parser`: **1,500/1,500** matched (322 cases differed only by Python's filename whitespace stripping or `is_multipart() == False` on 0-part bodies).
- **Unit tests:** `packages/multipart/multipart_tests.blood` covers text and binary uploads, quoted/escaped parameters, `filename*`, preamble/epilogue, decoy boundary sequences, empty forms and bodies, repeated field names, all five `Limits` fields, malformed inputs, and `encode`/`parse` round-trips (including trailing `\r\n--boundary` rejection and decoy acceptance).

Not tested: browser-captured real uploads, very large multi-megabyte bodies, streaming/chunked parsing, or performance.