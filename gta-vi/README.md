# GTA VI emulator for Windows

This experimental VIctory compatibility build runs a compatible Xbox Series copy of GTA VI on Windows. Bring your own game files for the 1.0.2.1 Xbox Series build and keep them in a separate folder. The downloads contain emulator files and source.

## Download

- [Windows x64 emulator ZIP](downloads/GTA-VI-VIctory-Windows-x64-2026-11-30.zip?raw=true)
- [Matching source ZIP](downloads/GTA-VI-VIctory-Source-2026-11-30.zip?raw=true)
- [SHA-256 checksums](downloads/SHA256SUMS.txt)

## Start GTA VI

1. Extract the emulator ZIP to a folder you can write to. Keep the game in its own folder with `game_scarlett_master.exe` and the rest of the Xbox Series package. You can verify the ZIP with `Get-FileHash` and the SHA-256 list above.
2. Open PowerShell in the extracted emulator folder. On an RTX card, run `.\victory.exe get-dlss` once before launching. Add `-Dlss Off` to the launch command if you want the title's own upscaling.
3. Start with the 1080p profile. Replace the example path with your game folder.

   ```powershell
   .\Play-GTA-VI.ps1 -GameFolder 'D:\Games\GTA VI' -Resolution 1080p
   ```

4. Select **Player** with **A** on an Xbox controller or **Cross** on a DualSense. The emulator uses its local Windows data and cache directories.

The build needs Windows x64 and Direct3D 12 Shader Model 6.6. DLSS Quality uses NVIDIA Streamline on a supported RTX card. If Windows needs the Direct3D Agility runtime, run `.\victory.exe get-d3d12`. [VIctory setup and hardware notes](https://github.com/trustno1-coder/VIctory-NVIDIA/tree/c71899d9e862e1f3b1383f78b7f5cc42a2c2a9cf)

Use `-Resolution 1440p` for 2560×1440 output. Use `-Monitor Secondary` if you have exactly one secondary display. The launcher centers a 16:9 picture on a portrait display. To change monitors, close the game normally and relaunch with the desired monitor. Alt+Enter can hide the game window in this preview.

## What changed

- Added 1080p Series S and 1440p Series X presets to the same build, with DLSS Quality available on both. The profiles cap the title at 30 FPS and leave frame generation off.
- Batched cached descriptor copies during rendering, using Foxhound as the reference. The build also reserves more temporary descriptor slots to help avoid dropped draws when those slots fill up. [Foxhound reference](https://github.com/readmet3xt-lab/foxhound/commit/7281175102a5c5347380e3fb550962dfe6b73986)
- Brought forward shader translation and render-target fixes from the local test build. The matching source ZIP includes the modified code and the build instructions.
- Exposed the scene-specific lighting and character work as optional settings. Try one option at a time to make a useful comparison.

| Option | What it changes |
| --- | --- |
| `-ReduceIndoorFog` | Lowers the limit on light scattered by fog in rooms. |
| `-ReduceGlassGlare` | Lowers the transparent reflection cap for surfaces such as glass. |
| `-CharacterSyncFix` | Waits for character rendering data. This can reduce stretching and can cost frame rate. |
| `-FullShaderWriteback` | Tests full shader writeback for visual glitches. This can cost frame rate. |

## Test results and known issues

The code this release was built from ran on an RTX 4080 with DLSS Quality, frame generation off, character synchronization, and full shader writeback. Representative 30-second gameplay samples averaged **21.5 rendered FPS at 1080p** and **14.9–15.6 at 1440p**. The samples cover different scenes. Steady 30 FPS remains a target, and the FPS gain from descriptor batching has yet to be isolated.

The descriptor batching check read back 35 distinct descriptors successfully on Direct3D 12 WARP. The 1440p DLSS output also passed a synthetic GPU image check on the RTX 4080. Interior highlights, distant foliage, and character textures can still glitch. First-time shader compilation can add stutter.

## Upstream research

PortWatch led to a [pipeline-wait experiment](experiments/) for trees and character meshes that disappear while their graphics pipelines compile. The source patch passed its configuration checks. It requires a rebuild and gameplay testing. [PortWatch tracker data](https://github.com/4lwayz/portwatch-vi/blob/main/data/tracker.json)

## Source and license

VIctory is GPL-3.0-or-later. The [matching source ZIP](downloads/GTA-VI-VIctory-Source-2026-11-30.zip?raw=true) contains the exact emulator source, launcher, dependency lockfile, license, and build instructions. This build is based on VIctory-NVIDIA. [Pinned upstream source](https://github.com/trustno1-coder/VIctory-NVIDIA/commit/c71899d9e862e1f3b1383f78b7f5cc42a2c2a9cf)
