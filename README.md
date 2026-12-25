# ZX_sharp — ZX Spectrum 48K emulator

A C# / .NET 10 emulator with a shared hardware emulation core and two independent frontends: Windows WPF and browser-based Blazor WebAssembly.

[Live browser demo](https://voffka81.github.io/ZX_sharp/) · [CI workflow](.github/workflows/dotnet-ci.yml) · [Third-party notices](THIRD_PARTY_NOTICES.md)

## Engineering contributions

Developed as an independent personal engineering project, ZX_sharp brings together a custom memory subsystem, screen rendering, sound and keyboard emulation, machine integration and a shared architecture for desktop and browser frontends. The Z80 instruction implementation was substantially reworked in C# while studying existing emulator implementations.

## Architecture

| Component | Responsibility |
| --- | --- |
| [SpectrumPC](SpectrumPC/SpectrumPC) | Z80 CPU, registers, memory bus, I/O ports, display, keyboard, beeper and tape emulation |
| [ZX_WPF](ZX_WPF) | Windows desktop frontend and NAudio audio output |
| [ZX_Blazor](ZX_Blazor) | Client-side WebAssembly frontend with JavaScript canvas rendering |
| [ZXSharp.Tests](Tests/ZXSharp.Tests) | Core regression tests independent of WPF |

The CPU uses memory and I/O interfaces to separate instruction execution from machine peripherals. Both frontends reuse the same emulation core. TAP tape images and Z80 snapshots are supported, subject to ongoing compatibility and timing improvements.

## Getting started

Install the .NET 10 SDK. For the desktop frontend, use Windows.

```sh
dotnet run --project ZX_WPF/ZX_WPF.csproj
```

For the browser frontend:

```sh
dotnet run --project ZX_Blazor/ZX_Blazor.csproj
```

Run core regression tests:

```sh
dotnet test Tests/ZXSharp.Tests/ZXSharp.Tests.csproj -c Release
```

See the [browser instructions](ZX_Blazor/README.md) and [deployment guide](Docs/GITHUB_PAGES.md).

## Current limitations

Browser audio is not implemented. Frame pacing, CPU timing accuracy and file compatibility remain areas for improvement. The project does not claim cycle-perfect emulation.

## Copyright and licensing

The embedded Spectrum firmware is subject to separate copyright and historical redistribution conditions; see [third-party notices](THIRD_PARTY_NOTICES.md). Copyright © Vladimir Koshevarov for original contributions. All rights reserved in those contributions. No general open-source license is granted for the emulator source. Third-party rights and applicable license obligations remain unaffected. See the third-party notices for details of the Z80 implementation's unresolved source provenance. Use only program images you are entitled to use.
