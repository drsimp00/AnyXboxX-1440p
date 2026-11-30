# AnyXboxX 1440p playtest patches

[GTA VI emulator for Windows · Download and setup](gta-vi/README.md)

This source patch adds `--resolution 1440p` and `--resolution 1080p` to the AnyXboxX command-line launcher. The 1440p preset requests 2560 × 1440 for both the title output and the reported display mode. The 1080p preset requests 1920 × 1080. VIctory and the title control the internal render scale.

The face-mapping fix builds one compute pipeline synchronously so a one-time dispatch can initialize facial geometry. It targets the missing-face bug documented in [AnyXboxX #409](https://github.com/LooperSalty/AnyXboxX/pull/409).

You need Windows x64, Git, Rust through rustup, Visual Studio Build Tools with the Desktop development with C++ workload, a Windows SDK, a compatible Direct3D 12 GPU, and your own compatible Xbox Series game files. AnyXboxX targets the 1.0.2.1 game build for this workflow. See the [upstream setup guide](https://github.com/LooperSalty/AnyXboxX/blob/fa6b209e8476c75c6a885c61068ad94cbd376e32/docs/running-gta6.md) for hardware and build requirements.

## Build and use

Open PowerShell in the directory containing this README and the patch. Keep your game folder outside the source checkout.

```powershell
$launcherPatch = (Resolve-Path '.\1440p-launcher.patch').Path
$facePatch = (Resolve-Path '.\face-mapping.patch').Path
git init AnyXboxX
Set-Location AnyXboxX
git remote add origin https://github.com/LooperSalty/AnyXboxX.git
git fetch --depth 1 origin fa6b209e8476c75c6a885c61068ad94cbd376e32
git switch --detach FETCH_HEAD
git submodule update --init --recursive
git apply --check $launcherPatch $facePatch
git apply $launcherPatch $facePatch
cargo build --release -p anyxboxx
.\target\release\anyxboxx.exe run --game-dir 'D:\Games\YourGameFolder' --resolution 1440p
```

Replace the sample game path with the folder containing your `game_scarlett_master.exe`. The first launch builds VIctory. Use `--resolution 1080p` for the lower output size. Omitting the flag keeps the upstream launch profile’s defaults. An explicit `--override` for either resolution variable takes precedence over the preset.

## Verification and license

The launcher test covers 1080p, 1440p, omission, invalid values, and override precedence. The face patch includes a regression test using a synthetic pipeline. 1440p gameplay and 30 FPS have yet to be verified for this patch set.

The patches are GPL-3.0-or-later. They are based on [LooperSalty/AnyXboxX](https://github.com/LooperSalty/AnyXboxX), which incorporates [VIctory](https://github.com/Marvisak/VIctory) and lists its other dependencies in [THIRD_PARTY.md](https://github.com/LooperSalty/AnyXboxX/blob/fa6b209e8476c75c6a885c61068ad94cbd376e32/THIRD_PARTY.md). The archive contains two source diffs, these instructions, and the license.
