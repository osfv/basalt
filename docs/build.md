# Build Basalt on Windows

Use PowerShell in the repository root. The viewer targets Windows 11 x86-64.
The executable contains the renderer, generation code, window loop and PNG codec.
You only need the development tools to build from source.

## Toolchain

- Use [Blood 0.0.22 for Windows x86-64](https://github.com/anomalyco/blood/releases/tag/v0.0.22).
  Keep `bin` and `share` together so the compiler can find its standard library.
- Put LLVM's `clang.exe` and `lld-link.exe` on `PATH`. The tested version is 22.1.8.
- Install the Desktop development with C++ workload in Visual Studio 2022 or
  Build Tools, including MSVC x64 libraries and the Windows SDK. The tested
  versions are MSVC 14.44 and SDK 10.0.26100.0.

[Blood's Windows guide](https://github.com/anomalyco/blood/blob/dev/docs/windows-bootstrap.md)
covers the native LLVM backend. Basalt's sources are Blood. The linker resolves
compiler support routines from `libvcruntime.lib` at build time. The resulting
executable uses the Universal CRT supplied by Windows 11.

If you have the release archive in Downloads, you can use it for this checkout
without changing the machine's environment. Compare the printed SHA-256 with
the release's `SHA256SUMS.txt` before extracting.

```powershell
$zip = "$HOME\Downloads\blood-0.0.22-windows-x86_64.zip"
Get-FileHash -Algorithm SHA256 $zip
```

```powershell
Expand-Archive -LiteralPath $zip -DestinationPath .\.tools\blood
$env:PATH = "$(Resolve-Path .\.tools\blood\bin);$env:PATH"
blood --version
Get-Command clang.exe, lld-link.exe
```

If LLVM is in a custom location, set `$env:BLOOD_CC` to the full path of
`clang.exe` and add its directory to this shell's `PATH`.

## Build and run

```powershell
blood check
blood build --opt 3 -o .\basalt.exe
.\basalt.exe --version
.\basalt.exe
```

The workspace contains the `basalt` library in `engine/` and the `basalt_cli`
executable in `src/`. The root manifest selects `basalt_cli.main`. There are no
fetched packages. `blood pkg lock` should report zero external dependencies.

If the linker cannot replace a running executable, close that viewer or choose
a different output filename. For a CPU without AVX2, set
`$env:BLOOD_CPU = 'x86-64'` before building, as described in the Blood guide.

## Verify the build

```powershell
blood lint
blood test
blood test --release --guard
blood test --release --guard=underflow
.\basalt.exe --quality medium --headless
.\basalt.exe --headless --resolution 3840x2160 --export captures\alpine.png
.\basalt.exe --benchmark --quality high
```

Set `$env:BLOOD_NO_VERDICT_CACHE = '1'` before testing to re-execute all tests.
The native tests include hidden Win32 windows and offscreen GDI surfaces.
The headless commands skip window creation. Use a fresh export path each time.

Blood 0.0.22 reports that formatting is unimplemented for `blood fmt`.
Use four spaces, LF line endings and no trailing whitespace. Keep platform
calls in `src/viewer/`. See the [architecture](architecture.md) for the
renderer's coordinate and ownership conventions.
