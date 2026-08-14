# TrinityWin 0.3.0

TrinityWin is a standalone Windows interface and managed WSL2 backend for
running Trinity RNA-Seq de novo assembly in its supported Linux environment.

## Download

Download `TrinityWin-v0.3.0-windows-x64.exe`, verify it against
`SHA256SUMS.txt`, and run it on 64-bit Windows 10 21H2 or Windows 11.

The executable contains the Windows launcher, Python/Tk runtime, application
license, and third-party license notices. It does not contain Trinity or
Ubuntu. Backend setup downloads a checksum-pinned Ubuntu 24.04 WSL image and
Trinity 2.15.2 when the user requests installation.

## Key functions

- WSL2 status checks and Administrator-assisted activation
- Isolated managed `TrinityWin` WSL2 distribution
- Trinity backend install, repair, verification, and uninstall
- Current CPU/RAM detection and resource-allocation sliders
- Paired-end and single-end assembly workflow
- Diagnostic details with copy and save controls
- Help, About & Credits, and License tabs
- Themed extraction and three-second startup splash screens

## Attribution and relationship

Windows/WSL2 application contribution: **Rashmiranjan Behera**
(<https://rbehera.in>).

Upstream assembler: [Trinity RNA-Seq](https://github.com/trinityrnaseq/trinityrnaseq/),
release 2.15.2, BSD 3-Clause. TrinityWin is an independent integration; it is
not affiliated with or endorsed by the Trinity RNA-Seq project.

## License

TrinityWin application code and original assets are licensed under the BSD
3-Clause License. See `LICENSE`. Bundled and downloaded components retain their
respective licenses; see `THIRD_PARTY_NOTICES.md` and
`THIRD_PARTY_LICENSES/`.

## Download TrinityWin

The latest Windows release is available from the
[TrinityWin v0.3.0 release page](https://github.com/rayx1/TrinityWin/releases/tag/v0.3.0).

### Quick download

[**Download TrinityWin v0.3.0 for Windows (EXE)**](https://github.com/rayx1/TrinityWin/releases/download/v0.3.0/TrinityWin-v0.3.0-windows-x64.exe)

You can also download the packaged ZIP, source archive, and SHA-256 checksums from
the [GitHub release page](https://github.com/rayx1/TrinityWin/releases/tag/v0.3.0).

> **Requirements:** 64-bit Windows 10/11 with WSL2 support. TrinityWin installs
> and manages Trinity RNA-Seq inside an isolated WSL2 environment.
>
> **Windows security notice:** The current executable is not digitally signed,
> so Microsoft Defender SmartScreen may display a warning on first launch.

TrinityWin is an independent Windows/WSL2 integration developed by
[Rashmiranjan Behera](https://rbehera.in). It is not affiliated with or endorsed
by the upstream [Trinity RNA-Seq](https://github.com/trinityrnaseq/trinityrnaseq/)
project.
