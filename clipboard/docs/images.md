# Images

## ClipboardImage

| Member | Type | Meaning |
|---|---|---|
| `width` | `i64` | width in pixels |
| `height` | `i64` | height in pixels |
| `bytes` | `list[u8]` | 4 bytes per pixel (R, G, B, A), rows from top to bottom |
| `empty()` | `bool` | true when `width` or `height` is 0 or less |

## Write and read

This writes a 2x1 image (a red and a green pixel) and reads it back. On Linux, import `clipboard_linux`
instead. Running it replaces your clipboard.

```tigr
import clipboard_win as cb
from tigr_clipboard import ClipboardImage

def main() -> None:
    pixels: list[u8] = [u8(255), u8(0), u8(0), u8(255), u8(0), u8(255), u8(0), u8(255)]
    cb.clipboard_set_image(i64(2), i64(1), pixels)

    image: ClipboardImage = cb.clipboard_get_image()
    if image.empty():
        print("no image could be read")
    else:
        print(str(int(image.width)) + "x" + str(int(image.height)))
        print(len(image.bytes))

main()
```

Always test `empty()` before indexing `bytes`.

`clipboard_set_image` does nothing when `width` or `height` is 0 or less, or when `bytes` holds fewer
than `width * height * 4` values.

## Which images can be read

`clipboard_has_image` only checks that an image of the platform's clipboard format is present.
`clipboard_get_image` can still return an empty image, because it decodes a limited set of encodings:

| Platform | Format on the clipboard | Readable by `clipboard_get_image` |
|---|---|---|
| Windows | `CF_DIB` | uncompressed (`biCompression` = 0), 24 or 32 bits per pixel |
| Linux | `image/png` | 8-bit RGB or RGBA, not interlaced, with uncompressed (stored) deflate blocks and unfiltered rows |

For 24-bit and RGB sources, alpha is 255. For 32-bit sources, the alpha byte is returned as stored.

On Linux this means that the module reads the PNG files it writes itself. A compressed PNG, which is
what image programs normally produce, is returned as an empty image.
