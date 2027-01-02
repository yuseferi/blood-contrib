# accept

Reads the HTTP headers `Accept`, `Accept-Language` and `Accept-Encoding`, and picks the best of what a server can offer ([RFC 9110, section 12.5](https://www.rfc-editor.org/rfc/rfc9110#section-12.5)).

Maintainer: @danyalyrn

```blood
let wanted = accept.media("text/html, application/json;q=0.9, */*;q=0.1")?
assert accept.best_media(wanted, ["application/json", "text/html"])? == .Some("text/html")

let spoken = accept.languages("de-CH, de;q=0.9, en;q=0.7")?
assert accept.best_language(spoken, ["en", "de"]) == .Some("de")

let codings = accept.encodings("gzip, br;q=0.8")?
assert accept.best_encoding(codings, ["br", "gzip"]) == .Some("gzip")
```

- `media`, `languages` and `encodings` read a header. Broken headers fail with `accept.Error` (`reason` and a zero-based byte `offset`).
- `q` counts in thousandths, from 0 to 1000. 0 means "not this one".
- `best_media`, `best_language` and `best_encoding` return the offer with the highest `q`, or `None`. The first offer wins a tie, so list your favorite first.
- `media_quality`, `language_quality` and `encoding_quality` give the `q` of one offer. The most specific entry decides, even if its `q` is lower.
- A range with parameters only matches offers that have all of them: `text/html;level=1` does not match `text/html`.
- `identity`, which means no coding, is accepted unless the header rules it out.

## Limits

- If the client did not send a header, it accepts anything. Do not call this package then. An empty header has no entries, so `best_media` and `best_language` return `None`.
- `en-GB` in the header does not match an offer `en`. Only the other direction works, as in basic filtering ([RFC 4647, section 3.3.1](https://www.rfc-editor.org/rfc/rfc4647#section-3.3.1)).
- Parameter values are compared exactly, with upper and lower case.
- Every parameter except `q` belongs to the media type, also after `q`.

## How it was tested

Compared with the `acceptparse` module of [WebOb](https://pypi.org/project/WebOb/) 1.8.11 on Python 3.13.7 (seed 20270102), with the entries of each header and the `q` of 5 to 9 offers:

- Of 1,000 generated headers (822 different ones), 833 gave the same result. In 154, WebOb ignores the parameters of a range such as `text/*;level=1`. In 13, it takes the highest `q` of all language ranges that match, and this package that of the longest one.
- Of 1,000 headers with one or two random changes (986 different ones), 932 gave the same result, and 51 differed for the two reasons above. This package also reads 16 that WebOb refuses, because of blanks at the ends, empty parameters or an empty `Accept-Language`. It refuses one that WebOb reads, `*/*-`.

With those two rules changed in the script, only these last 17 differed. The generated headers have no parameters after `q`. There this package follows RFC 9110, which no longer has special ones: it treats them like the parameters before `q` and refuses one without `=`, while WebOb ignores them.

The unit tests cover the table in RFC 9110, broken headers and every cut of a header.
