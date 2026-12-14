# Text

The examples import `clipboard_win`. On Linux, import `clipboard_linux` instead; the function names are
the same. Running them changes your clipboard.

## Write and read

```tigr
import clipboard_win as cb

def main() -> None:
    cb.clipboard_set_text("café")
    if cb.clipboard_has_text():
        print(cb.clipboard_get_text())
    else:
        print("no text on the clipboard")

main()
```

`clipboard_get_text` returns `""` when the clipboard holds no text or cannot be read.

## Clear

`clipboard_clear` empties the clipboard, images included.

```tigr
import clipboard_win as cb

def main() -> None:
    cb.clipboard_set_text("temporary")
    cb.clipboard_clear()
    print(cb.clipboard_has_text())

main()
```

On Linux the result depends on the helper tool and the desktop; see
[Linux](platforms/linux.md#clearing).

See also: [Windows: busy clipboard](platforms/windows.md#busy-clipboard).
