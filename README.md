<img width="1102" height="812" alt="image" src="https://github.com/user-attachments/assets/0b2d7ecf-3f45-4107-ad37-ed99be7cabf7" />

# Twisted Metal PS2 Asset Tool

Dump and mod game files from the PlayStation 2 Twisted Metal games:

| Game | Models | Textures | Sounds | Modding |
|---|---|---|---|---|
| **Twisted Metal: Head-On – Extra Twisted Edition** | ✔ | ✔ | ✔ | ✔ |
| **Harbor City** levels (bonus game in Extra Twisted Edition) | ✔ | ✔ | ✔ | ✔ |
| **Twisted Metal: Black** | ✔ | ✔ | ✔ | ✔ |

- **Dump**: models to `.glb` with textures embedded, textures to `.png`, sounds to `.wav`.
- **Mod**: edit `.TEX` textures and `.NGP` models, rebuild `.BDD` archives, and patch or build bootable PS2 `.iso` images.
- **Batch**: queue whole discs, folders or file sets, run them in parallel, and resume if interrupted.

> No game data is included. You need your own copy of the game.

---

## Contents

1. [Installation](#installation)
2. [Quick start](#quick-start)
3. [The GUI](#the-gui)
   - [Batch dump](#1-batch-dump)
   - [Log](#2-log)
   - [Browse output](#3-browse-output)
   - [Mod tools](#4-mod-tools)
4. [Modding workflows](#modding-workflows)
   - [Replace a texture](#replace-a-texture)
   - [Edit a model in Blender](#edit-a-model-in-blender)
   - [Re-texture surfaces](#re-texture-surfaces)
   - [Rebuild an archive](#rebuild-an-archive)
   - [Make a playable ISO](#make-a-playable-iso)
5. [Command line](#command-line)
6. [Output folder layout](#output-folder-layout)
7. [Supported file formats](#supported-file-formats)
8. [Known limits](#known-limits)
9. [Troubleshooting](#troubleshooting)
10. [Files in this package](#files-in-this-package)

---

## Installation

You need **Python 3.8 or newer**.

### Windows
1. Install Python from <https://www.python.org/downloads/>. During setup, tick **"Add python.exe to PATH"**.
2. Double-click **`Start GUI (Windows).bat`**.
   The first launch installs the two required libraries (`numpy`, `pillow`) automatically.

### macOS / Linux
```bash
python3 -m pip install -r requirements.txt
python3 tmdump_gui.py
```
Or double-click **`Start GUI (Mac-Linux).command`**.

> On Linux, Tkinter may be a separate package: `sudo apt install python3-tk`.

---

## Quick start

1. Start the GUI.
2. **Batch dump** tab → **Add disc image…** and pick your game `.iso`. You can also use **Add folder…** or **Add files…**.
3. Choose an **Output** folder and press **▶ Start batch**.
4. Open the **Browse output** tab to preview textures, check models and play sounds.
5. Open the `.glb` files in Blender (**File → Import → glTF 2.0**) or any glTF viewer.

---

## The GUI

### 1. Batch dump

**Job queue.** Each line is one job.

| Button | What it does |
|---|---|
| Add files… / Add folder… / Add disc image… | Queue inputs. Adding a folder asks whether it should be one job or one job per item inside it. |
| Move up / Move down | Change the order jobs run in. |
| Remove (or `Del`) / Clear queue | Take jobs out of the queue. |
| Reset status | Mark finished jobs as queued again. |
| Load batch… / Save batch… | Store the queue and all settings in a `.json` file to reuse later (also from the command line). |
| Double-click a finished job | Browse its output. |

**Export**

| Option | Notes |
|---|---|
| Models → .glb | Converts every `.NGP`. |
| Textures → .png | Converts every `.TEX`, plus the palettes in `.RTX` for Black. |
| Sounds → .wav | VAG, SShd/SSbd (ADS) streams and raw PS-ADPCM banks. |
| Bank sample rate | Used only for sound banks that don't store a rate. Default 22050 Hz; try 44100 or 32000 if pitch sounds wrong. |

**Batching**

| Option | Notes |
|---|---|
| Separate output folder per job | `Output\<job name>\…`. When off, all inputs run as **one** job into one folder, so related files can find each other. |
| Skip jobs already done | Resume an interrupted batch. Jobs that have a `report.txt` are skipped. |
| Stop the batch on first error | Otherwise failed jobs are marked and the rest continue. |
| Jobs at once | Run jobs in parallel. Needs separate output folders. |

**File filters** take patterns separated by commas, matched against file names or paths.

- Presets: *Everything*, *Levels / archives only*, *Textures only*, *Models + textures*, *Sounds only*, *Skip movies*.
- Example: include `*.bdd, *.tex`, exclude `*.pss`.
- `.BDD` and `.zip` archives are always opened; the filters choose which files inside them are processed.

**Start / Cancel.** Pressing Start again re-runs only jobs that are queued, failed or cancelled.

> A single `.NGP`, `.TEX` or `.RTX` automatically brings in its same-named partner files from the same folder (for example `RKA.NGP` + `RKA.TEX` + `RKA.RTX`).

### 2. Log
Every step and every error (errors in red). **Save log…** writes it to a text file.

### 3. Browse output
Lists everything that was dumped:
- **Textures**: preview on a checkerboard, so transparency is visible.
- **Models**: triangle, material and prop counts. **Open** launches your default 3D app.
- **Sounds**: **▶ Play** / **■ Stop**.
- **Reports**: `report.txt` and `batch_summary.json`.

### 4. Mod tools

| Sub-tab | Open | Do | Save |
|---|---|---|---|
| **Textures (.TEX)** | a `.TEX`, or a `.BDD` that contains one | preview, export one / selected / all as PNG, replace from PNG, import a whole folder of edited PNGs | modified `.TEX` (+ `.RTX` for Black) or a rebuilt `.BDD` |
| **Models (.NGP)** | a `.NGP`, or a `.BDD` that contains one | export an editable `.glb`, import the edited `.glb` (positions and/or UVs), re-texture | modified `.NGP` or a rebuilt `.BDD` |
| **Archive (.BDD)** | a `.BDD` | replace selected, replace from folder, add, remove, extract | rebuilt `.BDD`, or **New archive from folder** |
| **PS2 disc (.ISO)** | the original game `.iso`, or an extracted game folder | patch files into the ISO, or build a new bootable ISO; **Check bootable** | new `.iso` |

The original files are never overwritten unless you choose the same name and confirm.

---

## Modding workflows

### Replace a texture
1. **Mod tools → Textures** → **Open .TEX / .BDD…**
2. Select a texture → **Export PNG…** (or **Export all…** to edit many).
3. Edit the PNG in any image editor. Keep the same size if you can; otherwise tick **Auto-resize**.
4. **Replace from PNG…**, or **Import folder of PNGs…** (file names must match the exported ones).
5. **💾 Save as…**

What happens:
- The image is converted back to the texture's 4-bit or 8-bit format with a new palette, and its mipmaps are rebuilt.
- Unchanged textures are written back byte-for-byte identical.
- Transparency is kept.
- Twisted Metal: Black textures need their `.RTX` file, which holds the palettes, in the same folder. Both files are saved.

### Edit a model in Blender
1. **Mod tools → Models** → **Open .NGP / .BDD…**
2. **Export editable .glb…**
3. In Blender: **File → Import → glTF 2.0**.
4. Work in **Edit Mode** only:
   - ✔ move, rotate or scale vertices; edit UVs
   - ✘ don't add or delete vertices, and don't merge by distance
   - ✘ moving whole objects in Object Mode is ignored
5. Keep the **second UV map** (`UVMap.001`). It stores the vertex IDs that map your edits back to the file.
6. **File → Export → glTF 2.0 (.glb)** with **UVs** enabled.
7. Back in the tool: **Import edited .glb…** (choose positions and/or UVs) → **💾 Save as…**

The import report lists how many positions and UVs changed. Head-On stores vertex positions as 16-bit numbers per object, so very large moves are **clamped** and counted in the report.

### Re-texture surfaces
In **Mod tools → Models**: **Replace texture** *A* **with** *B* → **Apply** → **Save**.
Every surface using texture *A* switches to texture *B*. For Black, the texture format, size and palette address are updated automatically.

### Rebuild an archive
**Mod tools → Archive (.BDD)** → **Open .BDD…** → **Replace selected…** / **Replace from folder…** / **Add file…** / **Remove** → **💾 Rebuild archive as…**

- If every replaced file still fits its old slot, the archive is written **in place**: all other offsets stay the same.
- Otherwise it is **re-laid out**: textures are kept 1 KB aligned, and the file is padded to 2048 bytes like the originals.

### Make a playable ISO

**A) Patch the original disc image** (recommended)
1. **Mod tools → PS2 disc** → choose the **Original .iso** and an **Output .iso**.
2. **Add replacement…** (pick your modified file; it is matched by name, or you choose which disc file it replaces), or **Match a folder…** to match a folder of modified files automatically.
3. **▶ Patch ISO**

How it works:
- Files that are the same size or smaller are written in their original sectors, so the game finds them exactly where it expects.
- Larger files are moved to the end of the disc and the directory is updated. If a game locates that file by sector number it may not find it. Keep modified files no bigger than the originals when possible.
- The original `.iso` is never modified.

**B) Build a new ISO from a folder**
1. Extract the whole game disc to a folder (it must contain `SYSTEM.CNF` and the boot `.ELF`, e.g. `SLUS_xxx.xx`).
2. Put your modified files in that folder.
3. **Check bootable** → **▶ Build bootable ISO**.

`SYSTEM.CNF` and the boot ELF are placed first. All files get new sector numbers, so use **A** if the game reads files by sector.

**Where it runs:** PCSX2 and Open PS2 Loader (OPL). A burned disc only boots on a modded console; the PS2's disc protection can't be recreated.

---

## Command line

The dumper also runs without the GUI:

```bash
python tmdump.py GAME.iso -o dump                      # whole disc
python tmdump.py LVL ACAR -o dump -j 4                 # two folders, 4 jobs in parallel
python tmdump.py DATA -o dump --include "*.tex" --no-glb   # textures only
python tmdump.py RKA.NGP -o dump                       # one model (+ its .TEX/.RTX)
python tmdump.py a.iso b.iso -o dump --save-batch my.json  # save a batch
python tmdump.py --batch my.json                       # run a saved batch
```

| Option | Meaning |
|---|---|
| `-o, --out DIR` | output folder |
| `-j, --jobs N` | parallel jobs |
| `--single-folder` | all inputs into one folder, as one job |
| `--redo` | process jobs again even if already done |
| `--stop-on-error` | stop at the first failed job |
| `--include PAT` / `--exclude PAT` | file filters (repeatable) |
| `--no-glb` / `--no-textures` / `--no-sounds` | skip a kind of output |
| `--rate HZ` | sample rate for headerless sound banks |
| `--batch FILE` / `--save-batch FILE` | load / save a batch `.json` |

The modding functions are in `tmmod.py` and can be called from Python:

```python
import tmmod
tf = tmmod.TexFile(open('DOCKS.TEX','rb').read())
```

---

## Output folder layout

```
Output/
├─ batch_summary.json          every job: status, counts, time, errors
└─ <job name>/
   ├─ models/      .glb files (textures embedded)
   ├─ textures/    .png files, one folder per .TEX
   ├─ sounds/      .wav files
   ├─ raw/         every file unpacked from .BDD archives / IE-compressed files, untouched
   ├─ _unhandled/  files that were not converted (listed in report.txt)
   └─ report.txt   counts + list of unhandled files with their first bytes
```

**Texture file names**
- Head-On: `0042_128x128_8bit_0012f40.png` = index, size, bit depth, position in the `.TEX`.
- Black: `slot0011_128x128_8bit.png` = the texture slot the models refer to.
- `_mip` marks smaller mipmap levels.

**Model node layout**

| Game | Nodes |
|---|---|
| Head-On / Harbor City levels | `Level` holds the world geometry in place. `Props_unplaced` holds cars, crates and poles that the game positions at runtime; they are lined up beside the level. |
| Twisted Metal: Black vehicles | One node per texture slot (`slot_NNN`), so effect layers can be hidden. |
| Twisted Metal: Black levels | `Level`, as above. |

---

## Supported file formats

| File | Game | Contents | Read | Write |
|---|---|---|---|---|
| `.BDD` | Head-On / Harbor City | archive of 44-byte entries: name, extension, offset, size, timestamp | ✔ | ✔ rebuild |
| `.TEX` | both | PS2 GS texture uploads: 4/8/32-bit, mipmaps. Head-On packs paletted data as 32-bit, swizzled; Black stores it linear. | ✔ | ✔ |
| `.RTX` | Black | texture palettes (16 / 256 colours), plus extra textures | ✔ | ✔ |
| `.NGP` | both | geometry as PS2 VIF packets: triangle strips, UVs, normals, materials | ✔ | ✔ positions, UVs, textures |
| `IE\x03\x04` files | Black | zip-style deflate compression with a renamed signature | ✔ | ✔ |
| `.VAG`, `.ADS`, `.VB`/`.BD` | both | PS-ADPCM / PCM sound | ✔ | – |
| `.ISO` | both | ISO 9660 disc image | ✔ | ✔ patch / build |
| `.PTR .PTS .GPS .FPT .PKP .SPT .VPT .HLI .MDR` | both | gameplay data (paths, spawns, pickups, AI…) | copied raw | – |

---

## Known limits

- **Animations** are not decoded yet; no animation format has been identified. Files that look like animation data are listed in `report.txt`.
- **Head-On props** are not placed at their in-game positions; the instance table isn't decoded yet.
- **Black vehicle effect shells:** car files also contain the freeze-ice shell, afterburner flames and damage layers. Translucent ones are exported as transparent. The ice shell is opaque, so hide its `slot_NNN` node in Blender.
- **Head-On positions** are 16-bit per object; very large edits are clamped.
- **Normals** are not recalculated when importing edited geometry. Small edits are fine.
- **Geometry topology** can't change: you can't add or delete vertices.
- **Some Head-On level surfaces** use textures from a shared game file rather than the level's own `.TEX`; they show as flat grey.
- **ISO build (B)** gives files new sector numbers. Use patch mode (A) for games that read files by sector.
- **Real-disc testing:** ISO patching and building have been tested on test images, not yet on a full retail disc. Keep backups.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Nothing happens when double-clicking the `.bat` | Python isn't on PATH. Reinstall Python and tick **"Add python.exe to PATH"**. |
| `No module named tkinter` (Linux) | `sudo apt install python3-tk` |
| Black textures are greyscale | The `.RTX` palette file isn't next to the `.TEX`. Keep `NAME.NGP`, `NAME.TEX` and `NAME.RTX` together. |
| Black model is untextured | Same as above: the model needs its `.TEX` and `.RTX`. |
| "No vertex ids found" on import | Export with **Export editable .glb**, and keep the second UV map (`UVMap.001`) when exporting from Blender. |
| Edited vertices land in the wrong place | Edit in **Edit Mode**; Object Mode transforms are ignored. Don't add, delete or merge vertices. |
| Sound plays too fast or slow | Change **Bank sample rate** (22050 / 32000 / 44100). |
| Game can't find a modified file on the patched ISO | The file grew and was moved. Make it the same size or smaller than the original. |
| A whole category is missing from the output | Check the **File filters** and the **Export** checkboxes. |
| Something failed | See the **Log** tab and `report.txt`; unconverted files are in `_unhandled/`. |

---

## Files in this package

| File | Purpose |
|---|---|
| `Start GUI (Windows).bat` | Windows launcher (installs requirements on first run) |
| `Start GUI (Mac-Linux).command` | macOS / Linux launcher |
| `tmdump_gui.py` | the GUI |
| `modtab.py` | the Mod tools tab |
| `tmdump.py` | dumping engine + command line |
| `tmmod.py` | modding engine: textures, models, archives, ISO |
| `requirements.txt` | `numpy`, `pillow` |
| `README.md` | this file |

---

**Always keep backups of your original game files.**
