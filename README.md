# Comparison of Temporal's polyfills

## Size

|                                              |    minify |     gzip |    brotli |     zstd |
|----------------------------------------------|-----------|----------|-----------|----------|
| no polyfill                                  |   0.00 kB |  0.00 kB |   0.00 kB |  0.00 kB |
| `temporal-polyfill-lite`                     |  50.60 kB | 17.67 kB |  15.67 kB | 18.31 kB |
| `temporal-polyfill`                          |  57.18 kB | 19.13 kB |  17.23 kB | 20.05 kB |
| `temporal-polyfill-lite`<br>(calendars-full) |  61.37 kB | 21.79 kB |  19.24 kB | 22.62 kB |
| `temporal-polyfill` (full)                   |  66.73 kB | 22.93 kB |  20.53 kB | 24.05 kB |
| `@js-temporal/polyfill`                      | 159.58 kB | 45.22 kB |  39.13 kB | 47.04 kB |
| `@formatjs/temporal`                         | 228.58 kB | 70.79 kB |  49.75 kB | 61.39 kB |

note:

* The code is bundled by `vite` v8 with default options (i.e. minified by `oxc-minify`, not `terser`).

See `examples` directory for details.
