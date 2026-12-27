# Yansooni — playable demo (Windows x64)

You are Yansooni, a street cat in the Tabarbour district of Amman, Jordan. This repository hosts the **playable demo build only** — no game source.

**▶ Landing page: https://yousofalali.github.io/yansooni-demo/**  
**⬇ Download: [Yansooni-Windows-x64-demo.zip](https://github.com/Yousofalali/yansooni-demo/releases/download/v0.1.0-demo/Yansooni-Windows-x64-demo.zip)** (256.7 MB / 269,176,812 bytes)  
**Release: [v0.1.0-demo](https://github.com/Yousofalali/yansooni-demo/releases/tag/v0.1.0-demo)**

![Yansooni the cat walking past yellow taxis in Tabarbour](hero.jpg)

## Run it

1. Download and extract the zip into one folder.
2. Keep `Yansooni.exe`, `Yansooni.pck`, `libyansooni_capture.windows.x86_64.dll`, `README.txt` and `LICENSES.txt` together.
3. Double-click `Yansooni.exe` and give it **30–45 seconds** to assemble the city on first load. Windows may report "Not responding" while it loads.
4. Click the window to capture the mouse. `H` shows controls, `Esc` pauses / releases the mouse.

**Needs:** 64-bit Windows 10 or 11 and a Vulkan-capable GPU (Forward+ renderer). About 4.5 GB of working set was observed during play; 8 GB+ system RAM recommended. Extracted size ≈ 503 MB.

## Build

- Version: **v0.1.0-demo**
- Built: 2026-12-24, from commit `9d21911` plus uncommitted work
- Engine: Godot 4.7.2.stable, Windows x86_64 release
- Contents of the zip: `Yansooni.exe`, `Yansooni.pck`, `libyansooni_capture.windows.x86_64.dll`, `README.txt` (controls, launch flags, co-op), `LICENSES.txt` (map-data and third-party notices)

A Web/browser build was not available for this drop; Windows is the playable demo.

## Verify

```
da3fba3db5f053c709cf0e8efcddfb10ec3d243e85f7329cefa807c5fd28980f  Yansooni-Windows-x64-demo.zip
```

`SHA256SUMS.txt` is attached to the release as well. In PowerShell:

```powershell
Get-FileHash .\Yansooni-Windows-x64-demo.zip -Algorithm SHA256
```

## What was tested

- `Yansooni.exe` was launched locally on Windows: the window appeared, the game finished loading and stayed responsive through a 50-second run; traffic, landmarks and creature systems logged normally. Test machine: NVIDIA GeForce RTX 5060 Ti, Vulkan / Forward+.
- The release asset was downloaded unauthenticated and its SHA-256 matched upstream.

## Notes

- **Co-op:** up to 8 cats over UDP port `24565` (ENet). Internet play needs the port forwarded on the host's router, or a virtual LAN such as Tailscale or ZeroTier.
- **Weather:** live weather/air quality comes from Open-Meteo; offline, the game keeps its default sky.
- **Licences:** see `LICENSES.txt` in the zip — please keep it with the build.

This is a demo build; expect rough edges. Report issues at https://github.com/Yousofalali/yansooni-demo/issues.

---

## SteadyWrk estate

- **SteadyWrk Network Registry:** <https://yousofalali.github.io/network-registry/> — every live surface, release and repository in one verified index.
- **Estate overview:** <https://yousofalali.github.io/steadywrk-fusion/>
- **Storefront:** <https://steadywrk.app>
- **More public work:** [QAT](https://github.com/Yousofalali/qat) · [GZAL GODLIKE P0](https://github.com/Yousofalali/gzal-godlike/releases/tag/godlike-p0) · [Jordan at Night](https://yousofalali.github.io/jordan-at-night/) · [Jordan AI Noise](https://yousofalali.github.io/jordan-ai-noise/)
