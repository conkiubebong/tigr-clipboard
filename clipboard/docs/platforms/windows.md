# Windows

Import `clipboard_win`. It calls `user32.dll` and `kernel32.dll` directly, so no other module or
program is needed. Text uses `CF_UNICODETEXT`; images use `CF_DIB`.

```sh
daomai build main.tg -o main.exe
```

The program needs a session that has a clipboard, such as an interactive logon.

## Busy clipboard

Only one program can hold the Windows clipboard open at a time. `clipboard_win` tries to open it once
and does not retry. While another program has it open:

- `clipboard_get_text` returns `""` and `clipboard_get_image` returns an empty image;
- `clipboard_set_text`, `clipboard_set_image` and `clipboard_clear` do nothing.

When a write matters, check it and try again:

```tigr
import time
import clipboard_win as cb

def set_text_checked(text: str) -> bool:
    for attempt in range(10):
        cb.clipboard_set_text(text)
        if cb.clipboard_get_text() == text:
            return True
        time.sleep(0.05)
    return False

def main() -> None:
    print(set_text_checked("important"))

main()
```
