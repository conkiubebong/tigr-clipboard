# Linux

Import `clipboard_linux` and build for Linux x64:

```sh
daomai build main.tg -o main --target linux-x64
```

```tigr
import clipboard_linux as cb

def main() -> None:
    cb.clipboard_set_text("hello from Linux")
    print(cb.clipboard_get_text())

main()
```

## Helper tools

The module starts an external program for each operation and finds it with `which`. Install one of them:

```sh
apt install xclip          # X11
apt install wl-clipboard   # Wayland
apt install xsel           # X11, text only
```

When several are installed, the first one in this order is used:

| Operation | Tools, in order |
|---|---|
| Read text | `xclip`, `wl-paste`, `xsel` |
| Write text, clear | `xclip`, `wl-copy`, `xsel` |
| Read image | `xclip`, `wl-paste` |
| Write image | `xclip`, `wl-copy` |

With only `xsel`, the image functions do nothing and `clipboard_has_image` returns `False`. With no
tool at all, reads return `""` or an empty image and writes do nothing; no message is printed.

## Clearing

`clipboard_clear` runs `wl-copy --clear` or `xsel --clipboard --clear`, or writes empty text with
`xclip`. Under WSLg, the text was still readable after clearing with `xsel` or `wl-clipboard`; clearing
with `xclip` worked. These two tools have not been checked on a Linux desktop outside WSL.

## Images

Only PNG files with uncompressed data can be read. See
[which images can be read](../images.md#which-images-can-be-read).
