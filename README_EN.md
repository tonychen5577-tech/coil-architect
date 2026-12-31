<div align="center">

<p align="right">
  <b>README:</b>
  <a href="README.md"><b>🇬🇧 English</b></a> |
  <a href="README_CN.md">🇨🇳 简体中文</a>
  <br/>
  <b>📖 Online Manual (ansv.net):</b>
  <a href="https://ansv.net/manuals/coil-architect-pro/en">English</a> |
  <a href="https://ansv.net/manuals/coil-architect-pro/zh">简体中文</a> |
  <a href="https://ansv.net/manuals/coil-architect-pro/zh-tw">繁體中文</a> |
  <a href="https://ansv.net/manuals/coil-architect-pro/ja">日本語</a> |
  <a href="https://ansv.net/manuals/coil-architect-pro/ko">한국어</a> |
  <a href="https://ansv.net/manuals/coil-architect-pro/de">Deutsch</a>
</p>

<img src="docs/images/ansv_logo.png" alt="ANSV Official Logo" width="128" />

# ⚡ ANSV Coil-Architect Pro | Official User Manual
### Dedicated Micro-Coil Design & Electro-Thermal Simulation Workstation for Micro-Actuators, VCM, LRA & Precision Solenoids (2027)

[![Release](https://img.shields.io/badge/Release-2027-0284C7?style=flat-square&logo=github)](https://github.com/tonychen5577-tech/coil-architect/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0284C7?style=flat-square&logo=windows)](https://github.com/tonychen5577-tech/coil-architect)
[![License](https://img.shields.io/badge/License-Commercial%20%2F%207--Day%20Free%20Trial-059669?style=flat-square)](https://ansv.net)
[![Core](https://img.shields.io/badge/Core-Native%20Compiled-334155?style=flat-square)](https://ansv.net)
[![Official Site](https://img.shields.io/badge/Official%20Site-ansv.net-38BDF8?style=flat-square&logo=safari)](https://ansv.net)

<p align="center">
  <a href="https://apps.microsoft.com/detail/9NQHBW0QN2SV?hl=en-us&gl=US"><img src="https://get.microsoft.com/images/en-us%20dark.svg" height="46" alt="Get it from Microsoft" /></a>
</p>

<p align="center">
  <b>Purpose-built analytical solver for micro-coils—not a heavyweight general FEM suite. Enter cavity constraints and winding parameters to derive optimal winding layouts, thermal rise, and DFM clearance in milliseconds.</b>
</p>

</div>

---

## 1. Overview & Quick Start

### 1.1 Engineering Challenges Solved
In smartphone periscope telephoto modules, voice coil motors (VCM), linear resonant actuators (LRA), micro-solenoids, and acoustic voice coils, coil design is tightly constrained by **fixed mechanical cavities**, **driver IC voltage/current limits**, and **steady-state enamel thermal ratings**. Manual spreadsheets often miss tension necking, self-bonding enamel swell, and non-coplanar jumper build, while general 3D FEM tools require tens of minutes per geometry change.

**ANSV Coil-Architect Pro** combines analytical topology geometry with coupled electro-thermal models for **millisecond-level closed-form solving**: adjust any slider and watch the winding cross-section, outer envelope, cold/hot resistance, air-core inductance, temperature rise, and DFM verdict update live.

<p align="center">
  <img src="docs/images/en/main_ui_v11_preview.png" alt="Coil-Architect Pro Main Workspace" width="95%" />
  <br>
  <em>Fig. 1: ANSV Coil-Architect Pro Workstation — Inputs, 2D/3D Twin Views, and 16-Metric KPI Grid</em>
</p>

### 1.2 System Requirements & Installation
- **Operating System**: Windows 10 / Windows 11 (64-bit)
- **Hardware**: Intel Core i3 or higher / 4 GB RAM / 300 MB free disk space
- **Display Scaling**: Supports 1080p and 2K/4K HiDPI monitors (125% / 150% / 200% adaptive scaling)
- **Installation Options**:
  1. **Microsoft Store**: Search for `ANSV Coil-Architect Pro` for one-click installation and automatic updates.
  2. **Portable Edition**: Download from [GitHub Releases](https://github.com/tonychen5577-tech/coil-architect/releases) or [ansv.net](https://ansv.net), extract, and run `Coil-Architect-Pro.exe` directly (no Python installation required).
- **Desktop Shortcut**: On first launch, click **About** (top-right) → **Create Desktop Shortcut** to pin the app icon to your Windows desktop.

### 1.3 Top Toolbar & Global Preferences
All preferences are saved automatically and restored on every launch:
- **Project Name**: Enter your project code (default `Coil-Architect`), which propagates into `.ansvcoil` files, comparison matrices, and exported Excel report headers.
- **Sample Library**: Built-in reference presets for VCM, LRA, and micro-solenoid coils for instant onboarding.
- **Instant 6-Language Switcher**: Seamlessly switch between **简体中文, 繁體中文, English, 日本語, 한국어, and Deutsch** without restarting. The UI, dialogs, 2D/3D canvas annotations, and Excel reports update immediately while **preserving 100% of your active inputs**.
- **Light / Dark Theme Toggle**: Switch between Obsidian Dark and High-Contrast Light themes for lab or office environments.

---

## 2. Coil Topologies & Geometric Inputs

### 2.1 Four Supported Micro-Coil Topologies
Dedicated analytical geometry models are provided for the 4 most common micro-actuator coil shapes:

<p align="center">
  <img src="docs/images/coil_topologies_overview.png" alt="Four Micro-Coil Topologies" width="95%" />
  <br>
  <em>Fig. 2: Native Support for Four Industrial Micro-Coil Topologies</em>
</p>

| Topology | Typical Applications | Key Engineering Challenges Addressed |
| :--- | :--- | :--- |
| **Octagonal** | Flagship periscope VCM, ball/spring AF/OIS, prism tilt actuators | Computes both flat span (`ID1/OD1`) and 45° diagonal span (`ID2/OD2`) to prevent corner magnet interference. |
| **Racetrack** | Sensor-Shift OIS, X-axis LRA, ultra-thin speaker voice coils | Evaluates straight-side build and dynamic end-turn clearance under long-stroke reciprocating motion. |
| **Circular** | Micro proportional/pilot solenoid valves, automotive micro-relays, TWS drivers | Accurately models self-bonding enamel build-up (`OD`) and continuous-duty steady-state junction temperature. |
| **Arbitrary / Rect** | Prism tilt OIS, foldable hinge micro-motors, variable-aperture actuators | Enter CAD-measured inner perimeter (`C_in`) and reference envelope directly for non-standard cavities. |

### 2.2 Free Parameter Mode vs. DFM Limit Mode
- **DFM Limit Mode (Default ON)**: Specify cavity limits (`Max_X` / `Max_Y`), Z-height (`Max_Z`), driver compliance voltage, and enamel thermal class in the Process & DFM panel for real-time pass/fail checks.
- **Free Parameter Mode (DFM Limits Off)**: Disable DFM limits during early concept exploration to maximize turns or minimize resistance freely; a clear banner on the canvas indicates Free Mode.

### 2.3 Industrial Parameter Ranges & High-Precision Controls
- **Winding**: Axial turns **1 – 3,000 turns**; radial layers **0.5 – 300 layers** (supports half-layer lead transitions); supports **HCP Staggered** and **Orthogonal Grid** packing.
- **Geometry**: Inner length **0.2 – 500 mm**, inner width **0.1 – 300 mm**; bare wire diameter **0.0100 – 3.5000 mm** (4-decimal / 0.1 µm resolution).
- **Drive & Electrical**: Test current **0 – 20,000 mA (20 A)**, voltage limit **0.1 – 120 V**; unit resistance display down to **5 decimal places (0.00001 Ω/m)**.

---

## 3. Wire Selection, Flat/Square Wire & Incoming Inspection

### 3.1 ANSV Industrial Wire Catalog
Open the **ANSV Standard Wire Catalog** from the main window for fuzzy search and one-click locking of bare diameter, max outer diameter, 20℃ resistance per km, and length-to-mass ratio (km/kg):
1. **Standard Pure Copper** (69 gauges — ANSV measured production baseline);
2. **Oxygen-Free Copper (OFC)** (69 gauges — 101.7% IACS annealed OFC for ultra-low DCR with 100% outer-diameter compatibility);
3. **15% Copper-Clad Aluminum (CCAW)** (79 gauges — ~59% mass reduction for high-resonance voice coils & LRAs).

After selecting an ANSV copper wire, the main-window conductor conductivity dropdown remains unlocked so you can compare Standard Copper vs. OFC resistance and temperature rise in one click, while incompatible copper/aluminum switches are safely blocked.

### 3.2 Standard 1UEW vs. Self-Bonding 1UEW-SB & Dual-Baseline Mass Model
Self-bonding enamel (`Std Self-Bonding`) is enabled by default and can be switched freely to `Thin/Heavy Self-Bonding`, `Grade 0/1/2/3 Non-SB`, or manual OD:

| Aspect | Standard 1UEW (Non-SB) | Composite Self-Bonding 1UEW-SB (Default) |
| :--- | :--- | :--- |
| **Structure & Process** | Single polyurethane enamel coat; requires a plastic bobbin. | Inner UEW insulation + outer SB thermal/alcohol bond coat for bobbinless coils. |
| **Space & Mass** | Minimal OD build (~+0.003 mm); enamel is ~1% of total mass. | Larger cross-section (check narrow air-gap DFM); enamel/bond is 3%–5%+ of mass. |
| **Thermal Limit** | Governed by enamel class (155°C / 180°C, etc.). | Must also respect outer bond **re-softening temperature (130–170°C)**. |

- **Dual-Baseline Mass Decoupling**: Standard wire tables list km/kg for bare copper only. The solver integrates **bare copper mass** and **cured enamel/bond mass** separately using built-in cured resin densities (UEW, PEW, EIW, AIW, PIW, SB). Hover over the **Coil Mass** KPI card to inspect bare copper mass, enamel mass, percentage split, and finished km/kg.

### 3.3 Flat Wire & Square Wire Standards
Designed for high fill-factor periscope VCMs and flat actuators:
- **Orthogonal Matrix Packing (`N = i × j`)**: Strictly packs `i` radial layers by `j` axial turns, with **dual bare + over-enamel inputs**. Switching from round wire to square wire preserves dimensions for instant fill-factor and DCR comparison.
- **Automatic Corner Radius & `< 0.020 mm` Corner Thinning Warning**:
  - High-aspect-ratio flat wires (`W/H ≥ 2.5`) automatically use full-radius narrow edges (`R = H/2`); square and standard flat wires receive optimal leveling radii.
  - When `R < 0.020 mm`, surface tension thins the enamel at sharp corners and concentrates electric stress. The solver triggers a **Corner Thinning BDV Warning** using:

```math
\mathrm{BDV}_{\mathrm{eff}} = \mathrm{BDV}_{\mathrm{nom}} \times \max\left(0.40,\ \left(\frac{R}{0.020}\right)^{0.6}\right)
```

<p align="center">
  <img src="docs/images/en/flat_wire_huaye_standards_preview.png" alt="ANSV Standard Wire Catalog" width="95%" />
  <br>
  <em>Fig. 3: ANSV Industrial Wire Catalog — Pure Copper, OFC & CCAW Selection with Fuzzy Search</em>
</p>

### 3.4 Custom Wire Vendor Catalog & Bidirectional Conductivity Derivation
- **Vendor Presets & Personal Library**: Includes presets for **Elektrisola, Hengya, ANSV Standard, and Jingwei**, plus create, clone, edit, and batch import/export workflows.
- **Bidirectional Conductivity ↔ Resistance Derivation**: Uses unified metric units (`mm` / `m` / `kg` / `Ω/m`). Enter 20℃ measured Ω/m to derive true `% IACS` conductivity, or enter `% IACS` to compute theoretical Ω/m.

<p align="center">
  <img src="docs/images/en/custom_wire_catalog_dialog.png" alt="Custom Wire Vendor Catalog" width="95%" />
  <br>
  <em>Fig. 4: Custom Wire Vendor Catalog — Multi-Vendor Presets & 4/5-Decimal Precision</em>
</p>

<p align="center">
  <img src="docs/images/en/custom_wire_editor_dialog.png" alt="Custom Wire Editor" width="60%" />
  <br>
  <em>Fig. 5: Custom Wire Specification Editor — Bidirectional Ω/m & % IACS Derivation</em>
</p>

### 3.5 Incoming Wire Inspection & Reverse Verification
Open **Incoming Wire Inspection** from the toolbar to enter micrometer bare diameter, over-enamel OD, measured resistance per meter, or sample weight—instantly verifying actual enamel thickness and true copper conductivity before winding production coils.

---

## 4. 2D/3D Twin Views, DFM & Electro-Thermal Solving

### 4.1 Three Synchronized Engineering Views
The canvas provides three live-linked visualization tabs:
1. **2D Racetrack Outline (X-Y)**: Displays inner/outer coil contours, reference cavity boundaries, and single-side clearance.
2. **2D Section & Clearance (DFM)**:
   - Renders **ISO 129-compliant** dimension lines, datum symbols, and `Max_Z` height limit lines;
   - Supports **non-coplanar fractional-layer winding** with realistic staggered HCP/grid cross-sections and radial build `E`;
   - For **Octagonal** coils, switch between **Flat Sec** (`OD1`) and **Diag Sec** (`OD2` at 45°) in the top-right toggle.
3. **3D Oblique View (Y-Space)**: Isometric 3D coil solid inside the dashed `Max_X / Max_Y / Max_Z` assembly cage with explicit `ΔY` and `ΔZ` margins.

<p align="center">
  <img src="docs/images/en/verify_iso_section_view.png" alt="ISO 129 Section View" width="90%" />
  <br>
  <em>Fig. 6: ISO 129-Compliant 2D Section & DFM Clearance View</em>
</p>

<p align="center">
  <img src="docs/images/en/non_coplanar_winding_cross_section.png" alt="Non-Coplanar Winding Cross Section" width="95%" />
  <br>
  <em>Fig. 7: Non-Coplanar Fractional-Layer Winding Model & Micro Cross-Section</em>
</p>

### 4.2 16-Metric KPI Grid & Electro-Thermal Physics
- **Metrics**: Outer length/width/height (`OL` / `OW` / `F`), radial build `E`, total turns `N_tot`, mean length per turn `MLT`, total wire length `L_tot`, `R20`, ambient resistance `R_init`, coupled hot `DCR_hot`, Wheeler air-core inductance `L`, ampere-turns `AT`, required voltage `V_req`, Joule power `P`, coil mass `W`, wire & copper fill factors, steady-state temperature rise `ΔT`, and final temperature `T_final`.
- **Tension Necking & Tooltips**: Accounts for winding tension necking factor `η`; hover over any KPI card or input label to view its physical formula and engineering notes.

---

## 5. Scheme Comparison, Project Files & Multi-Language Reports

### 5.1 Proprietary `.ansvcoil` Project Files
- **One-Click Save & Full Restore**: Click **Save Project** to bundle the project name, topology, geometry, wire specs, thermal conditions, and DFM limits into a compact `.ansvcoil` file (backward compatible with `.ansv` and `.json`).
- **Double-Click Launch**: `.ansvcoil` files are registered with a native Windows icon—double-click any `.ansvcoil` file to launch the workstation and restore the case immediately.

<p align="center">
  <img src="docs/images/en/verify_project_name_and_status.png" alt="Project Name & Save/Load Toolbar" width="85%" />
  <br>
  <em>Fig. 8: Top Toolbar — Project Name & .ansvcoil Save/Load Controls</em>
</p>

### 5.2 Multi-Scheme Comparison Matrix
Click **Pin Scheme** anytime while tuning parameters to snapshot candidates into the comparison matrix:
- **Drawer & Pop-Out Window**: Expand at the bottom or click **Pop Out** for a full-screen multi-scheme review window (8–10+ schemes side-by-side).
- **Baseline Delta (`Δ`) & One-Click Restore**: Set any scheme as Baseline to highlight parameter deltas, restore any historical scheme to the main workspace, export/import `.ansvschemes` files, or copy tab-separated tables to Excel/Word.

<p align="center">
  <img src="docs/images/en/comparison_matrix_window.png" alt="Scheme Comparison Matrix Window" width="98%" />
  <br>
  <em>Fig. 9: Multi-Scheme Comparison Matrix (Pop-Out Window Mode)</em>
</p>

### 5.3 6-Language Engineering Excel Report Export
Click **Export Report** to generate a formatted **Excel engineering report (`.xlsx`)** (`.csv` and `.html` are also supported):
- **Full UI-Language Matching**: Automatically localizes sheet names, 5 section headers, all parameter rows, engineering notes, and DFM pass/fail verdicts to the active UI language (`zh`, `zh_tw`, `en`, `ja`, `ko`, `de`).
- **Auto-Formatted Layout**: Includes styled headers, alternating row shading, color-coded DFM status cells, and character-width-aware column sizing.

---

## 6. Cloud Backup, OTA Updates & Licensing

### 6.1 Free Silent Cloud Backup (Custom Wire Library)
- **Automatic Sync & Recovery**: Every addition, edit, clone, or deletion in your custom wire library is saved locally and silently backed up to the cloud in the background, and verified on startup.
- **Offline Snapshot + Isolation**: When offline, an encrypted local snapshot (`cloud_wire_backup.snapshot`) is maintained and synced upon reconnection; cloud data is strictly isolated per hardware/license fingerprint.

<p align="center">
  <img src="docs/images/en/cloud_wire_sync_dialog.png" alt="Cloud Wire Backup & Sync Console" width="60%" />
  <br>
  <em>Fig. 10: Custom Wire Library Cloud Backup & Local Snapshot Console</em>
</p>

### 6.2 OTA Updates & Commercial Licensing
- **OTA Updates**: Click **Check for Updates** to inspect release notes and download incremental or full updates.
- **7-Day Free Trial**: First launch automatically activates a 7-day full-feature evaluation trial.
- **Commercial Licensing**:
  - **Individual & R&D Engineers (Microsoft Store)**: Subscribe directly via [Microsoft Store](https://apps.microsoft.com/detail/9NQHBW0QN2SV?hl=en-us&gl=US) (**`$9.99 / month`** or **`$89.99 / year`** ~25% off, both include the 7-day free trial and sync across your personal Windows PCs under the same Microsoft account).
  - **Enterprise & Air-Gapped Intranet Environments**: Per-seat offline licensing and custom vendor wire catalogs are available—click **License** or **About** (top-right) to copy your hardware ID (`COIL-XXXX-XXXX-XXXX-XXXX`) and contact our engineering team (`support@ansv.net`).

---

## 7. Technical Support & Contact

For technical inquiries, custom simulation projects, or enterprise licensing, please reach out to the ANSV engineering team:

<div align="center">

| 1. 📢 Official WeChat | 2. 💬 Engineer WeChat | 3. 🌐 WhatsApp (International) |
| :---: | :---: | :---: |
| <img src="docs/images/qr_official_account.jpg" width="160" alt="Official WeChat" /> | <img src="docs/images/qr_wechat_personal.png" width="160" alt="Engineer WeChat" /> | <img src="docs/images/qr_whatsapp.png" width="160" alt="WhatsApp" /> |
| **WeChat Official**: `ANSV微型执行器` | **WeChat**: `ansv-net` | **WhatsApp**: `ansv_net` |
| Engineering case studies & actuator notes | Direct 1-on-1 technical & licensing support | Global direct technical support for overseas & APAC partners |

</div>

- **Official Website**: [https://ansv.net](https://ansv.net)
- **GitHub Repository**: [tonychen5577-tech/coil-architect](https://github.com/tonychen5577-tech/coil-architect)
- **Support & Business Email**: [support@ansv.net](mailto:support@ansv.net)

---

<div align="center">
  <sub>Copyright © 2027 ANSV Transmissions & Micro-Actuators Lab & ansv.net. All rights reserved.</sub>
</div>
