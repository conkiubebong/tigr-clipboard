# tigr-clipboard

Clipboard text and RGBA image read/write for Tigr programs.

## Install

```sh
daomai install tigr-clipboard
```

## Import

Choose the import that matches your build target — both expose the same functions:

```python
import clipboard_win    # Windows (daomai build)
import clipboard_linux  # Linux   (daomai build --target linux-x64)
```

Both re-export `ClipboardImage` from `tigr_clipboard`:

```python
from tigr_clipboard import ClipboardImage
```

## Usage

```python
import clipboard_win as cb   # or clipboard_linux

# text
cb.clipboard_set_text("hello from Tigr")
print(cb.clipboard_get_text())   # "hello from Tigr"

# check
print(cb.clipboard_has_text())   # True

# image (RGBA, 1x1 red pixel)
px: list[u8] = [u8(255), u8(0), u8(0), u8(255)]
cb.clipboard_set_image(i64(1), i64(1), px)

img = cb.clipboard_get_image()
print(str(int(img.width)) + "x" + str(int(img.height)))  # 1x1

# clear
cb.clipboard_clear()
print(cb.clipboard_has_text())   # False
```

## API

| Function | Returns | Notes |
|---|---|---|
| `clipboard_get_text()` | `str` | `""` when empty or unavailable |
| `clipboard_set_text(text: str)` | — | |
| `clipboard_has_text()` | `bool` | |
| `clipboard_get_image()` | `ClipboardImage` | `.empty()` when unavailable |
| `clipboard_set_image(width: i64, height: i64, bytes: list[u8])` | — | RGBA input |
| `clipboard_has_image()` | `bool` | |
| `clipboard_clear()` | — | |

`ClipboardImage` fields: `width: i64`, `height: i64`, `bytes: list[u8]` (RGBA, row-major top-to-bottom).

## Platform notes

**Windows** (`clipboard_win`): uses `user32.dll` and `kernel32.dll` directly (CF_UNICODETEXT for text, CF_DIB for images). No external tools required.

**Linux** (`clipboard_linux`): spawns `xclip`, `wl-paste`/`wl-copy`, or `xsel` (tried in that order). Images are exchanged as PNG. Install one of these tools:
- X11: `apt install xclip` or `apt install xsel`
- Wayland: `apt install wl-clipboard`

If no helper is installed, reads return `""` / empty image and writes are no-ops.

## Origin

Reimplementation of [arboard](https://github.com/1Password/arboard) (MIT/Apache-2.0) using the Win32 Clipboard API and spawned clipboard helpers. The upstream license is in `LICENSE-UPSTREAM`.
