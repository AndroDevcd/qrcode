# Fixtures

Whole-symbol fixtures of node-qrcode (https://github.com/soldair/node-qrcode, MIT, see LICENSE.node-qrcode beside them),
carried into the test program with `@embed` by tests/symbols.sharp. Their line ends are LF and must stay so
(.gitattributes keeps git from converting them).

| file | from | what |
|---|---|---|
| `google_h.svg` | test/e2e/svgtag.expected.out | `http://www.google.com` at level H as SVG |
| `google_m.txt` | test/e2e/toString.test.js, `expectedUtf8` | the same text at level M as block characters |
| `google_m.terminal` | test/e2e/terminal.expected.out | the same at level M for a colour terminal (ends with an extra line feed, as the test there adds one) |
| `bytes_l.txt` | test/e2e/toString.test.js, `expectedOutput` | the bytes 1 2 3 4 5 at level L as block characters |
