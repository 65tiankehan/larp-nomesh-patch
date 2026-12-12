# Vodka NoMesh

[**Download v0.8.0 for Windows x64**](https://github.com/cgz12345/larp-nomesh-patch/releases/download/v0.8.0/vodka-nomesh-v0.8.0-win64.zip) · [SHA-256](https://github.com/cgz12345/larp-nomesh-patch/releases/download/v0.8.0/SHA256SUMS.txt) · [Release notes](docs/releases/v0.8.0.md)

Vodka NoMesh translates mesh shader work into compute and raster passes for Direct3D 12 GPUs without native mesh shaders. It also includes compatibility paths for missing barycentrics and ray tracing.

| Choose | When to use it | Executable |
| --- | --- | --- |
| **Vodka v0.8.0** · default branch | Start here for XeSS upscaling and frame generation, the Vodka launcher and the latest mesh fixes. | `vodka.exe` |
| [LARP v0.7.0](https://github.com/cgz12345/larp-nomesh-patch/tree/larp-patch) | Use the original LARP release if it runs better on your system or you need a comparison. | `larp.exe` |

> **v0.7.1 was withdrawn** after reports of crashes and rendering regressions. I released it without enough gameplay testing, and I’m sorry for the time you spent troubleshooting. Please keep your saves and shader cache when changing versions.

## First launch

1. Extract the entire Windows ZIP into its own writable folder. Keep the bundled DLLs and shader directories together. Use separate folders for Vodka and LARP.
2. **Precompile shaders before playing.** Use the PowerShell commands below with your game folder. Allow the first pass to finish. Some scene-specific pipelines may still compile during play.
3. Run `Play-LARP-NoMesh.cmd` from this package and select your game executable. The script starts `vodka.exe`. For the graphical launcher, open `vodka-launcher.exe`.
4. Press **F10** for settings. Restart after changing resolution or selecting XeSS frame generation.

### Precompile shaders

Open PowerShell in the extracted Vodka folder. Replace the example path with your game directory. The commands use the command launcher’s default cache folder.

```powershell
$env:LARP_GAME_DIR = 'D:\Games\YourGame'
$env:LARP_CACHE_DIR = Join-Path $PWD 'cache'
$env:LARP_SHADER_REPLACE = Join-Path $PWD 'shader-replace'
.\vodka.exe prepare-shaders --pipelines "$env:LARP_GAME_DIR"
```

If memory is tight, append `--jobs 4`. Keep the cache between sessions.

**Known issue (RX 5700 XT / AMD shader preparation crash):** if the command above fails with `0xC0000005`, try the same command without `--pipelines` to cache translations without driver PSO checks. Keep the cache and report the last console output in [#58](https://github.com/cgz12345/larp-nomesh-patch/issues/58). The PowerShell precompile procedure worked on my V100; success on AMD RDNA1 is not yet confirmed. See the [v0.8.0 known issue](docs/releases/v0.8.0.md#known-issue-shader-compilation-crashes-especially-rx-5700-xt).

## Recommended settings

On the **Tesla V100 16 GB**, my preferred setup is **1664×936**, **XeSS Balanced** and **XeSS frame generation 2×**. The local run fell back from 1680×1050 to 1664×936. The SDK reported `shown=2` during gameplay. To check your own result, look for `XeSS frame generation: generating` and compare presents per second with pictures shown in the log.

| GPU | Evidence and limits |
| --- | --- |
| NVIDIA Volta | Local V100 gameplay confirmed XeSS 2× output. |
| NVIDIA Pascal | GTX 10-series users have reported lighting artifacts and GPU hangs on earlier builds. [#18](https://github.com/cgz12345/larp-nomesh-patch/issues/18) · [#48](https://github.com/cgz12345/larp-nomesh-patch/issues/48) |
| AMD RDNA 1 | The AMD compatibility path is included. RX 5600 XT and RX 5700 XT reports cover LARP v0.7.0. Vodka v0.8.0 still needs confirmation on these cards. [#6](https://github.com/cgz12345/larp-nomesh-patch/issues/6) · [#19](https://github.com/cgz12345/larp-nomesh-patch/issues/19) |

XeSS frame generation depends on the GPU and driver. Intel recommends Radeon RX 6000 or newer for AMD systems. [Intel XeSS hardware guidance](https://www.intel.com/content/www/us/en/developer/topic-technology/gamedev/xess.html)

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Slow first launch | Let shader and pipeline preparation finish. Compare the same scene after restarting with the same cache. |
| Low FPS or input lag | Turn frame generation off, check native FPS, then try 1280×720. Leave memory budgets on automatic for the first run. |
| Missing geometry, flicker or crashes | Record the scene, GPU, VRAM, driver, build and settings. Include a screenshot and the latest log from `logs/` when using the command launcher. |

For a D3D12 crash, run `Play-LARP-NoMesh.cmd -DebugDred` from a terminal in the extracted folder. The debug layer requires Windows Graphics Tools. Review logs for personal paths before attaching them to an [issue](https://github.com/cgz12345/larp-nomesh-patch/issues).

This community project uses AI-assisted development and testing. Hardware reports from players help us verify behavior beyond the maintainer’s test system.

## How the branches relate

Both branches share [fd650bb](https://github.com/cgz12345/larp-nomesh-patch/commit/fd650bb970f16ac4f08de8f9e99a187ee6c4d6b9). Vodka builds from a pinned [upstream Vodka](https://github.com/skuza-oss/vodka) checkout plus this repository’s migration patches. The `larp/` directory supplies inputs to that process. Compare the generated `vodka-integration/` tree with LARP before porting a change.

| Area | Vodka implementation |
| --- | --- |
| Already present | XeSS SR and FG, the FFX include path from [#43](https://github.com/cgz12345/larp-nomesh-patch/pull/43), device-removal fence handling, mono audio fallback, adaptive streaming budgets and in-world pipeline worker limits. |
| Texture memory | Vodka compacts sparse heaps by moving live textures and dropping cached ones. LARP has a separate optional heap eviction policy (`LARP_KEPT_BY_HEAP`). |
| XeSS history | Vodka checks the input epoch, dimensions and flags. LARP also compares successive camera views and explicitly pauses FG on bypassed presents. |
| Experimental features | LARP’s `LARP_FOCUS_MASK_CLEAR` switch has no corresponding Vodka implementation in this snapshot. |

This comparison covers [Vodka 89c42a0](https://github.com/cgz12345/larp-nomesh-patch/tree/89c42a0f62caa8344e1198f1013e0280325234fe) and [LARP 5c6e555](https://github.com/cgz12345/larp-nomesh-patch/tree/5c6e555727f5498162c2dcab062aa4115c869f1c). The LARP branch includes development work beyond the v0.7.0 download.

### Build from source

Use the [Windows workflow](.github/workflows/vodka-port-integration.yml) for the pinned base, toolchain, SDK and packaging steps. To reproduce the source tree in a clean checkout with Git, Python 3 and PowerShell, run the following from the repository root with LF checkout settings (`core.autocrlf=false`).

```powershell
git init vodka-base
git -C vodka-base config core.autocrlf false
git -C vodka-base fetch --depth=1 https://github.com/skuza-oss/vodka.git 8c65543e1b02bdb7c3c84e28a6f285f5685c7121
git -C vodka-base checkout --detach FETCH_HEAD
python tools/prepare-vodka-port.py --vodka vodka-base --out vodka-integration --ledger migration.json
```

The output directory must be new. Build from `vodka-integration` after fetching the FidelityFX sources as shown in the workflow.

[Community contribution history](https://github.com/cgz12345/larp-nomesh-patch/blob/larp-patch/docs/contributions.md) · [Third-party notices](THIRD-PARTY-NOTICES.md) · [Earlier tuning guide](https://github.com/cgz12345/larp-nomesh-patch/blob/89c42a0f62caa8344e1198f1013e0280325234fe/README.md)

## License & Credits

GPL-3.0-or-later (matching upstream LARP / Darner).

- **[@itszzshotz](https://github.com/itszzshotz)**: GTX/Pascal compatibility patches, shader optimizer and hot-path ideas, and same-GPU gameplay comparisons ([integration notes](docs/contributor-gtx-audit.md), [#25](https://github.com/cgz12345/larp-nomesh-patch/issues/25)).
- **Upstream**: [LARP](https://git.gtahub.st/gamingwithhomie69/larp) / Darner contributors.
- **Windows AMD pixel-shader fixes (`LARP_HEAP_FIRST_LANE`, `LARP_NO_LIVE_QUADS`)**: ported from upstream `v1.3.0-amd-rc.2` (with RX 5600 XT root-cause isolation by `@1titcharito-ops` in [#6](https://github.com/cgz12345/larp-nomesh-patch/issues/6)).
- **Non-DXR-1.1 clean ray-query miss lowering (`LARP_RT_MISS`) & unbuilt-BVH indoor skip list**: credited to [`cicicitroen/pascal-gtx10`](https://github.com/cicicitroen/pascal-gtx10) (GPL-3.0-or-later).
