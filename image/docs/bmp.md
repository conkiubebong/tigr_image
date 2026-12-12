# BMP

Source checkout only, see [Getting started](getting-started.md).

Use `from image.bmp import probe_bmp, decode_bmp, encode_bmp` in a source checkout. The existing v0.1.6 package exposes `png_decoder`.

- `probe_bmp(data)` reads a borrowed BMP header and returns dimensions, stored bit count, compression, decoded channel count and row order in `BmpInfo`. Pixel bytes may be absent.
- `decode_bmp(data, max_pixels=16777216)` returns `BmpImage` with independently owned, tightly packed RGB8 or straight-alpha RGBA8 in top-to-bottom order. It supports 1/4/8-bit palettes, RGB555, 24-bit BGR, 32-bit BGRX, 16/32-bit RGB and alpha masks, RLE4 and RLE8. Color masks scale to 8-bit channels. Explicit alpha masks preserve alpha. The decoder handles Windows and OS/2 1.x core headers. It leaves embedded JPEG/PNG and color profiles outside this interface.
- `encode_bmp(data, width, height, channels, stride, max_pixels=16777216)` borrows a top-to-bottom Gray8, GrayAlpha8, RGB8 or RGBA8 `bytearray`. Stride includes row padding. The returned buffer uses an 8-bit grayscale palette, 24-bit BGR or 32-bit V5 bitfields with explicit alpha. GrayAlpha expands grayscale to RGB. Malformed input and exhausted pixel budgets raise `ValueError`.


See [Microsoft BMP header](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/ns-wingdi-bitmapinfoheader) and [Bitmap compression](https://learn.microsoft.com/en-us/windows/win32/gdi/bitmap-compression).

## Tests

```sh
daomai build tests/bmp_driver.tg --release --strict --path . -o bmp-test
python3 tests/check_bmp.py ./bmp-test --ffmpeg /path/to/ffmpeg
```
