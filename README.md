# Epic Suite

A desktop workspace for authorized security testing. Plan engagements with their client, authorization and scope, run trusted open-source scan engines inside a sandbox that keeps them in scope, and keep every finding backed by evidence and an audit trail.

[![Latest release](https://img.shields.io/github/v/release/pwn-and-pixel/epic-suite-releases?label=latest&color=2563eb)](https://github.com/pwn-and-pixel/epic-suite-releases/releases/latest)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-lightgrey)

> [!CAUTION]
> Epic Suite is for authorized security testing only. Use it only on systems you own or have written permission to test.

## Download

Get the newest version from the **[latest release](https://github.com/pwn-and-pixel/epic-suite-releases/releases/latest)**.

| Platform | File |
| --- | --- |
| Windows 10 and 11 (64-bit) | `Epic-Suite_<version>_x64-setup.exe` |
| Debian, Ubuntu (64-bit) | `Epic-Suite_<version>_amd64.deb` |
| Fedora, RHEL (64-bit) | `Epic-Suite-<version>-1.x86_64.rpm` |

Installed copies update themselves: Epic Suite checks for new versions, verifies their signature and installs them.

## Install

**Windows.** Run the setup file and choose whether to install for just you or for everyone on the PC. The installer is not code-signed yet, so Windows SmartScreen may show "Windows protected your PC"; choose **More info**, then **Run anyway**.

**Debian and Ubuntu.**

```sh
sudo apt install ./Epic-Suite_<version>_amd64.deb
```

**Fedora and RHEL.**

```sh
sudo dnf install ./Epic-Suite-<version>-1.x86_64.rpm
```

The scan engines (subfinder, httpx, naabu, nuclei and katana from ProjectDiscovery) are not in the installer. Epic Suite downloads each one once, from its publisher, checks it against the publisher's checksums, and lets you install, turn off or remove it in **Settings › Tools**.

## Verify your download

Each release includes `SHA256SUMS.txt`.

```sh
sha256sum -c SHA256SUMS.txt --ignore-missing
```

```powershell
(Get-FileHash .\Epic-Suite_<version>_x64-setup.exe -Algorithm SHA256).Hash
```

Compare the result with the line for your file in `SHA256SUMS.txt`.

## Requirements

- Windows 10 or 11, 64-bit, with Microsoft Edge WebView2 (included in current Windows).
- Linux: 64-bit Debian, Ubuntu, Fedora or RHEL with WebKitGTK 4.1.
- Engine scans currently run on Windows only, where the sandbox uses Windows Firewall to keep engines in scope. On Linux the app installs and updates, and scans are blocked until the Linux sandbox is ready.

## What's new

See the notes on each [release](https://github.com/pwn-and-pixel/epic-suite-releases/releases).

## License

Copyright © 2026 Pwn & Pixel. All rights reserved. Epic Suite is proprietary software. The scan engines it downloads are open-source projects by ProjectDiscovery under their own licenses.
