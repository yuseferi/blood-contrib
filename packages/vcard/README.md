# vcard

Reads and writes UTF-8 vCard 4.0 contact cards ([RFC 6350](https://www.rfc-editor.org/rfc/rfc6350)). Works in memory with no dependencies.

Maintainer: @Slavov88

```blood
let src = "BEGIN:VCARD\r\nVERSION:4.0\r\nFN:Test\\, Kai\r\nitem1.EMAIL;TYPE=home:kai@example.org\r\nEND:VCARD\r\n"
let card = vcard.parse(src)?
assert (card.properties[0].text()?) == "Test, Kai"
assert card.properties[1].group == "item1"
assert card.properties[1].parameter("type") == .Some("home")
card.properties[0].value = vcard.escape("Kai, Jr.")
let wire = vcard.write(card)?
assert wire.contains("FN:Kai\\, Jr.\r\n")
```

`parse(bytes)` reads one card from a string or byte slice. `parse_all(bytes)` reads one or more adjacent cards. Both remove folds before checking UTF-8 and accept CRLF or LF, a leading BOM and a missing final newline. `write(card)` emits one card with CRLF endings and folds at or before 75 bytes without splitting a character.

- `card.properties` keeps groups, repeats and unknown properties in order. `card.get(name)` returns a copy of the first match across groups. Edit the list directly. Property and parameter names become uppercase; group spelling is preserved.
- `property.parameter(name)` returns the first matching value. Both lookups ignore ASCII case. Use `property.params` for all names and their `values`. Quoting can change on output.
- `property.value` holds the unfolded wire value, including any escapes. Keep it as-is for URIs. Use `property.text()` and `vcard.escape(text)` for a single text item. For `N` or `ADR`, `property.components()` returns the five or seven fields as lists of text items, with `[""]` for an empty field. `vcard.join_components(fields)` escapes the items and inserts the separators.

## Limits

Requires `VERSION:4.0` immediately after `BEGIN:VCARD` and at least one `FN`. Checks the structure, `TYPE` tokens, text escapes in `FN`, `EMAIL` and `NOTE`, and the fields of `N` and `ADR`. Other property values stay opaque. No checks for every property's cardinality, allowed parameters or URI syntax. No older format conversion or attachment handling. Errors carry a `reason` and the first physical `line` of the content line (1-based, 0 outside the parser).

## How it was tested

- Python 3.12 and `vobject` 0.9.13: 1,000 synthetic cards (seed 635031). All matched on `FN`, `N`, `ADR`, two grouped emails, `TEL`, `NOTE` and an extension, including parameters. Blood read the generated and Python-serialized cards; Python read Blood's output. Blood kept all 8,000 generated properties in order.
- Separate example: `vobject` kept `TYPE="work,voice"` as one value and `^n` literally in a parameter. Blood reads two `TYPE` tokens as in RFC 6350 §8, writes `TYPE=work,voice`, and decodes `^n` as a newline per [RFC 6868](https://www.rfc-editor.org/rfc/rfc6868#section-3).
- Blood rejected 20 invalid or unsupported inputs. In 1,000 byte mutations, 717 returned errors and 283 round-tripped without a trap. Large files and contact applications were not tested.
