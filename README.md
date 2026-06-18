# VulntraceAI Companion downloads

Public macOS, Windows, and Linux installers for the **VulntraceAI Companion** —
the local agent that clones and analyzes repositories on your machine and pairs
with the Workspace. Your code and credentials never leave your device.

- [Latest releases](https://github.com/VulntraceAI/releases/releases)
- [Download page](https://vulntraceai.com/download)
- [VulntraceAI Workspace](https://vulntraceai.com/app)
- [VulntraceAI website](https://vulntraceai.com)

## Install

| Platform | File |
|---|---|
| macOS (Apple Silicon + Intel) | `VulntraceAI.dmg` |
| Windows (x64) | `VulntraceAI-Setup.exe` |
| Linux (x64) | `VulntraceAI-linux-x64.tar.gz` |

These builds aren't signed with Apple/Microsoft certificates yet, so the OS
blocks them on first launch. One step clears it.

**macOS** — open the DMG and **right-click `Install.command` → Open → Open**. It
copies the app to `/Applications`, clears the unsigned-app block, and launches it.
Manual alternative: drag the app to Applications, then

```
xattr -dr com.apple.quarantine "/Applications/VulntraceAI Companion.app"
```

**Windows** — at the "Windows protected your PC" prompt, click **More info → Run
anyway**. Or first, in PowerShell:

```
Unblock-File "$env:USERPROFILE\Downloads\VulntraceAI-Setup.exe"
```

**Linux** —

```
tar -xzf VulntraceAI-linux-x64.tar.gz
chmod +x vulntrace-companion
./vulntrace-companion
```

## Pair

Launch the Companion — a terminal window asks for a pairing code. In the
Workspace (https://vulntraceai.com/app → Local Companion → **Pair a device**),
copy the code and type it in. The Companion pairs through the relay, the
Workspace flips to **online**, and you can scan.

The Companion keeps repository checkouts, raw tool output, and model credentials
on your machine. The source code and research methodology live in a private
repository.

## Verify

```
shasum -a 256 -c SHA256SUMS.txt        # macOS / Linux
```
