# MySnip releases

Installers and the update manifest of [MySnip](https://github.com/AKprog00/mysnip), a fast screenshot tool for Windows. The source code is private; this repository holds binaries only.

**Download:** [latest version](https://github.com/AKprog00/mysnip-releases/releases/latest). No admin rights needed.

The app updates itself: it reads `latest.json` from the latest release and installs the new version only if the file is signed by the release key (ECDSA P-256) and the installer matches the SHA-256 listed in it.