# TrinityWin 0.3.1

Fixes backend setup on Windows after a successful Ubuntu import.

- Streams the setup script to Bash using UTF-8 with Linux line endings, fixing
  the `pipefail: invalid option name` error.
- Builds bamsifter against Ubuntu's packaged HTSlib. This avoids the failure
  caused by missing build files in the vendored HTSlib source bundle.
- Pairs the Ubuntu checksum with a dated image URL, handles localized WSL
  distribution states, and verifies setup before marking the backend ready.
- Improves recovery after an interrupted package install and checks cancellation
  during image downloads. Dependency version checks keep their full output.

If v0.3.0 hit the Bash error, replace the executable and choose **Install /
repair Trinity backend** to reuse your imported WSL2 distribution. If setup
still fails, share the activity log and Diagnostic details from the app.

## Highlights

- Standalone one-file Windows launcher with branded extraction splash
- Three-second themed startup splash crediting Rashmiranjan Behera and
  <https://rbehera.in>
- WSL status inspection and WSL2 activation workflow
- Managed Trinity 2.15.2 backend installation, repair, verification, and
  uninstall
- Live CPU and RAM detection with bounded allocation sliders
- Help, About & Credits, and License tabs
- BSD-3-Clause application licensing and embedded third-party notices
- Expanded Diagnostic details with summary, raw WSL output, detected errors,
  clipboard copy, text-file save, and command-line JSON diagnostics

## Important

TrinityWin downloads Trinity and Ubuntu only when backend installation is
requested. It does not redistribute the Trinity source or Ubuntu root
filesystem in the Windows executable.

TrinityWin is an independent Windows/WSL2 integration by Rashmiranjan Behera.
It is not an official Trinity RNA-Seq release and is not affiliated with or
endorsed by the Trinity authors.
