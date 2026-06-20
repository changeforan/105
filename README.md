# 105 / 幽灵屋

An archival release of a small legacy Chinese action game project developed over 15 years ago.

The game is a compact LAVA/GVM-era project with a handwritten game loop, level data, menus, save/load support, difficulty settings, lives, collectibles, and a pursuing ghost enemy. The original introduction describes it as an action game similar in spirit to `Tank 2002`, focused on smooth and tense gameplay, with hidden content inspired by Super Mario-style secret blocks.

## Repository Contents

- `105.txt` - readable source code dump for the game.
- `105.lav` - original LAVA project/source artifact.
- `105(打包后的).pac` - packaged build artifact.
- `GVMdata/` - game data, including level files `L1.dat` through `L12.dat` and `sys.dat`.
- `介绍.txt` - original Chinese project introduction and development log.

## Historical Notes

The original `介绍.txt` development log records this rough timeline:

- June 20: BASIC version engine completed.
- July 2: BASIC version completed with 10 levels.
- Mid July: LAVA version started.
- Early August: Engine completed and elements missing from the BASIC version were added.
- August 11: Testing phase started.
- August 13: Initial testing completed.

## Encoding

Some source and text files use legacy Chinese encodings such as GBK/GB2312. If text appears garbled in a modern editor, reopen it with a Simplified Chinese legacy encoding.

For example:

```sh
iconv -f GBK -t UTF-8 介绍.txt
```

## Status

This repository is preserved as a historical snapshot. It is not currently maintained as a modern buildable project.
