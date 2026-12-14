# tigr-clipboard

Read and write clipboard text and RGBA images from Tigr programs on Windows and Linux.

## Install

```sh
daomai install tigr-clipboard
```

## Example

Windows (on Linux, import `clipboard_linux` instead):

```tigr
import clipboard_win as cb

def main() -> None:
    cb.clipboard_set_text("hello from Tigr")
    print(cb.clipboard_get_text())

main()
```

```sh
daomai build main.tg -o main.exe
```

The program replaces whatever is on your clipboard.

## Imports

| Import | Contents | Documentation |
|---|---|---|
| `clipboard_win` | The clipboard functions for Windows x64 | [Windows](clipboard/docs/platforms/windows.md) |
| `clipboard_linux` | The same functions for Linux x64, through `xclip`, `wl-clipboard` or `xsel` | [Linux](clipboard/docs/platforms/linux.md) |
| `tigr_clipboard` | The `ClipboardImage` type | [Images](clipboard/docs/images.md) |
| `clipboard` | Re-exports `ClipboardImage`; not part of the v0.1.0 release | [Images](clipboard/docs/images.md) |

Start with the [documentation index](clipboard/docs/README.md).

## Origin

Reimplementation of [arboard](https://github.com/1Password/arboard) (MIT or Apache-2.0). License texts:
[MIT](clipboard/LICENSE-MIT), [Apache-2.0](clipboard/LICENSE-APACHE).
