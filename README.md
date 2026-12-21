# CXOS2Emulator

Run 32-bit x86 OS/2 LX console applications, including images with an MZ stub.

## Run

```sh
CXOS2Emulator PROGRAM.EXE
```

Use `CXOS2EmulatorTUI` for the terminal interface or `CXOS2EmulatorGUI` for the desktop interface. Use `--workdir` for guest files and `--env NAME=VALUE` for guest environment variables.

## Build and package

Initialize the pinned dependencies under `dep/`. The Linux GUI requires GTK 3 development headers.

```sh
git submodule update --init --recursive
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

The maintained layout also works with a sibling `_mylibs/` directory and CXEmulator beside this checkout.

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
