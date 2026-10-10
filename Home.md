# MyLinux Wiki

Welcome to the MyLinux project documentation.

MyLinux is an ARM64-focused operating-system project
with a C-first userspace and a source-oriented development workflow.

## Project goals

- Keep source code readable and organized.
- Prefer C for core utilities and system components.
- Use C++ where it provides a clear benefit.
- Document hardware using DTS and DTSI source files.
- Keep generated binaries out of the source repository.
- Document build and boot requirements before testing hardware.

## Target device

- Device: Samsung Galaxy Tab A 8.0
- Model: SM-T295
- Codename: gto
- Architecture: ARM64
- GPU: Qualcomm Adreno 504

Hardware support is under development. Device-tree entries
must be verified against the matching stock device tree.

## Documentation

- Kernel and Device Tree
- Userspace and Shell
- Build System
- Boot and Hardware
- Troubleshooting
- Development Roadmap

## Project status

MyLinux is a work in progress. A documented source file
does not necessarily mean the corresponding hardware feature
is implemented or functional.
