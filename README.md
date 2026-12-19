# qrcode

QR codes (ISO/IEC 18004) for [Sharp](https://github.com/AndroDevcd/Sharp): a text becomes a symbol, and the symbol a PNG,
an SVG, text for the terminal, or its module matrix. A port of the core of [node-qrcode](https://github.com/soldair/node-qrcode)
(MIT): the same modules for the same text and settings, proven by its tests. Written entirely in Sharp; the PNG is written by
the standard library's `std.image`.

## Install

```
hone install github.com/androdevcd/qrcode
```

```
import ( qrcode )
```

Needs Sharp 0.8.0 or newer.

## Use

```
import ( std.io, qrcode )

def main() {
    qrcode.of("https://example.org").to_png(new file("code.png"));                 // medium correction, 4 modules margin, 8 px a module
    qrcode.of("https://example.org").size(320).margin(2).correction(correction.high).to_png(new file("big.png"));

    svg := qrcode.of("https://example.org").to_svg();                                // a string
    println(qrcode.of("HELLO WORLD").to_text());                                     // block characters for the terminal

    m := qrcode.of("https://example.org").modules();                                 // the matrix
    println("" + m.size() + " modules a side, top left is dark: " + m.dark(0, 0));  // 25 modules a side, top left is dark: true

    s := qrcode.of("https://example.org").version(7).correction(correction.quartile).mask(3).encode();
    println("version " + s.version + ", mask " + s.mask + ", " + s.segments.size() + " segment(s)");   // version 7, mask 3, 1 segment(s)

    by_hand := qrcode.of { it.alphanumeric("ABCDEFG"); it.text("abcdefg"); it.kanji("晒三"); it.numeric("0123456"); };
    println("by hand: version " + by_hand.encode().version);                         // by hand: version 2
}
```

`to_text()` prints

```
    █▀▀▀▀▀█ ▄▄█ ▀ █▀▀▀▀▀█
    █ ███ █   █ █ █ ███ █
    █ ▀▀▀ █ ▀▄██▀ █ ▀▀▀ █
    ▀▀▀▀▀▀▀ ▀ ▀ ▀ ▀▀▀▀▀▀▀
    ▀▄█▄█ ▀ ▄▀ ▄▀   █  ▀▄
    ...
```

The settings, each returning the `qrcode` so that calls chain:

| | |
|---|---|
| `correction(level)` | `correction.low`, `.medium`, `.quartile` or `.high` (medium) |
| `version(n)` | 1 to 40; without it the smallest that holds the text |
| `mask(n)` | 0 to 7; without it the pattern with the lowest penalty |
| `margin(n)` | light modules around the symbol (4); the terminal forms keep one |
| `scale(n)` | pixels a module in the picture (8) |
| `size(n)` | the picture's width and height in pixels, also written on the SVG; overrides the scale when it holds the symbol |
| `dark(c)`, `light(c)` | the colours, `0xRRGGBBAA` (black and white); an alpha of 0 for `light` leaves the SVG background out |
| `inverted(on)` | `to_text()` for a terminal that shows light text on a dark background |

The outputs: `to_png(file)` and `to_png()` (the bytes), `to_svg()`, `to_text()` (half-block characters, two rows of
modules a line, node-qrcode's `utf8`), `to_terminal()` (ANSI colours, two spaces a module, its `terminal`),
`to_terminal_small()` (ANSI colours and half blocks, its `terminal` with `small`), `to_image()` (a `std.image` picture),
`modules()` (`size()`, `dark(x, y)`), `encode()` (a `qr_symbol`: `version`, `level`, `mask`, `segments`, `modules`).

Raw bytes go in with `qrcode.of_bytes(bytes)`. The segments can be chosen by hand with a block on `of`:
`it.numeric(...)`, `it.alphanumeric(...)`, `it.kanji(...)`, `it.bytes(...)`, `it.text(...)` (the mode chosen for that
piece). A mode that cannot hold its text throws `qrcode_exception`, as does a text that fits no version, or a forced version
that is too small.

## What is encoded

The four modes - numeric (three digits in 10 bits), alphanumeric (two of its 45 characters in 11 bits), byte (UTF-8), and
kanji (JIS X 0208 characters as Shift JIS, 13 bits each; the table of node-qrcode's helper/to-sjis.js, 6,848 characters) -
mixed in one symbol as the shortest bit stream, found the way node-qrcode finds it (a shortest path over the runs of the
text, its mode-switch costs included). Versions 1 to 40 with the smallest that fits; the four correction levels;
Reed-Solomon codewords over GF(256) per block, interleaved; the eight masks scored by the four penalty rules; format and
version information with their BCH codes. The ISO 18004 worked example ("01234567" at 1-M) gives the standard's codewords.

The lower-level classes are there for a program that wants them: `qr_tables` (sizes, capacities, format and version bits),
`qr_segmenter` (mode choice, the raw cut, the optimized segments), `qr_segment`, `qr_bit_buffer`, `qr_galois`,
`qr_polynomial`, `qr_reed_solomon`, `qr_mask` (the patterns and penalties), `qr_encoder` (the steps of the standard),
`qr_matrix`, `qr_render` (the renderers with a `qr_symbol`), `qr_sjis`.

## Tests

```
sharpc -P <this folder> -tests -run
```

78 tests in the groups `qrcode.tables`, `qrcode.coding`, `qrcode.segments`, `qrcode.masks`, `qrcode.symbols` and
`qrcode.rendering`: node-qrcode's vectors (`test/unit/core/*.test.js`: the capacity of every version and level in every
mode, the alignment coordinates of every version, format and version information, the Galois field, generator
polynomials, the bits each mode writes, the eight mask patterns and the penalty matrices, the segment vectors) as named
rows, its whole-symbol fixtures (`test/e2e`: `http://www.google.com` at H as SVG, at M as text and for the terminal, the
bytes 1 2 3 4 5 at L) compared byte for byte, and the ISO example.

## What is not here

- **A decoder.** Nothing reads a QR code; the tests compare module matrices with carried fixtures instead of a round trip.
- **node-qrcode's "kanji off" mode.** node-qrcode treats kanji as bytes unless a Shift JIS function is given; here kanji
  mode is always on (the table is built in), so a text of Japanese characters becomes a kanji segment, as node-qrcode does
  with its helper. Its tests of the off state (`Segments.fromString('乂ЁЖ')` as bytes) are not ported.
- **python-qrcode's mask choice.** Its penalty arithmetic differs in details from node-qrcode's (rules N3 and N4), so for
  some texts it picks another mask ("hello" at H: python 6, node-qrcode and this package 0). Both are valid symbols. The
  port follows node-qrcode; python-qrcode's `optimize` parameter and `print_ascii` style are not there.
- **Micro QR, structured append, ECI, FNC1.** Not in node-qrcode either.
- **Odd margins in `to_text()`** give `margin / 2` empty lines (node-qrcode fails on them).
- **Colour in `to_terminal()`** is fixed black on white, and its margin one module, as in node-qrcode.
- **PNG without the VM's native library.** `to_png` goes through `std.image`, whose encoder is native; `to_image()`,
  `to_svg()`, the text forms and `modules()` need nothing.
- **Renderers to a canvas or a data URL**, and node-qrcode's callbacks and promises: a Sharp program calls and gets a value.

## License

Apache 2.0, see LICENSE. The port carries node-qrcode's notice (NOTICE): the MIT License, Copyright (c) 2012 Ryan Day,
whose core descends from QRCode for JavaScript, Copyright (c) 2009 Kazuhiko Arase. python-qrcode (BSD, Copyright (c) 2011
Lincoln Loop) was a reference; its notice is in NOTICE too. "QR Code" is a registered trademark of DENSO WAVE INCORPORATED.
