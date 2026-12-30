# CXOS2Emulator

Run 32-bit x86 OS/2 LX console applications, including images with an MZ stub.

OS/2 1.x applications use the 16-bit NE (New Executable) format. This
emulator does not support them. The loader reports `Expected lx` before
the program starts. Both NE and LX executables can have an MZ stub and
an `.exe` extension.

For a console application with source available, target 32-bit OS/2 LX
with Open Watcom. For example, build and run `hello.c` with

```sh
wcl386 -bt=os2 -l=os2v2 hello.c
CXOS2Emulator hello.exe
```

The 16-bit compiler command `wcl -ml -bt=os2 -l=os2 hello.c` produces
the unsupported NE format.

## Run

```sh
CXOS2Emulator PROGRAM.EXE
```

Use `CXOS2EmulatorTUI` for the terminal interface or `CXOS2EmulatorGUI` for the desktop interface. Use `--workdir` for guest files and `--env NAME=VALUE` for guest environment variables.

## Guest child programs

`DosExecPgm` and `DosStartSession` load LX programs from the guest working
directory and mapped host folders. Child instructions count toward the same
`--max-steps` limit. Each child has its own address space and inherits the
console and environment unless the caller supplies an environment block.
The emulator never invokes a host command shell to start a guest program.

Synchronous calls return the child's exit code. Use `DosWaitChild` for
`EXEC_ASYNCRESULT` or a related session. A session can also report its
termination through a queue. Up to eight child processes can run at once.
Debugger and load-only modes, FAT-image program paths and inheritance of
open file handles are outside this model.

## Guest threads

A process can have up to 32 guest threads. Each has a separate stack, TIB,
CPU state and thread-local values. The scheduler uses priority-weighted time
slices on one virtual CPU. A blocked thread yields to runnable peers. If all
peers are waiting, the next finite timeout advances the virtual clock.

Event, mutex and multiplexed waits use process-local handles. Indefinite
waits inside critical sections or system callbacks are unsupported. When
every thread is blocked indefinitely, the emulator reports the stall.

## Build and package

Initialize the pinned dependencies under `dep/`. The Linux GUI requires GTK 3 development headers.

```sh
git submodule update --init --recursive
cmake -S . -B build -DBUILD_TESTING=OFF
cmake --build build --config Release
```

The maintained layout also works with a sibling `_mylibs/` directory and CXEmulator beside this checkout.

Run `bash packaging/linux.sh` on Linux or `packaging\windows.cmd` on Windows. The archive is written to `release/`.
