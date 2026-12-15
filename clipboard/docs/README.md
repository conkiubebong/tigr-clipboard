# tigr_clipboard documentation

| Page | Read it to |
|---|---|
| [Text](text.md) | read, write and clear clipboard text |
| [Images](images.md) | read and write RGBA images |
| [Windows](platforms/windows.md) | build on Windows and handle a busy clipboard |
| [Linux](platforms/linux.md) | install a helper tool and know its limits |

## Choosing the import

There is one file per operating system. Both define the same functions:

| Build target | Import | Build command |
|---|---|---|
| Windows x64 | `clipboard_win` | `daomai build main.tg -o main.exe` |
| Linux x64 | `clipboard_linux` | `daomai build main.tg -o main --target linux-x64` |

The image type, `ClipboardImage`, is imported from `tigr_clipboard`. The `clipboard` package re-exports
it and nothing else; it is not part of the v0.1.0 release.

## Functions

| Function | Returns | Page |
|---|---|---|
| `clipboard_has_text()` | `bool` | [Text](text.md) |
| `clipboard_get_text()` | `str`, `""` when there is none | [Text](text.md) |
| `clipboard_set_text(text: str)` | nothing | [Text](text.md) |
| `clipboard_clear()` | nothing | [Text](text.md) |
| `clipboard_has_image()` | `bool` | [Images](images.md) |
| `clipboard_get_image()` | `ClipboardImage` | [Images](images.md) |
| `clipboard_set_image(width: i64, height: i64, bytes: list[u8])` | nothing | [Images](images.md) |

No function reports an error. A write that fails does nothing, and a read that fails returns an empty
value. If you need to know that a write worked, read the value back.
