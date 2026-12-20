# White Black-Pixel (WB-Pixel)

[العربية](README.md) · **English**

**An open concept for producing colour in displays by subtraction from a white base, controlled by a black layer of variable absorption**

---

## Project status (read this first)

| | |
|---|---|
| **What is it?** | An idea and theoretical concept, with documents that explain it and suggest how to test it. |
| **Is there a prototype?** | **No.** No device has been built and no laboratory measurements have been made. |
| **Has it been reviewed by independent scientists?** | **Not yet.** |
| **What do the listed “features” mean?** | They are **design goals and theoretical claims** that have not been measured. See [Limits and caveats](docs/en/limits-and-caveats.md). |

The purpose of this repository is to invite laboratories and researchers to **test, criticise or refute the idea**. A negative result is just as valuable as a positive one.

All documents are available in both Arabic and English.

---

## Try the idea in your browser

**[Interactive simulator](https://rebel-leap.github.io/WB-Pixel_Simulator_Web/)** (English and Arabic) · [its source code](https://github.com/rebel-leap/WB-Pixel_Simulator_Web)

The simulator is a mathematical model of a virtual device: it computes the output light from the equation below and compares it with the colour table of the paper. It runs **entirely in your browser** and sends no data. It checks the idea for internal consistency; it is **not evidence that a real device will work**.

---

## The name

**White Black-Pixel**, abbreviated **WB-Pixel**:
- **White:** the source, the universal white layer.
- **Black:** the control tool, the black control layer.

---

## The core idea

> Start from full-spectrum white light, then extract the desired colour by subtracting unwanted wavelengths with a black layer of variable absorption.

Common displays (LCD, OLED, MicroLED) make colour **additively**: three light sources (red, green, blue) are mixed in different proportions. WB-Pixel starts from full white light, and one layer absorbs what is not wanted, leaving the colour. This is the principle of natural pigments and printing inks, but here it is controlled electrically by a single number.

---

## How it works in brief

| Layer | Role |
|--------|------|
| **Universal white layer** | A white light source covering the visible spectrum (380–780 nm) |
| **Black control layer** | A transparent layer of variable absorption, controlled electrically by a single number **S** from 0 to 1 |

The equation:

```
I_out(λ) = I_in(λ) × [1 − A(λ, S)]
```

- `I_in` is the input white spectrum and `A` is the absorption of the black layer (from 0 to 1) at each wavelength λ, which depends on S.
- At S = 0 all light passes (white); at S = 1 all light is absorbed (black).
- S is continuous in theory, but a real device is limited by electronic noise, control resolution and material quality.

---

## Design goals and their status

| Goal | Status |
|--------|--------|
| Less blue light in colours that do not need it | Theoretical. Full white light **contains blue**, and the layer absorbs it according to S. **We do not claim eye protection**: the evidence for harm from screen blue light is not conclusive. |
| Near-total black at S = 1 | A goal. It depends on the material reaching full absorption and on preventing light leakage. |
| Continuous gradations | Theoretical, limited by electronic control precision and the material. |
| Energy efficiency | **Not demonstrated, and possibly worse.** The white source stays lit and the layer absorbs the excess as heat, unless the source brightness is lowered. |
| Simple structure (two layers) | Conceptual only. A real device will also need electrodes, substrates and drive circuits. |

**A fundamental constraint:** the paper defines one colour for each value of S, so a single S traces **one path** through colour space and cannot by itself show every colour (skin tones and mid-greys, for example). Details are in [Limits and caveats](docs/en/limits-and-caveats.md).

---

## Contents

| File | Description |
|-------|-------------|
| `LICENSE.txt` | The full CC BY 4.0 licence |
| `CITATION.cff` | Citation metadata |
| `CONTRIBUTING.en.md` | How to contribute |
| `docs/en/white-paper.md` | The full scientific description |
| `docs/en/how-it-works.md` | The two layers and the absorption mechanism |
| `docs/en/build-guide.md` | A proposal for building and testing a prototype |
| `docs/en/limits-and-caveats.md` | **What we do not know, what may be wrong, what must be proven** |
| `docs/*.md` (Arabic) | The same documents in Arabic |

---

## The inventor

**Mohammed Haider Abduljabbar**, from Iraq.

---

## Use of AI

Work on this project is carried out with the assistance of the AI tool DeepSeek and the AI tool Claude, and possibly other AI tools.

---

## Licence

All content of this repository (documents and texts) is licensed under
**[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE.txt)**.

**In short:** you may share and adapt the content for any purpose, even commercially, provided that you:
1. **Credit the author**: “Mohammed Haider Abduljabbar”.
2. **Link to the licence**: <https://creativecommons.org/licenses/by/4.0/>.
3. **Indicate if changes were made**.

The legally binding text is the one in [LICENSE.txt](LICENSE.txt). This summary is for convenience only.

**Please note:**
- The licence grants **copyright** permissions on the texts. It does **not** grant **patent or trademark** rights (the licence says so explicitly).
- This repository contains documents, not software, so this licence suits it. The simulator code lives in its own repository and has its own licence, stated there.
- Before 2026-12-20 this repository was under the MIT licence with an attribution condition. Anyone who obtained a copy before that date keeps the rights granted under the terms they received it with.

---

## Citation

If you use this work in research or a presentation, please cite it as below (or use the “Cite this repository” button on GitHub, which reads [CITATION.cff](CITATION.cff)):

```
Abduljabbar, M. H. (2026). White Black-Pixel (WB-Pixel): a concept for producing colour by subtraction from a white base.
https://github.com/rebel-leap/WB-Pixel
```

---

## How to contribute

We welcome:
- **Scientific criticism and corrections**, the most important kind. Open an Issue stating the error and its source.
- Suggestions of materials for the black layer.
- Digital simulation, or improvements to the simulator.
- Building a prototype, and **publishing its results whether it succeeds or fails**.
- Improving and translating the documents.

Please read [CONTRIBUTING.en.md](CONTRIBUTING.en.md) first.
