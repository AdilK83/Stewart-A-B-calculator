# Stewart Physicochemical Acid-Base Calculator

🔗 **[Launch live calulator](https://adilk83.github.io/Stewar-A-B-calculator/)**

## Overview
An interactive, bedside clinical acid-base calculator and teaching tool designed for critical care and internal medicine. It integrates traditional Henderson-Hasselbalch and Anion Gap evaluation with Peter Stewart’s physicochemical Strong Ion Difference (SID) framework to dissect complex, mixed acid-base disorders in real time.

## Key Features
- **Blood Gas Validity & Traditional Analysis:** Automated internal consistency verification (Kassirer-Bleich check), expected respiratory/metabolic compensation formulas, albumin-corrected Anion Gap, and Delta-Delta ($\Delta/\Delta$) ratio interpretation.
- **Fencl-Stewart Physicochemical Partitioning:** Quantifies individual metabolic drivers—free water ($\text{Na}^+$), chloride ($\text{Cl}^-$), weak acids/albumin ($\text{A}_{\text{tot}}$), lactate, and unmeasured anions (Strong Ion Gap / SIG).
- **Dynamic Visualizations:** Real-time **Vertical Gamblegrams** (comparing strong cations, strong anions, and buffer bases) alongside an interactive **Davenport Nomogram**.
- **Serial ABG Flowsheet:** Tracks sequential blood gases across timepoints to visualize acid-base trajectories and response to therapy during ICU admission.
- **Bedside Rounds & Workflow Tools:
- **Clinical Case Library:** Includes 10 built-in ICU case scenarios covering classic and mixed acid-base disturbances for bedside teaching and self-assessment.

## Architecture & Privacy
- **Zero Backend / 100% Client-Side:** Built as a self-contained single-file web application (`index.html`) with no external servers, build steps, or databases.
- **Data Privacy:** All physiological calculations execute locally in your browser; no patient data is transmitted or stored externally.

## Disclaimer
*This tool is intended strictly for educational, academic, and clinical reference purposes. It does not replace independent clinical judgment or institutional protocols.*
