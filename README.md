# Comparison of Temporal's polyfills

## Size

|                                              |    minify |     gzip |    brotli |     zstd |
|----------------------------------------------|-----------|----------|-----------|----------|
| no polyfill                                  |   0.00 kB |  0.00 kB |   0.00 kB |  0.00 kB |
| `temporal-polyfill-lite`                     |  50.72 kB | 17.73 kB |  15.70 kB | 18.41 kB |
| `temporal-polyfill`                          |  57.58 kB | 19.31 kB |  17.37 kB | 20.24 kB |
| `temporal-polyfill-lite`<br>(calendars-full) |  61.50 kB | 21.88 kB |  19.29 kB | 22.70 kB |
| `temporal-polyfill` (full)                   |  67.11 kB | 23.15 kB |  20.74 kB | 24.30 kB |
| `@js-temporal/polyfill`                      | 159.71 kB | 45.44 kB |  39.37 kB | 47.28 kB |
| `@formatjs/temporal`                         | 229.63 kB | 71.28 kB |  49.98 kB | 61.63 kB |

note:

* The code is bundled by `vite` v8 with default options (i.e. minified by `oxc-minify`, not `terser`).

See `examples` directory for details.
