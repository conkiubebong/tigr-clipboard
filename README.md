# tigr-clipboard

Clipboard text and RGBA image read/write for Tigr. Uses user32.dll / kernel32.dll on Windows x64 and xclip / wl-clipboard on Linux x64. Native builds only (`daomai build`).

## Install

```
daomai install tigr-clipboard
```

## Quick start

```tigr
import clipboard_win   # Windows — use clipboard_linux on Linux

clipboard_win.clipboard_set_text("hello from Tigr")
text: str = clipboard_win.clipboard_get_text()
print(text)   # "hello from Tigr"

if clipboard_win.clipboard_has_text():
    clipboard_win.clipboard_clear()
```

## API

Both `clipboard_win` (Windows x64) and `clipboard_linux` (Linux x64) expose the same functions.

### `clipboard_get_text() -> str`
Return the clipboard text, or `""` when the clipboard holds no text.

### `clipboard_set_text(text: str)`
Write a string to the clipboard.

### `clipboard_has_text() -> bool`
Return `True` when the clipboard contains text.

### `clipboard_get_image() -> ClipboardImage`
Return the clipboard image as a `ClipboardImage`. Check `result.empty()` when no image is available.

### `clipboard_set_image(width: i64, height: i64, bytes: list[u8])`
Write an RGBA image (row-major, 4 bytes per pixel) to the clipboard.

### `clipboard_has_image() -> bool`
Return `True` when the clipboard contains a bitmap image.

### `clipboard_clear()`
Empty the clipboard.

### `ClipboardImage`
Returned by `clipboard_get_image`. Fields: `width: i64`, `height: i64`, `bytes: list[u8]` (flat RGBA, row-major). Both `width` and `height` are 0 when no image is available. Use `empty() -> bool` to check.

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ✅ |
| Android ARM64 | ❌ |

## License
MIT or Apache-2.0 — see LICENSE files.
