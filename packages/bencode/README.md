# bencode

Reads and writes bencode, the format of BitTorrent files ([BEP 3](https://www.bittorrent.org/beps/bep_0003.html)).

Maintainer: @danyalyrn

```blood
let src = "d8:announce19:http://tracker.test4:infod6:lengthi1024e4:name5:a.isoee"
let torrent = bencode.parse(src)?
let .Some(info) = torrent.get("info") else { return }
assert info.get("length") is .Some(.Integer(1024))
assert std.bytes.eq(bencode.write(torrent)?, src)
```

- `parse(bytes) -> Value` reads exactly one value. `write(value) -> Vec<u8>` writes one. Both fail with `bencode.Error` (`reason` and a zero-based byte `offset`, 0 when writing).
- `Value` is `Integer(i64)`, `Bytes(Vec<u8>)`, `List(Vec<Value>)` or `Dict(Vec<Entry>)`. Each `Entry` has a `key` of bytes and a `value`.
- `value.get(key)` returns a copy, or `None` if the key is missing or the value is not a dictionary.
- The reader only accepts what the writer would produce, so writing a value again gives the same bytes. Leading zeros, `-0`, unsorted or duplicate keys and bytes after the value are errors.
- The writer sorts the keys as bytes. Duplicate keys are an error.

## Limits

- Integers must fit `i64`. BEP 3 sets no limit.
- At most 64 nested lists and dictionaries.
- The whole input has to be in memory. There is no streaming.
- It knows nothing about the fields of a torrent file and does not compute info hashes.

## How it was tested

Compared with [bencode.py](https://pypi.org/project/bencode.py/) 4.1.0 on Python 3.13.7 (seed 20270102):

- 1,000 generated documents (639 different ones) gave the same values, and `write` gave the same bytes.
- Of 1,000 documents with one random change (895 different ones, 14 unchanged by chance), 759 were errors and 241 gave the same values. bencode.py is less strict, so an input counted as an error there if it could not read it, if writing it again gave other bytes, or if an integer did not fit `i64`.

The unit tests cover the examples of BEP 3, both ends of `i64`, every cut of a document, and the nesting limit.
