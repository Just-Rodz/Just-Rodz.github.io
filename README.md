# JUST-RODZ // THIRD WORLDS ARCHIVE ⚡

Digital media archive, creative computational art showcase, and brutalist web portfolio for **[Just-Rodz](https://github.com/Just-Rodz)**.

Designed with an aesthetic directly inspired by **[thirdworlds.net](https://thirdworlds.net/)** (the official web vault and vanity imprint for Death Grips).

🌐 **Target GitHub Pages URL**: `https://just-rodz.github.io`  
🔗 **GitHub Profile**: [github.com/Just-Rodz](https://github.com/Just-Rodz)

---

## 👁️ Visual & Aesthetic Philosophy (Third Worlds DNA)

1. **Digital Brutalism & Raw Utility**:
   - **Absolute Pitch Black (`#000000`)**: Deep void background eliminating all corporate gradients, rounded cards, and blurred drop shadows.
   - **Monospaced System Hierarchy**: System and web-safe monospaced fonts (`Courier New`, `Monaco`, `monospace`) with deliberate wide character tracking (`letter-spacing: 0.18em`).
   - **Zero Border-Radius**: Crisp, sharp, 90-degree angular borders (`border: 1px solid #1e1e1e` / `#ffffff`) across all cards, containers, buttons, and tables.
   - **Inverted Hover Reactions**: High-contrast instant inverted states (`background: #ffffff; color: #000000;`) for immediate tactile tactile feedback.

2. **Esoteric & Industrial Motifs**:
   - **Geometric Serpentine Sigil**: Handcrafted SVG seal honoring the iconic Third Worlds Ouroboros / Orphic Egg emblem.
   - **Toggleable CRT Scanlines**: Authentic retro-tube rasterization scanlines with subtle flicker (`[ CRT: ON/OFF ]`).
   - **Tactile Web Audio Synthesizer**: Built-in micro-frequency square/sine oscillator for mechanical click feedback on interaction (`[ AUDIO: ON/OFF ]`).
   - **Instant Color Inversion**: Dynamic negative inversion filter switch (`[ INVERT ]`).
   - **UNIX / FTP Directory Browser**: Filterable live file index table with UNIX permissions, byte counts, and direct asset triggers.

---

## 📁 Repository Structure & Assets

```text
├── index.html         # Hand-crafted brutalist HTML5 semantic document
├── style.css          # Third Worlds inspired monospaced design system
├── script.js          # Web Audio synthesizer, CRT controller, modal lightbox & filter
├── 1.frog (1).png     # JR-01 // Surreal Frog Composition (5.48 MB)
├── 2. fish.png        # JR-02 // Aquatic Bioluminescence Study (948 KB)
├── 3. figure.png      # JR-03 // Silhouette Monochrome Form (840 KB)
├── 4. hector.png      # JR-04 // Hector Entity Specimen (8.05 MB)
├── 5. candle.png      # JR-05 // Candle Oblivion Radiance (7.42 MB)
├── 6. acro.png        # JR-06 // Acro Temporal Velocity Study (7.53 MB)
├── images/
│   └── demo.png       # JR-00 // Archival Benchmark Calibration Pattern
└── README.md          # Archival documentation & deployment protocol
```

---

## 🚀 How to Publish to GitHub Pages (`Just-Rodz.github.io`)

### Option A: Publishing as your Primary User Site (`https://just-rodz.github.io`)

This is the standard GitHub Pages configuration where your site lives at your root domain `https://just-rodz.github.io`.

#### Step 1: Create the Repository on GitHub
1. Open your browser and go to [github.com/new](https://github.com/new).
2. Set the **Repository name** to exactly:
   ```
   Just-Rodz.github.io
   ```
3. Set the repository to **Public**.
4. Leave "Add a README file" unchecked (since you already have this repository ready).
5. Click **Create repository**.

#### Step 2: Push your Files via Git CLI

Open your terminal or PowerShell inside this project folder:

```bash
# 1. Initialize git
git init
git checkout -b main

# 2. Stage all files
git add .
git commit -m "feat: launch Just-Rodz third worlds archive"

# 3. Link remote and push
git remote add origin https://github.com/Just-Rodz/Just-Rodz.github.io.git
git push -u origin main
```

*(Alternatively, if you prefer the GitHub Desktop app or GitHub's web interface, simply drag and drop the project files directly into the repository via "Upload files".)*

#### Step 3: Activate GitHub Pages
1. Go to your repository on GitHub: `https://github.com/Just-Rodz/Just-Rodz.github.io`.
2. Click **Settings** (gear icon) &rarr; **Pages** (in the left sidebar).
3. Under **Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main`
   - **Folder**: `/(root)`
4. Click **Save**.
5. Within 1–2 minutes, your website will be live at:
   👉 **`https://just-rodz.github.io/`**

---

### Option B: Publishing as a Project Repository Page

If you want this site inside a sub-project repository (e.g. `https://github.com/Just-Rodz/thirdworlds-portfolio`):

1. Create a repository named `thirdworlds-portfolio` (or your chosen name) at [github.com/new](https://github.com/new).
2. Push your files:
   ```bash
   git init
   git checkout -b main
   git add .
   git commit -m "feat: initial commit"
   git remote add origin https://github.com/Just-Rodz/thirdworlds-portfolio.git
   git push -u origin main
   ```
3. In **Settings** &rarr; **Pages**, select branch `main` and folder `/(root)`, then save.
4. Your site will be live at:  
   👉 **`https://just-rodz.github.io/thirdworlds-portfolio/`**

---

## 🛠️ Verification & Testing

To preview locally before pushing:
- Double click `index.html` to open it in any modern browser (Chrome, Edge, Firefox, Safari).
- Or run a local HTTP server:
  ```powershell
  python -m http.server 8000
  # Then open http://localhost:8000 in your browser
  ```

---

## 🔒 Attribution & Creed
- **Curated By**: [Just-Rodz](https://github.com/Just-Rodz)
- **Visual Reference**: [thirdworlds.net](https://thirdworlds.net) (Death Grips)
- **License**: MIT / Creative Commons (Attribution-NonCommercial)
