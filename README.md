# PSX

A work-in-progress Sony PlayStation (PSX) emulator written in C++20 with an OpenGL 4.1 renderer. It emulates the MIPS R3000A CPU, memory bus, DMA and GPU, and boots the PlayStation BIOS. Dear ImGui provides a small debug overlay.

> **Status:** early stage. The emulator boots the BIOS and implements a subset of the hardware. Unhandled hardware accesses print a message, and some of them abort. There is no CD-ROM, sound or controller support yet, so it can't run games.

## What's implemented

| Component | Source | Notes |
| --- | --- | --- |
| CPU (MIPS R3000A) | `src/cpu.cc`, `src/cpu.h`, `src/instruction.h` | Instruction decoding and execution |
| Memory bus | `src/interconnect.cc`, `src/map.h` | Address map for BIOS, RAM, DMA, GPU, SPU and timers, with cache control |
| BIOS | `src/bios.cc` | Loads a 512 KB BIOS image |
| RAM | `src/ram.cc` | 2 MB main memory |
| DMA | `src/dma.cc`, `src/channel.cc` | Block and linked-list transfers to the GPU |
| GPU | `src/gpu.cc`, `src/commandbuffer.cc` | GP0/GP1 command handling: monochrome and shaded polygons, image load/store, draw mode and area settings |
| Renderer | `src/renderer.cc`, `src/gl_buffer.cc`, `*.glsl` | OpenGL renderer for the GPU's primitives, with an ImGui debug menu (renderer info, FPS, frame time) |
| Disassembler | `src/r3000d.c` | MIPS R3000A disassembler by [Allkern](https://github.com/allkern) (MIT) |
| CD-ROM | `src/cdrom.cc` | Empty placeholder |

`guide.PDF` in the repo root is a reference document for the hardware.

## Requirements

- CMake 3.10 or newer
- A C++20 compiler (Clang or GCC) and a C compiler
- OpenGL 4.1 core profile
- [GLM](https://github.com/g-truc/glm)
- [FreeType](https://freetype.org/)
- A PlayStation BIOS image (see below)

GLFW 3.4 is downloaded and built automatically by CMake (this needs network access on the first configure). Dear ImGui and GLAD are bundled in the repo.

```sh
# macOS
brew install cmake glm freetype

# Debian / Ubuntu
sudo apt install cmake libglm-dev libfreetype-dev xorg-dev
```

The project was developed on macOS. Other platforms are untested.

## BIOS

The emulator loads a `SCPH1001.BIN` BIOS image (the 512 KB North American SCPH-1001 BIOS) from its working directory. The BIOS is copyrighted Sony firmware, so you should supply your own dump from a console you own. The build copies `src/SCPH1001.BIN` into the output folder, so place your dump there under that name before building.

## Build and run

```sh
git clone https://github.com/86hrs/PSX.git
cd PSX
mkdir -p build

make all     # configure, build, and run
```

Or step by step:

```sh
mkdir -p build && cd build
cmake ..
cmake --build . --parallel
cd bin && ./main
```

Run the binary from `build/bin/`, because the BIOS and shaders are loaded by relative path.

| Make target | Description |
| --- | --- |
| `make build_all` | Configure and build |
| `make b` | Rebuild only |
| `make r` | Run `build/bin/main` |
| `make all` | `build_all` then `r` |
| `make clean` | Remove and recreate `build/` |

The build uses `-O3 -ffast-math -march=native -flto`, so the binary is tuned for the machine it was built on.

### Platform note

`CMakeLists.txt` adds a hardcoded Homebrew GLM include path (`/opt/homebrew/Cellar/glm/1.0.3/include/`). On other systems, or other GLM versions, change it to your GLM include directory or remove it if GLM is already on your include path.

## Project layout

```
src/
  main.cc              entry point: wires up BIOS, RAM, DMA, GPU, bus and CPU
  cpu.cc/.h            R3000A CPU
  instruction.h        instruction decoding helpers
  interconnect.cc/.h   memory bus and address dispatch
  map.h                memory map
  bios.cc/.h           BIOS loading
  ram.cc/.h            main memory
  dma.cc/.h            DMA controller
  channel.cc/.h        DMA channels
  gpu.cc/.h            GPU command processing
  commandbuffer.*      vertex/command buffer for the renderer
  renderer.cc/.h       window, OpenGL drawing, ImGui overlay
  gl_buffer.*, shader.*  OpenGL helpers
  r3000d.c/.h          disassembler
  cdrom.*              CD-ROM (not implemented)
  *.glsl               vertex and fragment shaders
imgui/                 Dear ImGui (bundled)
guide.PDF              hardware reference
```
