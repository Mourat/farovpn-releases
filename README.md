# FaroVPN releases

Installers of the [FaroVPN](https://farovpn.com) desktop client for Windows and Linux.
This repository holds releases only, no source code.

**[Download the latest version](https://github.com/Mourat/farovpn-releases/releases/latest)**

| System | File |
|---|---|
| Windows, 64-bit | `FaroVPN-<version>.msi` (installer) |
| Windows, 64-bit, no installation | `FaroVPN-<version>-windows-x86_64.zip` |
| Debian 12+, Ubuntu 22.04+, Linux Mint 21+, 64-bit | `farovpn_<version>_amd64.deb` |
| Fedora, Arch, Manjaro, openSUSE and other Linux, 64-bit | `FaroVPN-<version>-linux-x86_64.tar.gz` |

## Install

**Windows.** Run the `.msi`. The installer is not code-signed yet, so Windows SmartScreen may show a warning:
compare the file with `SHA256SUMS`, then choose "More info" → "Run anyway".

**Debian, Ubuntu, Linux Mint.** In the folder with the downloaded file:

```bash
sudo apt install ./farovpn_<version>_amd64.deb
```

**Fedora, Arch, Manjaro, openSUSE and other distributions.** The archive has its own installer. If a system library is missing, it names it:

```bash
tar -xzf FaroVPN-<version>-linux-x86_64.tar.gz
cd FaroVPN-<version>-linux-x86_64
sudo ./install.sh
```

To uninstall: `sudo ./install.sh --remove`. Alpine and other musl systems, and ARM processors, are not supported.

## Check the download

`SHA256SUMS` in each release lists the checksums.

- Windows (PowerShell): `Get-FileHash FaroVPN-<version>.msi`
- Linux: `sha256sum --ignore-missing -c SHA256SUMS`

Support: support@farovpn.com. FaroVPN is proprietary software; third-party licences are listed in the app.
