<p align="center">
  <a href="https://github.com/MKIT-Original"><img src="assets/channel_logo.png" alt="MKIT Channel Logo" width="140"></a>
</p>

<p align="center">
  <img src="assets/banner.png" alt="MKIT G-PREVIEW" width="100%">
</p>

# MKIT G-PREVIEW

📌 **G-code thumbnail preview for the stock Creality Ender-3 S1 screen — OrcaSlicer post-processing, no Python installation required**

<p align="center">
  <img src="assets/screen_preview.jpg" alt="the preview as rendered on the printer screen" width="30%">
  &nbsp;&nbsp;
  <img src="assets/test_gcode_preview.jpg" alt="the 200x200 JPEG embedded in the repo test G-code" width="30%">
</p>
<p align="center"><i>↑ left: what the printer screen shows · right: the exact JPEG inside the repo test G-code file</i></p>

<!-- YouTube section — uncomment when the video is published
* * *

[![YouTube Logo](https://cdn.simpleicons.org/youtube/FF0000)](https://youtu.be/DGnY1bNK8ow)

**🔴 Watch the Video 🔴**

* * *
-->

* * *

## 📝 Project Description

The **stock Creality firmware** (V3.x, from 2.0.8.28 onward) can show a 200×200 JPEG preview of your print **on the printer's own screen** — but only if the G-code contains the preview in Creality's private format:

```gcode
; jpg begin 200*200 <len> 3 197 240
; <base64 JPEG>
; jpg end
```

**OrcaSlicer** writes different thumbnail blocks (`; thumbnail begin 300x300 …` / `; png begin 48*48 …`), so the stock screen ignores them.

**MKIT G-PREVIEW** is a post-processing script that runs right after slicing and converts *any* slicer thumbnail into the exact block the stock screen expects — automatically, every time you export.

## ✨ Key Features

- 🔹🚫 **No Python installation** — portable Python 3.12 + Pillow bundled in one 18 MB zip
- 🔹🖐 **Does not touch your G-code** — only the image block is replaced; everything else stays **byte-for-byte identical**
- 🔹➕ **Metadata added only if missing** (`;FLAVOR:` `;TIME:` `;Filament used:` `;Layer height:` `;MINZ:` `;MAXZ:`) — never overwrites slicer lines
- 🔹🧮 **Correct MAXZ** — computed from `total layers × layer height` → fixes the *stray number floating over the fan/Z-offset area*
- 🔹⬛ **Black background** — PNG transparency is flattened onto black for maximum contrast
- 🔹🔍 **Auto center-crop** — small models fill the whole screen
- 🔹🔁 **Understands all common slicer thumbnail blocks** — Orca (`thumbnail begin`, `png begin`), Creality Print, Prusa/SuperSlicer (`thumbnail_JPG/PNG`), Cura
- 🔹🛡 **Slicer-safe** — no interactive input; errors go to stderr and never freeze the export

## ⚙️ Project Details

| Parameter | Specification |
| :-- | :-- |
| 🖼 Output format | `; jpg begin 200*200 <len> 3 197 240` (stock Creality screen) |
| 🎨 Background | Black (0,0,0) |
| 📦 Image size | ~5 KB JPEG q95 (limit 20 KB) |
| 🧰 Bundle | Python 3.12.10 (embeddable) + Pillow 13.0.0 + launcher `.bat` — 161 files |
| 🧠 Script policy | only-image-changes (v5) |
| 🔪 Slicer | OrcaSlicer (tested 7.3.x) — also works with Prusa/Cura blocks |
| 🖥 OS | Windows (portable, no admin, no installer) |

## 📦 Repository Layout

```
├── mkit_g-preview.py         # the script — single file, well-commented
├── MKIT_G-PREVIEW.zip        # portable bundle: everything needed, zero installs
├── MKIT_G-PREVIEW_test.gcode # demo file with a working 200*200 block — flash to SD and try!
├── assets/                  # banner, real screen preview, channel logo, gallery
└── docs/                    # illustrated install guide
```

## 🔧 Install — Bundle route (no Python needed)

1. **Download** `MKIT_G-PREVIEW.zip` from [Releases](../../releases) (or this repo).
2. **Extract** into your OrcaSlicer settings folder:
   `Win + R` → `%AppData%` → open the `OrcaSlicer` folder → move the extracted `MKIT_G-PREVIEW` folder inside, so the final path is `...\OrcaSlicer\MKIT_G-PREVIEW\` — you should see `python.exe`, `mkit_g-preview.py`, `mkit_g-preview.bat`, `PIL\` **directly** inside (no nested folder).
3. In **OrcaSlicer**: `Process → Others → Advanced ✓ → Post-processing Scripts` → paste **(right-click `mkit_g-preview.bat` → *Copy as path* — never type it by hand!)**:
   ```
   "C:\Users\<YOUR-USERNAME>\AppData\Roaming\OrcaSlicer\MKIT_G-PREVIEW\mkit_g-preview.bat" "{output_path}"
   ```
4. Keep the printer thumbnail setting as-is: `48x48/PNG, 300x300/PNG`.
5. Slice → Export → **first line of the file must be** `; jpg begin 200*200 … 240` → copy to the **front** SD slot (≤ 8 GB, FAT32) → tap the file → black-background preview ✅

## 🐍 Install — Python route (if you already have Python)

The single-file script `mkit_g-preview.py` is self-contained — you don't need the bundle:

```bash
pip install Pillow
```

Then point OrcaSlicer's Post-processing box at your interpreter and the script:

```
"C:\path\to\python.exe" "C:\path\to\mkit_g-preview.py" "{output_path}"
```

(On Linux/macOS the same command works with `/usr/bin/python3`.)

## 🖥 Supported Printers

| Printer | Stock firmware | Works? |
|---|---|---|
| **Ender-3 S1** (HWv24S1_301, F401) | ≥ V3.0.x | ✅ tested by the author |
| Ender-3 S1 Pro / S1 Plus | ≥ 2.0.8.28F4 | ✅ same format |
| Ender 3 V2 (DWIN screen) | mriscoc Professional only | ⚠️ edit `OUT_W, OUT_H = 230, 180` in the script |
| Ender 3 / Ender 3 Pro (pixel LCD) | any | ❌ |
| Any printer running Klipper | — | ❌ (DACAI screen dies) |
| K1 / V3 SE / KE | — | ❌ different architecture |

**General rules:** print from the printer's own SD card (files sent via OctoPrint may lose the block), keep filenames ASCII-only, image must stay < 20 KB (this script outputs ~5 KB).

## 🔬 How it works

```
Orca gcode ──► find largest thumbnail block ──► decode base64 payload (PNG/JPEG auto)
           ──► flatten alpha → black ──► center-crop square ──► resize 200×200 (LANCZOS+DETAIL)
           ──► JPEG q95 ──► ; jpg begin 200*200 <len> 3 197 240
           ──► append only-missing display metadata (FLAVOR/TIME/Filament used/Layer height/MINZ/MAXZ)
           ──► everything else byte-for-byte untouched
```

## 🏆 Project Result

The part you see in this README (the orange duct) was printed with the help of this preview — here is the full story in pictures: disassembly, the printed duct parts, installation and the preview on the printer screen.

<p align="center">
  <img src="assets/result/r1_nozzle_before.jpg" width="30%" alt="hotend before — old duct removed">
  &nbsp;
  <img src="assets/result/r2_nozzle_closeup.jpg" width="30%" alt="nozzle closeup">
  &nbsp;
  <img src="assets/result/r3_hotend_top.jpg" width="30%" alt="hotend top view">
</p>

*Hotend with the old fan duct removed — close-up of the nozzle area.*

<p align="center">
  <img src="assets/result/r7_printed_pair.jpg" width="30%" alt="printed duct parts — pair">
  &nbsp;
  <img src="assets/result/r8_parts_screws.jpg" width="30%" alt="printed parts with screws">
</p>

*The duct printed with this exact G-code (preview confirmed on the screen first) — parts fresh off the bed with the mounting screws.*

<p align="center">
  <img src="assets/result/r9_fan_duct_rear.jpg" width="30%" alt="fan with printed duct — rear">
  &nbsp;
  <img src="assets/result/r10_fan_duct_installed.jpg" width="30%" alt="fan + duct installed">
</p>

*Assembling the fan into the new duct and mounting it back on the hotend.*

<p align="center">
  <b>BEFORE FIX</b>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>AFTER FIX</b><br>
  <img src="assets/result/before_fix.gif" width="240" alt="before fix — scrolling the file list">
  &nbsp;&nbsp;
  <img src="assets/result/after_fix.gif" width="240" alt="after fix — tapping the file shows the preview right away">
</p>

*Left (before fix): scrolling through the file list — every file carries its own model preview with estimated time, filament and layer info (even the preview-only dummy file with 0 stats). Right (after fix): tapping the file shows the preview right away and the orange duct gets confirmed with 1h29m / 1.89m — generated 100% by MKIT G-PREVIEW from OrcaSlicer G-code.*

## 🛠 Troubleshooting

| Symptom | Fix |
|---|---|
| Orca: "The configured post-processing script does not exist" | The path was typed by hand and is wrong (e.g. wrong Windows username) — use **Copy as path**; check there is no nested `MKIT_G-PREVIEW\MKIT_G-PREVIEW` folder |
| `NO-THUMBNAIL` message | Enable printer thumbnails in Orca (`48x48/PNG, 300x300/PNG`) |
| Preview shows but a stray number floats over fan/Z-offset | Wrong/missing MAXZ — use bundle ≥ v5 (MAXZ auto-computed) |
| Garbled screen / weird font | Screen unit needs the Creality display update (`firmware.zlib` via front µSD slot, ≤ 8 GB FAT32) |
| SD card not reading | ≤ 8 GB, FAT32, **front** slot only |

## 📸 Setup Gallery — step by step

Screenshots taken on Windows 11 + OrcaSlicer 7.3.x. Move paths only with **Copy as path** — never type anything by hand. *(In the screenshots the Windows username is replaced with `<YOUR-USERNAME>`.)*

### 1️⃣ Extract the zip

<p align="center">
  <img src="assets/gallery/01_zip_icon.png" width="64" alt="MKIT_G-PREVIEW.zip">
  &nbsp;&nbsp;&nbsp;
  <img src="assets/gallery/01_extract_zip.png" width="420" alt="Extract with WinRAR">
</p>

Right-click `MKIT_G-PREVIEW.zip` → **WinRAR** → **`Extract to "MKIT_G-PREVIEW\"`**. Everything lands in one tidy folder with the same name.
⚠️ Inside the extracted folder you must see `python.exe`, `mkit_g-preview.bat` and `PIL` **directly**; if there is another folder with the same name inside, move its contents one level up.

### 2️⃣ Open the OrcaSlicer settings folder

<p align="center">
  <img src="assets/gallery/02_run_appdata.png" width="300" alt="Win+R %AppData%">
</p>

Press **`Win + R`** → type **`%AppData%`** → OK. This shortcut takes you straight to your Windows settings folders — no need to type your username anywhere.

### 3️⃣ Copy the launcher path

<p align="center">
  <img src="assets/gallery/04_copy_as_path.png" width="420" alt="Copy as path">
</p>

Inside the extracted `MKIT_G-PREVIEW` folder, right-click the **`mkit_g-preview`** file (the `.bat`) → **`Copy as path`** (or `Ctrl+Shift+C`). This puts the exact full path on your clipboard — no typos, no wrong username.

### 4️⃣ Move the folder into OrcaSlicer

<p align="center">
  <img src="assets/gallery/03_folder_icon.png" width="44" alt="OrcaSlicer folder">
  &nbsp;&nbsp;&nbsp;
  <img src="assets/gallery/03_orcaslicer_folder.png" width="360" alt="MKIT_G-PREVIEW inside the OrcaSlicer folder">
</p>

In `%AppData%` open the **`OrcaSlicer`** folder (real folder list above) and move the extracted `MKIT_G-PREVIEW` folder into it (copy/paste). The final path must be:
`C:\Users\<YOUR-USERNAME>\AppData\Roaming\OrcaSlicer\MKIT_G-PREVIEW`

### 5️⃣ Paste into OrcaSlicer

<p align="center">
  <img src="assets/gallery/05_orca_postprocessing.png" width="850" alt="Orca post-processing scripts">
</p>

In Orca: **Process** tab → **`Others`** sub-tab (red circle) → **`Post-processing Scripts`** (red box) → paste the copied path into the text box and add `{output_path}` next to it. The final line must be:
```
"C:\Users\<YOUR-USERNAME>\AppData\Roaming\OrcaSlicer\MKIT_G-PREVIEW\mkit_g-preview.bat" "{output_path}"
```
⚠️ If Orca says *"The configured post-processing script does not exist"* after slicing, the path was typed by hand — take it again with **Copy as path** (step 3).

### 6️⃣ Printer thumbnail setting

<p align="center">
  <img src="assets/gallery/06_printer_thumbnails.png" width="620" alt="Printer settings — G-code thumbnails">
</p>

Open **Printer settings** → **Basic information** tab (pencil icon on the printer profile) → scroll to **Advanced** → make sure **G-code thumbnails** reads **`48x48/PNG, 300x300/PNG`**. Keep this exactly as-is — the script understands both blocks and outputs the stock-format 200×200 image.

### ✅ Result

<p align="center">
  <img src="assets/screen_preview.jpg" width="260" alt="result on printer screen">
</p>

Slice → Export → the first line of the file must be `; jpg begin 200*200 … 240` → put the file on the SD card (front slot, ≤ 8 GB / FAT32) → tap it on the printer screen → the black-background preview above 🎉


## 📄 License

GPL-3.0 — see [LICENSE](LICENSE).

---

<hr style="border:0.5px solid #eee; margin:30px 0;"/>
<p align="center">
  <a href="https://www.youtube.com/c/Mkitt">
    <img src="https://cdn.simpleicons.org/youtube/FF0000" width="45" style="background:white;border-radius:50%;padding:8px;" />
  </a>
  &nbsp;&nbsp;
  <a href="https://www.instagram.com/mkit.offcial">
    <img src="https://cdn.simpleicons.org/instagram/E4405F" width="45" style="background:white;border-radius:50%;padding:8px;" />
  </a>
  &nbsp;&nbsp;
  <a href="https://t.me/Mkit_ORG">
    <img src="https://cdn.simpleicons.org/telegram/2CA5E0" width="45" style="background:white;border-radius:50%;padding:8px;" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/MKIT-Original">
    <img src="https://cdn.simpleicons.org/github/ffffff" width="45" style="background:#181717;border-radius:50%;padding:8px;" />
  </a>
  &nbsp;&nbsp;
  <a href="https://pin.it/6VjUmu5kY">
    <img src="https://cdn.simpleicons.org/pinterest/E60023" width="45" style="background:white;border-radius:50%;padding:8px;" />
  </a>
</p>

<p align="center"><b>MKIT G-PREVIEW</b> — Part of the MKIT projects · Made with ♥ for the Ender-3 S1 family</p>
