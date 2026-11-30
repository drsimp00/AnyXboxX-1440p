# Graphics pipeline wait experiment

VIctory can drop draws when their graphics pipelines are still compiling. In one local frame, the log reported 216 dropped draws across 14 pending pipelines. This patch gives graphics draws the same wait budget as screen passes. It may reduce disappearing trees and characters while the cache warms, with a risk of longer hitches. [NVIDIA upstream commit](https://github.com/trustno1-coder/VIctory-NVIDIA/commit/661241550cbbe48c2ea1dd6ec32dcb5ede3e7824)

Download [pipeline-wait-experiment.patch](pipeline-wait-experiment.patch?raw=true) and the [matching source ZIP](../downloads/GTA-VI-VIctory-Source-2026-11-30.zip?raw=true). From the extracted source root, apply the patch and build using `gta-vi-public/BUILD-WINDOWS.md`.

```powershell
git apply --check 'D:\Downloads\pipeline-wait-experiment.patch'
git apply 'D:\Downloads\pipeline-wait-experiment.patch'
```

Run the rebuilt executable with the same profile and save for each test. Use a warmed cache for both runs and leave frame generation off. This command uses the 1080p Series S profile with DLSS Quality.

```powershell
.\victory.exe play 'D:\Games\GTA VI\game_scarlett_master.exe' --series-s --dlss quality --use-launch-video --fps 30 --set VICTORY_PIPELINE_WAIT_ALL=1
```

Run once with the setting unset for the baseline. Compare the `draws dropped for pipelines not made yet` log count and the 95th-percentile, 99th-percentile, and longest frame times along the same route. The experiment defaults to off. The enabled path defaults to a 20-second total held-frame limit. Nine configuration checks passed and the gameplay comparison is pending.

The [latest NVIDIA cache fix](https://github.com/trustno1-coder/VIctory-NVIDIA/releases/tag/v2026.11.30.03) preserves pipeline usage history and restores automatic preloading when frame generation is off. Its reported performance is specific to the upstream release and test hardware.
