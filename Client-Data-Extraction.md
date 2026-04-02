# Client Data Extraction

This page covers extracting the client data needed by Ascent TBC from a WoW `2.4.3.8606` client.

It includes:

- DBC extraction
- `maps/` extraction
- `vmaps/` extraction

For MMap generation, see `MMap-Generation.md`.

## Supported Client

Verified client version:

- WoW TBC `2.4.3.8606`

## Output Overview

Typical output folders:

- `DBC/`
- `maps/`
- `vmaps/`

Example layout:

```text
C:\WoW-TBC-2.4.3.8606\
  Data\
  DBC\
  maps\
  vmaps\
```

## Included Tools

### DBC extraction

Project:

- `Alpha/Core/extras/MPQE/MPQE.vcxproj`

`MPQE` supports deterministic TBC archive ordering and includes a built-in `/dbc` mode.

### Map extraction

Legacy extractor binary:

- `Alpha/Core/extras/extracted/ad.exe`

### VMap extraction

Projects:

- `Alpha/Core/extras/collision/collision_dll/collision.vcxproj`
- `Alpha/Core/extras/collision/extractor/vmapExtractor.vcxproj`
- `Alpha/Core/extras/collision/assembler/vmap_assembler.vcxproj`

## Build Steps

Build these first:

1. `Alpha/Core/extras/MPQE/MPQE.vcxproj`
2. `Alpha/Core/extras/collision/collision_dll/collision.vcxproj`
3. `Alpha/Core/extras/collision/extractor/vmapExtractor.vcxproj`
4. `Alpha/Core/extras/collision/assembler/vmap_assembler.vcxproj`

Important outputs:

- `MPQE.exe`
- `vmapextract_v2.exe`
- `vmap_assembler.exe`

Verified repo outputs:

- `Alpha/Core/extras/collision/extractor/bin/Win32/ReleaseAS/vmapextract_v2.exe`
- `Alpha/Core/extras/collision/assembler/Release/vmap_assembler.exe`

## Step 1: Extract DBC Files

Recommended method: `MPQE /dbc`

Example:

```powershell
MPQE.exe /tbc /dbc /locale enUS "C:\WoW-TBC-2.4.3.8606"
```

Or with explicit output directory:

```powershell
MPQE.exe /tbc /dbc /locale enUS /d "C:\WoW-TBC-2.4.3.8606\DBC" "C:\WoW-TBC-2.4.3.8606"
```

### What this does

- builds a TBC MPQ archive stack from the client `Data/` folder
- applies patch MPQs in deterministic order
- extracts DBC files into `DBC\` by default

### Locale examples

```powershell
MPQE.exe /tbc /dbc /locale enUS "C:\WoW-TBC-2.4.3.8606"
MPQE.exe /tbc /dbc /locale enGB "C:\WoW-TBC-2.4.3.8606"
```

### Notes

- `MPQE` is the recommended DBC extraction path for this branch.
- A legacy `Dbc Extractor.exe` exists under `Alpha/Core/extras/extracted/`, but `MPQE /dbc` is the clearer documented option.

## Step 2: Extract `maps/`

Map extraction uses the legacy `ad.exe` tool.

Tool:

- `Alpha/Core/extras/extracted/ad.exe`

Run it from the WoW client root:

```powershell
cd C:\WoW-TBC-2.4.3.8606
D:\path\to\ad.exe
```

### Important

`ad.exe` expects to find:

- `Data/common.MPQ`

If it cannot, it fails with:

```text
Could not find Data/common.MPQ
```

### Expected output

This should create the runtime `maps/` folder used by the server, with files like:

- `maps/Map_<id>.bin`

## Step 3: Extract `vmaps/`

From the WoW client folder:

1. Run `vmapextract_v2.exe`
2. Run `vmap_assembler.exe Buildings vmaps`

Example:

```powershell
cd C:\WoW-TBC-2.4.3.8606
D:\path\to\vmapextract_v2.exe
D:\path\to\vmap_assembler.exe Buildings vmaps
```

Or use the wrapper script from the repo:

```powershell
powershell -ExecutionPolicy Bypass -File Alpha\Core\extras\collision\extractor\Run-VMap-Pipeline.ps1 -ClientPath "C:\WoW-TBC-2.4.3.8606" -OutputPath ".\vmaps"
```

### Expected output

- `vmaps/`
- `.vmdir` manifests
- `.vmap` geometry files

## Final Expected Client Data Layout

After all extraction steps:

```text
C:\WoW-TBC-2.4.3.8606\
  Data\
  DBC\
  maps\
  vmaps\
```

## Troubleshooting

### `Could not find Data/common.MPQ`

Cause:

- `ad.exe` was not run from a valid WoW client root

Fix:

- run it from the WoW client folder that contains `Data/common.MPQ`

### No DBC files extracted

Cause:

- wrong locale
- wrong client path
- MPQ stack not found

Fix:

- verify the client has `Data/`
- specify the correct `/locale`
- try `MPQE.exe /tbc /dbc /locale enUS "C:\WoW-TBC-2.4.3.8606"`

### `vmaps` missing

Cause:

- `vmapextract_v2.exe` or `vmap_assembler.exe` was not run

Fix:

- re-run both tools in order

## Next Step

Once `maps/` and `vmaps/` are ready, continue with `MMap-Generation.md`.

## Repo References

- `Alpha/Core/extras/collision/EXTRACTORS.md`
- `Alpha/Core/extras/MPQE/mpqe.cpp`
- `Alpha/Core/extras/MPQE/mpqe.cs`
