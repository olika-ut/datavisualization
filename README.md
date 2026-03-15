# Robotic Surgery CVI

**CVI Design System · v1.0 · 2026 · Olga Khodyreva**

A visual identity system (CVI) for communicating the findings of the COMPARE meta-analysis comparing perioperative outcomes of da Vinci robotic surgery, laparoscopy/VATS, and open oncological surgery.

---

## About the study

**The COMPARE Study** (Ricciardi et al., 2025) is a systematic review and meta-analysis published in *Annals of Surgery*, covering:

- 230 studies from 22 countries over 12 years
- 3 915 815 operations across three surgical approaches
- 7 oncological procedures · 4 surgical specialties

**Key finding:** Da Vinci robotic surgery (dV-RAS) showed statistically significant advantages over laparoscopy — 56% fewer conversions to open surgery, 21% fewer blood transfusions, 10% fewer 30-day complications, and 14% lower 30-day mortality.

> Ricciardi R et al. (2025). The COMPARE Study. *Ann Surg.* 281(5):748–763.  
> doi: [10.1097/SLA.0000000000006572](https://doi.org/10.1097/SLA.0000000000006572)

---

## CVI Contents

The design system is delivered as a **single self-contained HTML file** — all CSS, JavaScript, and the background photo are embedded, so no server or additional files are needed.

| Section | Content |
|---------|---------|
| 01 Colours / Värvid | Anchor colours, tone ramps, categorical palette, diverging scale, UI tokens with WCAG contrast ratios |
| 02 Typography / Tüpograafia | Type scale — DM Serif Display, Figtree, DM Mono — with live specimens |
| 03 Charts / Graafikud | Clinical advantage cards, forest plot, hospital stay bar chart |
| 04 Text on image / Tekst fotol | Da Vinci Xi operating room photo with key statistic overlay |
| 05 Process map / Protsessikaart | PRISMA systematic search flowchart |
| 06 Reflection / Refleksioon | Design rationale |

---

## Features

- **Light / Dark mode** — toggle between themes; all Chart.js instances redraw automatically
- **Estonian / English** — full bilingual toggle (ET / EN)
- **Animations** — sections fade in on scroll via IntersectionObserver
- **Print version** — `@media print` maps dark tokens to light, A4 layout
- **WCAG AA compliant** — all anchor colours verified against both dark and light backgrounds
- **Colour-blind safe** — blue–amber axis avoids red–green confusion (deuteranopia and protanopia safe)
- **R / Python ready** — colour tokens usable directly in ggplot2 and matplotlib

---

## Colour palette

| Approach | Colour | Hex | Contrast (dark bg) |
|----------|--------|-----|-------------------|
| Da Vinci dV-RAS | Steel Blue | `#5BA3E8` | 7.3:1 AAA |
| Laparoscopy / VATS | Deep Teal | `#3DC49A` | 8.9:1 AAA |
| Open surgery | Amber Ochre | `#F2B84B` | 10.9:1 AAA |

```r
# ggplot2
scale_fill_manual(values = c(
  "dV-RAS"   = "#5BA3E8",
  "Lap/VATS" = "#3DC49A",
  "Open"     = "#F2B84B"
))
```

```python
# matplotlib
colors = {
    "dV-RAS":   "#5BA3E8",
    "Lap/VATS": "#3DC49A",
    "Open":     "#F2B84B",
}
```

---

## How to use

1. Download `CVI_v1_robotic_surgery.html`
2. Open in any modern browser — no internet connection required
3. Use the top bar to switch theme (Dark / Light) and language (ET / EN)
4. Print or save as PDF via the Print button

---

## Technical note

The SVG process map (PRISMA flowchart) is permanently in English, as SVG text elements cannot be toggled via CSS language classes in the same way as HTML elements.

---

