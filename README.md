# rasim

Renders a hard-coded 24×24 pixel sprite to stdout as ANSI SGR escapes. Single C file, libc only.

## How it works

The framebuffer is one byte per cell, packed as bitfields in `pixel` (`main.c:5-15`):

| bits | field        | meaning                                  |
|------|--------------|------------------------------------------|
| 0    | `visibility` | 0 = space, 1 = render                    |
| 1-3  | `color`      | SGR foreground 30..37                    |
| 4    | `background` | 0 = SGR 49 (default), 1 = SGR 43 (yellow)|
| 5-7  | `symbol`     | index into 8-glyph table in `get_symbol` |

`board[24][24]` (`main.c:17`) is a literal 2D byte array in `.rodata` — no allocation, no palette, no decode step; reading the bitfields is the decode. `main` (line 67) walks it row-major and emits one `\033[3%d;4%dm%c\033[0m` per visible cell, one space per hidden cell. No buffering, no ncurses.

The sprite's visible cells all use `symbol = 3` (`'#'`) and `color = 0 or 3` (black or yellow). The other 7 glyphs in `get_symbol` are unused.

## Running

```sh
$ gcc main.c -o rasim
$ ./rasim
```

Needs a terminal that interprets SGR. Pipe through `less -R` to capture.

## API

| Symbol | Location | Purpose |
|---|---|---|
| `pixel` (union) | `main.c:5` | `raw` byte + named bitfields. |
| `board[24][24]` | `main.c:17` | The sprite. Edit bytes to change the image. |
| `get_symbol(c)` | `main.c:45` | 3-bit index → ASCII glyph. Falls back to `'\\'` for values ≥ 8. |
| `get_background(b)` | `main.c:61` | Returns `'3'` or `'9'` for the SGR background digit. |
| `main` | `main.c:67` | Render loop. |

## Constraints

- Bitfield packing is compiler-dependent (assumes LSB-first, GCC/Clang default).
- 8-color SGR only; no 256-color or truecolor.
- Static image, no input, no animation, no diffing, no terminal control beyond SGR codes.
