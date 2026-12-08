[![Support XeCLI on Patreon](../Assets/readme/button-patreon.svg)](https://www.patreon.com/c/XeCLI)

# XeCLI-XellFetch

XeCLI-XellFetch holds the XeLL payload and helper files that XeCLI uses when it reads the NAND and keyvault of a
console through XeLL.

It includes:

- the custom `xell.bin` payload that shows `Waiting for XeCLI connection`
- the `XellLaunch` helper XEX used to chain-load the payload from a running dashboard
- the `QuickBoot` content assets used to build a dashboard shortcut package

The name says what it is for: it gives XeCLI the payload and helper files it needs to fetch NAND and keyvault data
from XeLL over the network.

Main XeCLI repo: [https://github.com/xecli/xecli](https://github.com/xecli/xecli)
Standalone repo: [https://github.com/xecli/XeCLI-XellFetch](https://github.com/xecli/XeCLI-XellFetch)

## Layout

```text
payload/
  xell.bin
launch/
  XellLaunch/
    default.xex
    upstream-readme.txt
  QuickBoot/
    default.xex
    config-launcher.ini.example
    config-flash.ini.example
tools/
  build-quickboot.ps1
source/
  README.md
  BUILDING.md
  COMPONENT-NOTICES.md
  GCC-RUNTIME-LIBRARY-EXCEPTION.txt
  LICENSE.GPL-2.0.txt
  NEWLIB-NOTICES.txt
  SOURCE-MANIFEST.json
  build.sh
  build-metadata/
  dependencies/
  xell/
SHA256SUMS.txt
```

The main XeCLI repository carries the GPLv3 X360 package builder and its complete corresponding source under `third_party/X360`.

## Direct helper launch

1. Copy `launch/XellLaunch/default.xex` and `payload/xell.bin` into the same folder on the console.
2. A common layout is `Hdd1:\XellLaunch\default.xex` and `Hdd1:\XellLaunch\xell.bin`.
3. Launch `default.xex` from your dashboard, file manager, or another homebrew loader.
4. The payload displays `Waiting for XeCLI connection` when it is loaded.

The helper looks for `xell.bin` beside itself first. If you move the helper, keep `xell.bin` adjacent.

## HTTP endpoints

> [!WARNING]
> XeLL serves these endpoints over unencrypted HTTP without authentication. Use them only on a trusted private LAN, never expose or port-forward the console to the internet, and disconnect untrusted devices while exporting data. NAND images, CPU keys, fuse data, and keyvault files are sensitive console secrets; store them securely and remove unnecessary copies.

Useful endpoints exposed by this payload family:

- `/rawflash` and `/FLASH`: NAND dump stream
- `/KV`, `/KVRAW`, and `/KVRAW2`: keyvault export stream
- `/XECLI_STATUS` and `/xecli_status`: plain-text status and heartbeat
- `/XECLI_SYNC` and `/xecli_sync`: XeCLI job and status synchronization
- `/reboot` and `/REBOOT`: generic reboot
- `/XECLI_DONE`, `/xecli_done`, `/XECLI_REBOOT`, `/xecli_reboot`: completion reboot paths used by XeCLI

If the console gets a DHCP lease, browse to `http://<console-ip>/` and use the endpoints above from a trusted computer on the same private network. Reboot endpoints act immediately, so do not invoke them while an export is in progress.

## Optional QuickBoot shortcut

The `launch/QuickBoot` folder is included so you can build a dashboard content package without XeCLI.

Typical flow:

1. Put the helper where you want it on the console, for example `Hdd1:\XellLaunch\default.xex`.
2. Pick the matching config example:
   `launch/QuickBoot/config-launcher.ini.example` for a helper on HDD or USB
   `launch/QuickBoot/config-flash.ini.example` for a flash-resident `\lhelper.xex`
3. Build the package:

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\build-quickboot.ps1 `
  -ConfigFile .\launch\QuickBoot\config-launcher.ini.example `
  -OutputFile .\XeLLLaunch.live
```

4. Upload the resulting package to:

```text
Hdd1:\Content\0000000000000000\C0DE9999\00007000\XeLLLaunch
```

## Notes

- Normal use packages the built payload and launcher files; it does not rebuild XeLL.
- `source/` contains the complete XeLL source snapshot, XeCLI modifications, exact LibXenon and fat-xenon revisions, linked Newlib source, build metadata, GPLv2 terms, and an exact file manifest.
- A new build can differ depending on the compiler and archive tools on the PC that builds it. The SHA-256 of the
  shipped payload is in `SHA256SUMS.txt`, so you can check your copy against it. `source/BUILDING.md` says how
  closely a new build can match the shipped one; it does not promise that any PC will make the same file byte for
  byte.
- QuickBoot package creation uses the source-built X360 library version `1.0.0.42`, SHA-256 `F90691B92A91FFA941BB111039DE031907A82A510C777231FE9C6D356DA437A9`. It is a host-side package builder and is never installed on the console.
- `tools/build-quickboot.ps1` resolves the library from the main repository by default. A standalone checkout can pass `-X360DllPath` pointing to the verified `X360.dll` built from `third_party/X360`.
- The complete X360 source, the GPLv3 terms, where the original library by DJ Shepherd came from, the XeCLI
  changes, build steps that give the same output every time, and the exact list of source files are kept together
  under `third_party/X360`.
- The repository-level `THIRD-PARTY-NOTICES.md` records, for each part, its licence, whether source or only a
  built file is included, and who wrote or maintains it.
