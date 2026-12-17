# Notes

## Toolchain

- Compiler: `aarch64-linux-gnu-gcc` 13.3.0 (Ubuntu 13.3.0-6ubuntu2~24.04.2)
- Linker: GNU ld 2.42
- Host: Ubuntu 24.04, GNU Make 4.3

## Build

```sh
export CROSS_COMPILE=aarch64-linux-gnu-
make clean
make
```

`aarch64-linux-gnu-` is also the default prefix. For the Bootlin toolchain,
export `aarch64-linux-` instead.

## Runtime loader choice

I used a runtime search path based on `$ORIGIN`, set when linking `hello`:

```make
-Wl,-rpath,'$$ORIGIN'
```

`-L. -lmessage` only helps the linker find the library at build time. At
runtime, the loader does not search the current directory by default. It expands
`$ORIGIN` to the directory containing `hello`, so the program works from any
location as long as `libmessage.so` is beside it. No host path is stored.

I chose this over `LD_LIBRARY_PATH` because that would have to be set every time
the program is run.

To check it:

```sh
aarch64-linux-gnu-readelf -d hello | grep -E 'NEEDED|RUNPATH'
```

This should show `NEEDED` `[libmessage.so]` and `RUNPATH` `[$ORIGIN]`.

## Problems solved

- **The library would not be found at runtime.** `hello` listed `libmessage.so`
  as `NEEDED` but had no search path. Adding `$ORIGIN` fixed this. It is written
  as `'$$ORIGIN'` so that neither Make nor the shell expands it.
- **Changing `message.h` did not trigger a rebuild.** I added the header as a
  prerequisite of both `main.o` and `message.o`.

The ARM64 binary has not been run on hardware.
