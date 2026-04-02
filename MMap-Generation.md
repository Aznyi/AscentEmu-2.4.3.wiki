# Overview

This page covers generating `mmaps/` for Ascent TBC from extracted client data.

Before following this page, complete `Client-Data-Extraction.md`.

## Supported Client

Verified client version:

- WoW TBC `2.4.3.8606`

## Required Inputs

Before generating mmaps, your workdir should contain:

- `vmaps/`
- optionally `maps/`
- `mmaps/` directory created already

Example:

```text
C:\WoW-TBC-2.4.3.8606\
  maps\
  vmaps\
  mmaps\
```

## Why `maps/` Matters

- `vmaps/` is required
- `maps/` is optional, but strongly recommended
- indoor vmap-only generation can work without `maps/`
- outdoor terrain/liquid-aware generation depends on `maps/`

## Build the Generator

Project:

- `Alpha/Core/extras/mmap/generator/movemapgen.vcxproj`

Verified output:

- `Alpha/Core/extras/mmap/generator/bin/Win32/Release/movemapgen.exe`

## Basic Usage

### Single tile

```powershell
movemapgen.exe 36 --tile 32,33 --workdir "C:\WoW-TBC-2.4.3.8606" --threads 1
```

### Whole map

```powershell
movemapgen.exe 36 --workdir "C:\WoW-TBC-2.4.3.8606" --threads 1
```

### Large world maps

Eastern Kingdoms:

```powershell
movemapgen.exe 0 --workdir "C:\WoW-TBC-2.4.3.8606" --threads 4
```

Kalimdor:

```powershell
movemapgen.exe 1 --workdir "C:\WoW-TBC-2.4.3.8606" --threads 4
```

Outland:

```powershell
movemapgen.exe 530 --workdir "C:\WoW-TBC-2.4.3.8606" --threads 4
```

### Generate all maps

```powershell
movemapgen.exe --workdir "C:\WoW-TBC-2.4.3.8606" --threads 4
```

## Common Useful Order

For practical testing, generate in this order:

1. `0` Eastern Kingdoms
2. `1` Kalimdor
3. `530` Outland
4. the dungeons and raids you are actively testing

## Output Format

The generator writes:

- `mmaps/%03u.mmap`
- `mmaps/%03u_%02u_%02u.mmtile`

Example verified output from this branch:

- `036.mmap`
- `036_32_32.mmtile`
- `036_33_32.mmtile`

## Current Example State

At the time of writing, the checked test output in this repo showed only Deadmines MMaps:

- `036.mmap`
- `036_32_32.mmtile`
- `036_33_32.mmtile`

That means only map `36` had navmesh data present.

## Generator Help Summary

Useful arguments supported by `movemapgen.exe`:

- `--tile x,y`
- `--threads N`
- `--workdir <directory>`
- `--skipLiquid`
- `--skipContinents`
- `--skipJunkMaps`
- `--skipBattlegrounds`
- `--debug`
- `--inspectPoint x,y,z`
- `--inspectTileHeader <file>`

## Inspection Examples

Inspect whether a point is covered by built navmesh:

```powershell
movemapgen.exe 36 --tile 32,32 --workdir "C:\WoW-TBC-2.4.3.8606" --inspectPoint -40.120,-370.386,56.504
```

Inspect a baked tile header:

```powershell
movemapgen.exe --inspectTileHeader "C:\WoW-TBC-2.4.3.8606\mmaps\036_32_32.mmtile"
```

## Runtime Deployment

Copy the generated `mmaps/` folder beside the world server runtime data:

```text
ascent-world/
  maps/
  vmaps/
  mmaps/
```

## Runtime Expectations

The runtime expects:

- `maps/Map_<id>.bin`
- `vmaps/...`
- `mmaps/%03u.mmap`
- `mmaps/%03u_%02u_%02u.mmtile`

## Notes About Runtime Behavior

- `vmaps` are required for the collision and MMap pathing work on this branch
- `mmaps` enable Detour-backed navmesh path queries
- if `mmaps` are missing, the server falls back to validated direct movement
- missing `mmaps` on a map can cause pathing fallback or nearest-poly failures

## Troubleshooting

### `vmaps directory is empty or does not exist`

Cause:

- `movemapgen` requires extracted `vmaps/`

Fix:

- complete `Client-Data-Extraction.md` first

### `maps directory is empty or does not exist`

Cause:

- `maps/` were not extracted

Fix:

- extract `maps/` with `ad.exe`
- note that some indoor-only generation may still work without them

### Only one map has MMaps

Cause:

- only one map or tile was generated

Fix:

- generate additional map IDs
- or run a full pass with `movemapgen.exe --workdir ...`

### Pathing still does not work in game

Cause could be:

- no `.mmap` root file for that map
- missing `.mmtile` for the relevant area
- nearest-poly lookup failure
- movement-layer issue after path query succeeds

Fix:

- verify the correct map ID has both `.mmap` and `.mmtile` files
- inspect the point with `--inspectPoint`
- enable movement/pathing debug logging in the server

## Repo References

- `Alpha/Core/extras/mmap/MMAP_IMPORTS.md`
- `Alpha/Core/extras/collision/EXTRACTORS.md`
- `Alpha/Core/extras/mmap/generator/src/generator.cpp`
