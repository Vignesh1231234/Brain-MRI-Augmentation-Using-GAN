<!-- readme-polish:start -->
<p align="center">
  <img src="assets/readme-polish-banner.svg" alt="Animated Brain-MRI-Augmentation-Using-GAN project banner" width="100%">
</p>
<p align="center">
  <a href="https://github.com/Vignesh1231234/Brain-MRI-Augmentation-Using-GAN"><img alt="GitHub repo" src="https://img.shields.io/badge/GitHub-Vignesh1231234%2FBrain--MRI--Augmentation--Using--GAN-181717?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/Vignesh1231234/Brain-MRI-Augmentation-Using-GAN"><img alt="Default branch" src="https://img.shields.io/badge/branch-main-2ea44f?style=for-the-badge&logo=git&logoColor=white"></a>
  <a href="https://github.com/Vignesh1231234/Brain-MRI-Augmentation-Using-GAN"><img alt="Top language" src="https://img.shields.io/github/languages/top/Vignesh1231234/Brain-MRI-Augmentation-Using-GAN?style=for-the-badge"></a>
  <a href="https://github.com/Vignesh1231234/Brain-MRI-Augmentation-Using-GAN/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/Vignesh1231234/Brain-MRI-Augmentation-Using-GAN?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/Vignesh1231234/Brain-MRI-Augmentation-Using-GAN/forks"><img alt="Forks" src="https://img.shields.io/github/forks/Vignesh1231234/Brain-MRI-Augmentation-Using-GAN?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/Vignesh1231234/Brain-MRI-Augmentation-Using-GAN/issues"><img alt="Issues" src="https://img.shields.io/github/issues/Vignesh1231234/Brain-MRI-Augmentation-Using-GAN?style=for-the-badge&logo=github"></a>
  <a href="https://github.com/Vignesh1231234/Brain-MRI-Augmentation-Using-GAN/commits"><img alt="Last commit" src="https://img.shields.io/github/last-commit/Vignesh1231234/Brain-MRI-Augmentation-Using-GAN?style=for-the-badge&logo=github"></a>

</p>

## 🎬 Project showcase

<p align="center"><img src="Brain-MRI-Augmentation-Using-GAN-main/generated.png" alt="Brain-MRI-Augmentation-Using-GAN project screenshot" width="100%"></p>

_Media above is real content already in this repository; no fake screenshots or recordings were generated._

<!-- readme-polish:end -->

MRI Image Integration & Processing System
A Python-based system to read, process, and integrate MRI scan data in
DICOM format. Built as an independent project to explore healthcare /
medical imaging applications of software engineering.
Stack: Python · DICOM (`pydicom`) · NumPy/SciPy · Pillow · Matplotlib
What it does
DICOM integration (`src/dicom\_loader.py`)
Reads single `.dcm` files or an entire series from a directory,
stitches slices into a 3D volume (ordered by instance number /
slice location), and extracts key metadata (patient, modality,
pixel spacing, slice thickness, etc.).
Core image processing (`src/image\_processor.py`)
Normalization & radiology-style windowing (window center/width)
Gaussian and median denoising filters
Unsharp-mask sharpening
Sobel edge detection
Histogram equalization for contrast enhancement
All operations work on single slices or full 3D volumes
File-format conversion (`src/format\_converter.py`)
Converts DICOM pixel data to PNG/JPEG, batch-converts full series,
and can compile a series into an animated GIF for quick review.
Scan visualization (`src/visualizer.py`)
Saves single-slice views, before/after processing comparisons,
intensity histograms, and full-series montages as image files
(headless — no display required).
Pipeline entry point (`src/main.py`)
Runs the full flow: load → process → convert → visualize.
Setup
```bash
pip install -r requirements.txt
```
Demo data
Real MRI DICOM data isn't included, so a synthetic (but structurally
realistic) brain-MRI series can be generated for testing/demos:
```bash
python sample\_data/generate\_sample\_dicom.py
```
This writes 12 synthetic slices to `sample\_data/synthetic\_series/`.
Running the pipeline
```bash
cd src
python main.py --input ../sample\_data/synthetic\_series --output ../output
```
Outputs written to `output/`:
`png\_slices/` — every slice converted to PNG
`series\_review.gif` — animated scroll through the series
`01\_original.png` — a representative slice
`02\_processing\_comparison.png` — original vs. windowed / denoised /
sharpened / edge-detected / equalized
`03\_histogram.png` — pixel intensity distribution
`04\_series\_montage.png` — grid view of the whole series
Project structure
```
mri\_project/
├── README.md
├── requirements.txt
├── src/
│   ├── dicom\_loader.py
│   ├── image\_processor.py
│   ├── format\_converter.py
│   ├── visualizer.py
│   └── main.py
└── sample\_data/
    └── generate\_sample\_dicom.py
```
Using your own DICOM data
Point `--input` at any directory of `.dcm` files (e.g. an exported
series from a PACS system or public dataset like TCIA). No code
changes needed — `DicomLoader.load\_series` sorts and stacks whatever
valid DICOM files it finds.
Notes
This is an educational/portfolio project, not a clinical or
diagnostic tool. The synthetic data generator exists purely so the
pipeline can be demoed without real patient data.

<!-- readme-detail:start -->
## 🧩 Detailed project map

<table>
  <tr>
    <td width="42%" align="center">
      <img src="assets/readme-polish-banner.svg" alt="Animated Brain-MRI-Augmentation-Using-GAN project banner" width="100%">
    </td>
    <td width="58%" valign="middle">
      <h3>Brain-MRI-Augmentation-Using-GAN</h3>
      <p><b>GitHub repo:</b> <a href="https://github.com/Vignesh1231234/Brain-MRI-Augmentation-Using-GAN">Vignesh1231234/Brain-MRI-Augmentation-Using-GAN</a><br><b>Default branch:</b> <code>main</code></p>
      <p>This section is generated from <b>real repository contents</b>; no fake screenshots, videos, tests, licenses, or commands are added.</p>
    </td>
  </tr>
</table>

### 🔎 What to inspect first

**README files found**
- `README.md`

**Source / docs / asset directories found**
- `assets`

**Build / project manifests found**
- _None found in this repo._

**License files found**
- _None found in this repo._

### 🎬 Photos, videos, and animation

**Generated animation**
- `assets/readme-polish-banner.svg` — GitHub-safe animated SVG banner, with `prefers-reduced-motion` support.

**Real project photos / videos already in the repo** (1 found)
- `Brain-MRI-Augmentation-Using-GAN-main/generated.png`

**Rule:** real attached photos/videos are referenced only when present; repos without source media keep a “add real screenshot/recording” note instead of fabricated media.

### 🚀 Review flow

1. Start with this repo's original **README.md** and `docs/`.
2. Inspect the actual source/manifests listed above.
3. Use the repo's own documented install / build / test commands; nothing here invents commands.
4. Check `git diff`, run tests, and review media paths before publishing.

### ✅ Review checklist

- [ ] README stays accurate after adding badges/media/animation
- [ ] No fake screenshots, recordings, CI status, license, or install commands
- [ ] Real photos/videos are committed in-repo and linked with working relative paths
- [ ] Animated SVG is valid XML and respects `prefers-reduced-motion`
- [ ] `git diff --check` is clean
<!-- readme-detail:end -->
