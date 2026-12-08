<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Assets/xecli-wordmark-white.png">
    <img src="Assets/xecli-wordmark-dark.png" alt="XeCLI" width="360">
  </picture>
</p>

<p align="center">
  Connect to your Xbox 360 RGH/JTAG console from Windows: move files, inspect games and memory, run diagnostics.
</p>

<p align="center">
  <a href="https://github.com/xecli/xecli/releases">Download</a> ·
  <a href="https://github.com/xecli/xecli/wiki">Documentation</a> ·
  <a href="SUPPORT.md">Get help</a>
</p>

<p align="center">
  <a href="https://discord.gg/7fyndzCjkk"><img src="Assets/readme/button-discord.svg" width="250" height="40" alt="Join us on Discord"></a>
  <a href="https://www.patreon.com/c/XeCLI"><img src="Assets/readme/button-patreon.svg" width="250" height="40" alt="Support us on Patreon"></a>
  <a href="https://x.com/saveeditors"><img src="Assets/readme/button-x.svg" width="250" height="40" alt="Follow us on X: @saveeditors"></a>
</p>

XeCLI comes as two programs in one download. `rgh.exe` runs from the command line, so every task can go in a script. XeTerminal is the desktop app: it stays connected to your console and shows the same tools in windows, in any of its 19 colour themes.

> [!TIP]
> **Also from XeCLI: Modern Warfare 3 modding on the Xbox 360 (TU24).** [CodXe IW5](https://github.com/xecli/codxe/tree/iw5) (the console plugin), [OpenAssetTools IW5 Xbox 360](https://github.com/xecli/OpenAssetTools/tree/iw5-xenon) (the PC tools), [Bot Warfare SE](https://github.com/xecli/iw5-bot-warfare-xenon/tree/xenonse), the [IW5 Xbox Script Collection](https://github.com/xecli/IW5-Xbox-Script-Collection/tree/xbox-ports), the [Starter Pack](https://github.com/xecli/iw5-xbox-starter-pack) and the [Retro Pack](https://github.com/xecli/retro-pack/tree/xbox) port. All of them are listed on [xecli.github.io](https://xecli.github.io).

## Install

Download XeCLI only from the [Releases](https://github.com/xecli/xecli/releases) page. You don't need to install .NET separately. There are two downloads:

- **Installer** (`XeCLI-2.0.0-win-x64-setup.exe`): installs XeCLI and adds it to the Start menu. During setup you can also add a desktop shortcut and put `rgh` on your `PATH`.
- **Portable ZIP** (`XeCLI-2.0.0-win-x64.zip`): extract it anywhere and run `rgh.exe` or `XeTerminal.exe`. Nothing is installed, and your settings stay in the `UserData` folder next to the programs.

XeCLI isn't code-signed, so Windows may warn about an unknown publisher. To check that your download is genuine, compare its hash with the `.sha256` file next to it on the Releases page:

```powershell
Get-FileHash .\XeCLI-2.0.0-win-x64-setup.exe -Algorithm SHA256
Get-Content .\XeCLI-2.0.0-win-x64-setup.exe.sha256
```

The two values must match. The same works for the ZIP.

## First steps

If you put `rgh` on your `PATH` during setup, open a new terminal first, then run:

```powershell
rgh health
rgh start
rgh status
```

`rgh start` finds your console on the network and remembers it. If it can't find it, connect by address with `rgh connect <console-ip>`. With the portable ZIP, type `.\rgh.exe` instead of `rgh`, or open `.\XeTerminal.exe`.

Every command explains itself with `rgh <command> --help`. The [Beginner Guide](https://github.com/xecli/xecli/wiki/Beginner-Guide) walks you through the rest.

## What you need

- Windows 11, or Windows 10 Enterprise or LTSC (build 14393 or later), 64-bit
- An RGH or JTAG Xbox 360 running an XBDM plugin
- For FTP transfers: a dashboard or DashLaunch with FTP turned on
- For some commands only: JRPC2 on the console, or Ghidra or IDA on your PC

If XBDM works but file transfers don't, run `rgh ftp check`. `rgh health` checks your own setup without needing the console.

## Documentation

The [wiki](https://github.com/xecli/xecli/wiki) has everything:

- [Beginner Guide](https://github.com/xecli/xecli/wiki/Beginner-Guide)
- [Commands](https://github.com/xecli/xecli/wiki/Commands), with examples, and the full [help output](https://github.com/xecli/xecli/wiki/CLI-Help)
- [FTP and file transfer](https://github.com/xecli/xecli/wiki/FTP-and-File-Transfer)
- [Reverse engineering](https://github.com/xecli/xecli/wiki/Reverse-Engineering) with Ghidra and IDA
- [XeLL and XellFetch](https://github.com/xecli/xecli/wiki/XeCLI-XellFetch)
- [FATX drives](https://github.com/xecli/xecli/wiki/FATX-Manager)
- [Troubleshooting](https://github.com/xecli/xecli/wiki/Troubleshooting)

What's new in each version is in [UPDATES.md](UPDATES.md).

## Where your settings live

- Installer: settings in `%APPDATA%\XeCLI`, cache and logs in `%LOCALAPPDATA%\XeCLI`, screenshots in `Pictures\XeCLI\Captures`. Updating keeps them, and uninstalling leaves them, so delete them yourself if you no longer need them.
- Portable ZIP: everything stays in `UserData` next to the programs, so moving the folder moves your settings too.
- To keep everything in one folder of your choice, set `XECLI_HOME` to that folder.

## Help and contributing

- Questions and help: our [Discord](https://discord.gg/7fyndzCjkk), or read [SUPPORT.md](SUPPORT.md) and open an [issue](https://github.com/xecli/xecli/issues).
- Security problems: report them privately as described in [SECURITY.md](SECURITY.md). Never post keys or console files in a public issue.
- Contributions are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).
- If XeCLI saves you time, you can support it on [Patreon](https://www.patreon.com/c/XeCLI).

XeCLI is licensed under the [GNU General Public License v3.0](LICENSE). Bundled components and their licences are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
