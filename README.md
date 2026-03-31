# 🕰️ Lens & Logic — Vehicle Through Time

**Event:** Lens & Logic Hackathon  
**Theme:** Past · Present · Future  
**Team Size:** 1–2 Members

---

## 📸 Concept

A photograph of a modern car is taken in the present. Using only code, the image is algorithmically transformed into two alternate realities:

- **Past (1920s)** — What would this car have looked like as a vehicle from the 1920s? The silhouette is reshaped into a tall boxy Model-T era body, the surface is treated with an oil-paint engraving aesthetic, and period-accurate details (spoke wheels, brass carriage lamps, vertical grille slats, running boards) are drawn on top.
- **Future (2060s)** — What will this car look like in 2060? The silhouette is warped into an ultra-low aerodynamic wedge, the surface becomes a chrome-desaturated holographic render, and concept EV details (disc turbine wheels, neon underbody glow, panoramic canopy, LiDAR dome, HUD brackets) are applied.

> No Photoshop. No Lightroom. No Generative AI. Every pixel transformation is pure code.

---

## 🖼️ Output

| Past (1920s) | Present | Future (2060s) |
|:---:|:---:|:---:|
| ![Past](past_1920s.jpg) | ![Present](present.jpg) | ![Future](future_2060s.jpg) |

---

## ⚙️ Algorithm & Logic

### Core Approach: Perspective Warp + Material Transformation

Previous approaches (overlaying cartoon drawings) failed because the modern car shape was always visible underneath. The v4 approach fixes this with a **3-stage pipeline**:

#### Stage 1 — Vehicle Detection
`cv2.grabCut()` separates the vehicle from the background using foreground/background segmentation. A Sobel edge pass on the lower region of the bounding box finds the precise ground line (where wheels contact the road).

#### Stage 2 — Era Silhouette Warp
`cv2.getPerspectiveTransform()` maps the actual car's pixel region to a new set of destination corners that match the era's silhouette proportions:

- **Past:** Destination quad raises the roof by ~18%, keeps the bonnet lower than the cab (authentic Model-T side-profile), and narrows the body slightly.
- **Future:** Destination quad drops the front nose dramatically (~42% of body height) and flattens the rear roofline — producing the classic drag-zero aerodynamic wedge seen in modern EV concept designs.

The car's real surface textures, reflections, and lighting transfer into the new shape — giving the result physical depth that a pure drawing cannot achieve.

#### Stage 3 — Material + Background Processing

**Past pipeline:**
1. Background: Gaussian blur → 4× downscale + upscale (resolution degradation) → sepia matrix → paper grain (multi-octave Gaussian noise) → halftone dot simulation → film grain
2. Car region: Bilateral filter × 4 iterations (oil-paint approximation) → sepia pass → richer contrast
3. Blend: Soft mask from the warp destination polygon, blended at 85% warp / 15% background
4. Details layer: 12-spoke wooden wheels, twin brass carriage headlamps, vertical grille slats, running boards, bonnet louvres, windscreen frame, 3-pane side windows, brass trim lines
5. Finishes: Cross-hatch engraving, vignette, film scratches, period border, warm colour cast

**Future pipeline:**
1. Background: Desaturate (92%) → blue-shift (R crush, B lift) → heavy Gaussian blur (σ=10) → chromatic aberration (RGB channel offset) → scan-line overlay
2. Car region: Chrome desaturation (75% gray mix) → blue channel boost → unsharp mask sharpen
3. Blend: Soft mask at 90% warp / 10% background
4. Neon edge glow: `cv2.Canny()` edge map → Gaussian blur → neon cyan overlay
5. Details layer: Disc turbine wheels with 5-blade cutouts, multi-layer underbody glow, LED headlight ribbon, boomerang tail lights, panoramic canopy, active aero fin, LiDAR dome, HUD corner brackets, air intake vents
6. Finishes: Scan-lines, secondary chromatic aberration, cool vignette, HUD text overlay

---

## 🛠️ Tech Stack

| Library | Usage |
|---|---|
| `OpenCV (cv2)` | GrabCut segmentation, Sobel edge detection, perspective warp, bilateral filter, Canny edge detection, Gaussian blur, chromatic aberration |
| `Pillow (PIL)` | Image compositing, alpha channel blending, all drawing primitives (polygons, arcs, ellipses, lines), colour transforms |
| `NumPy` | Array operations, sepia matrix, halftone grid, paper texture noise, vignette mask, scan-line mask |

**No ML. No deep learning. No generative AI. No Photoshop.**

---

## 📁 Repository Structure

```
lens-and-logic/
├── present.jpg              # Original unedited source photograph (with EXIF intact)
├── past_1920s.jpg           # Output: 1920s transformation
├── future_2060s.jpg         # Output: 2060s transformation
├── comparison_strip.jpg     # Side-by-side strip of all three
├── lens_and_logic_v4.ipynb  # Source notebook (all code)
└── README.md                # This file
```

---

## 🚀 How to Run

### Option A — Google Colab
1. Open `lens_and_logic_v4.ipynb` in Colab
2. Run **Cell 1** (installs dependencies)
3. Run **Cell 2** — upload your vehicle photo when prompted
4. Run all remaining cells (Cells 3–13)

### Option B — Jupyter Notebook
1. Install dependencies:
   ```bash
   pip install pillow opencv-python numpy
   ```
2. Open `lens_and_logic_v4.ipynb`
3. In **Cell 3**, set `INPUT_PATH = 'your_photo.jpg'`
4. Run all cells (Kernel → Restart & Run All)

### Option C — Python script
```bash
pip install pillow opencv-python numpy
# Edit INPUT_PATH at the top of the script
python lens_and_logic_v4.py
```

**Output files:** `past_1920s.jpg`, `future_2060s.jpg`, `comparison_strip.jpg`

---

## 📋 Judging Criteria Alignment

### Artistic Merit
- The perspective warp changes the actual *shape* of the car, not just the filter — the past car reads as a 1920s vehicle and the future car reads as a 2060s concept EV
- Era-accurate hand-coded details (spoke wheels, brass lamps, neon glow, turbine discs) reinforce the visual concept
- The original photo's surface reflections and lighting bleed through both transformations, grounding the illustration in reality

### Technical Complexity
- Multi-stage pipeline: GrabCut segmentation → perspective warp → material transform → detail overlay → finishing passes
- All pixel transformations are hand-implemented: sepia matrix, halftone dot grid, oil-paint bilateral approximation, cross-hatch engraving, Canny neon glow, chromatic aberration, paper grain
- Coordinates for all era details (wheels, lamps, grilles, canopy) are derived algorithmically from the detected bounding box — no hard-coded positions, works on any car photo
- Clean, modular code: each stage is a separate function; pipelines (`make_past`, `make_future`) are readable step-by-step

---

## 📷 Photography Notes

- Camera: Kia Sonet (side profile, natural daylight)
- EXIF metadata preserved in `present.jpg`
- Photo taken during event hours (timestamp verifiable in metadata)

---

*Built for the Lens & Logic hackathon — where photography meets programming.*
