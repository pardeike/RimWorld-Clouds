# Project workflow

- This Mac's checkout is authoritative. Preserve unrelated edits.
- Run `env -u RIMWORLD_MOD_DIR ./scripts/build-quiet.sh` for the local Release build and all checks. It never deploys.
- Set `RIMWORLD_MOD_DIR` to the RimWorld 1.7 `Mods` directory to also deploy and create the ZIP. A running game stops the deployment.
- The command prints `ok`, or the failed step and the log path.
- `.steam-mods.json` repeats the mod version, the package versions and the image sizes for `modctl validate` in steam-mods. Update it when they change.
- Keep `scripts/rimworld_deploy_guard.py` as rendered from the steam-mods template. `scripts/stage-mod.py` owns the package and installation rules.
- Read `scripts/README.md` for the published SDK 2.0.0 dependency and frozen-baseline prerequisites.
- Build current code for .NET 10 and AnyCPU into `1.7/`.
- Bump `ModVersion` in `Directory.Build.props` for each port. The normal build must synchronize both About and Manifest versions.
- Never rebuild, rewrite, or delete `1.5/`, `1.6/`, root `Resources/`, or `Originals/` during this port.
- Package older content from the checksum-pinned published archive, not the different repository 1.6 DLL.
- If installed older or shared files differ from that baseline, fail before changing installed files.
- Leave matching installed older files in place, including their inodes and modification times.
- Put current resource changes under `1.7/`. Keep the three bundle copies together so Waylith can find adjacent Linux shaders.
- Do not deploy to the real game or launch RimWorld without explicit authorization. Use disposable Mods directories for installer tests.
