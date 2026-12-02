# TrinityWin third-party notices

TrinityWin is an independent Windows/WSL2 integration developed by
Rashmiranjan Behera (<https://rbehera.in>). It is not an official Trinity
RNA-Seq release and is not affiliated with or endorsed by the Trinity RNA-Seq
authors.

## Trinity RNA-Seq

- Project: Trinity RNA-Seq de novo transcriptome assembly
- Repository: <https://github.com/trinityrnaseq/trinityrnaseq/>
- Target release: 2.15.2
- License: BSD 3-Clause

TrinityWin does not embed or redistribute Trinity in its Windows executable.
It downloads the upstream source release at backend-installation time and runs
it inside the managed WSL2 environment. Trinity's assembly algorithms,
scientific implementation, source code, and documentation remain the work of
the Trinity authors and contributors and retain their upstream license.

## Python

- Project: Python
- Website: <https://www.python.org/>
- Runtime used for the Windows build: Python 3.11
- License: Python Software Foundation License Version 2 and the historical
  license agreements included in Python's license stack
- Full text: `THIRD_PARTY_LICENSES/PYTHON-LICENSE.txt`

The one-file Windows executable contains portions of the Python runtime and
standard library.

## Tcl/Tk

- Project: Tcl/Tk
- Website: <https://www.tcl-lang.org/>
- License: BSD-style Tcl/Tk license
- Full text: `THIRD_PARTY_LICENSES/TCL-TK-LICENSE.txt`

Tcl/Tk is included by the Python/Tkinter graphical interface and by the
extraction/startup splash implementation.

## PyInstaller

- Project: PyInstaller
- Repository: <https://github.com/pyinstaller/pyinstaller>
- Build version: 6.11.1
- License: GPL-2.0-or-later with the PyInstaller Bootloader Exception; selected
  runtime hooks are Apache-2.0
- Full text: `THIRD_PARTY_LICENSES/PYINSTALLER-COPYING.txt`

The PyInstaller Bootloader Exception permits executable bundles generated from
application source code to be distributed under the application's chosen
license, subject to the licenses of bundled dependencies.

## Downloaded backend components

The managed Ubuntu environment and packages downloaded during backend setup
retain their individual upstream licenses and notices. Ubuntu WSL images are
available from <https://cloud-images.ubuntu.com/wsl/releases/noble/20240423/>.

This notice is informational and does not replace or modify any third-party
license.
