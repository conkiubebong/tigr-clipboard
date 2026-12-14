# Module map

## Capabilities

Distribution `tigr-clipboard` exposes:

| Import name | Platform | Description |
|---|---|---|
| `clipboard_win` | Windows x64 | Clipboard via user32.dll / kernel32.dll |
| `clipboard_linux` | Linux x64 | Clipboard via spawned xclip / wl-paste / xsel |
| `tigr_clipboard` | All | Shared `ClipboardImage` type |
| `clipboard` | All | Re-exports `ClipboardImage`; added to `update.json` imports at the next release |

## Public API

| Capability | Function | clipboard_win | clipboard_linux |
|---|---|---|---|
| Read text | `clipboard_get_text() -> str` | CF_UNICODETEXT | xclip / wl-paste / xsel |
| Write text | `clipboard_set_text(text: str)` | CF_UNICODETEXT | xclip / wl-copy / xsel |
| Check text | `clipboard_has_text() -> bool` | IsClipboardFormatAvailable | probe + read |
| Read image | `clipboard_get_image() -> ClipboardImage` | CF_DIB (BGR(A) → RGBA) | xclip PNG → RGBA |
| Write image | `clipboard_set_image(w, h, bytes)` | CF_DIB (RGBA → BGRA) | RGBA → PNG → xclip |
| Check image | `clipboard_has_image() -> bool` | IsClipboardFormatAvailable(CF_DIB) | probe PNG |
| Clear | `clipboard_clear()` | EmptyClipboard | xclip empty / wl-copy --clear |

## Source ownership

Reimplementation of [arboard](https://github.com/1Password/arboard) (MIT/Apache-2.0).

## Dependencies

- `clipboard_win`: no module dependencies (kernel32.dll, user32.dll via @extern)
- `clipboard_linux`: no module dependencies (libc.so.6 via @extern, spawns xclip/wl-paste)
- `tigr_clipboard`: no imports
- `clipboard`: imports `tigr_clipboard`

## Files

| Path | Contents |
|---|---|
| `clipboard_win.tg` | Windows backend |
| `clipboard_linux.tg` | Linux backend |
| `tigr_clipboard/__init__.tg` | `ClipboardImage` |
| `clipboard/__init__.tg` | Re-export of `ClipboardImage` |
| `clipboard/docs/` | User documentation |
| `tests/` | Windows and Linux tests, run by `tests/run_tests.ps1` |
