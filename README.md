# ifun

ghidra project for the **Apple M5 (T8142) SecureRom / iBoot-10679.0.0.100.33**

all 1742 functions are named and commented. they're grouped by module three ways: namespaces under `securerom`, the `by module` program tree, and function tags. the structs we recovered are under `/securerom` in the data type manager. the rom is rebased to `0x100000000`, with sram and the mmio ranges mapped.

## opening it

you need ghidra 12.0 or newer (not sure if it will work on older version, didnt test, probably not.)

good places to start are `_start` (`0x100000000`) and `securerom_main` (`0x100000594`). there are `module` bookmarks at the start of each subsystem.

## memory map

| block | range |
|---|---|
| rom | `0x100000000` - `0x10007ffff` |
| sram (low) | `0x1fc000000` - `0x1fc03ffff` |
| .data | `0x1fc040000` - `0x1fc040cff` |
| .bss | `0x1fc040d00` - `0x1fc051f5f` |
| sram (high) | `0x1fc051f60` - `0x1fc07ffff` |
| mmio | `0x380000000`, `0x388000000`, `0x397000000`, `0x39a000000`, `0x3a5000000`, `0x485000000` |

images get loaded at `0x1fc088000`.

## notes

some names are apple's, taken from strings, libder, corecrypto and lzfse. the rest i made up but mostly should be correct. if you find something wrong, open an issue.

### ai use
fable checked structs, everything else was done by hand (blood, sweat and tears included)

## legal

the securerom and everything in it belongs to **Apple Inc**. this project isn't affiliated with or endorsed by Apple, it's published for research and educational purposes. 

*if you're a rights holder and have a problem with it, **please get in touch with me.***

this repository is licensed under the **MIT License**, see `LICENSE`. that doesn't cover apple's code or data.

by anakatt / [pagefault](https://pagefault.au)
