# How the White Black-Pixel technology works

[العربية](../آلية_العمل.md) · **English**

**Author: Mohammed Haider Abduljabbar**  
**Year: 2026**  
**Licence: CC BY 4.0 (see [LICENSE.txt](../../LICENSE.txt))**

> **Document status:** this explains a **theoretical concept**. There is no prototype and there are no measurements. See [Limits and caveats](limits-and-caveats.md) for what has not yet been proven.

---

## Introduction

The White Black-Pixel technology relies on subtractive colour from a white base, instead of additive mixing of lights.

---

## Pixel structure (conceptually)

In the concept, the pixel consists of two layers:
- The universal white layer (a white light source)
- The black control layer (of variable absorption)

A real device will need other components (substrates, electrodes, drive circuits).

---

## First layer: the universal white

- A steady white light source covering the visible spectrum (380–780 nanometres).
- It could be implemented, for example, with a broad-spectrum white LED. Other white-source technologies (such as a white laser) have not been studied here and their suitability is unknown.

---

## Second layer: the black control

- A thin layer of variable-absorption material, intended to be controlled electrically.
- The assumption: higher voltage → more absorption → more black intensity (S).
- The suitable material is **not yet identified**, and no proven material provides the required absorption with a spectrum that changes with S.

---

## How colour is extracted

1. White light leaves the first layer.
2. The black layer absorbs wavelengths according to the value of S.
3. The remaining wavelengths form the output colour.

**Examples from the paper's table:**
- S = 0% → white
- S = 30% → red
- S = 50% → blue
- S = 100% → black (goal: full absorption)

> These are **targets of the table**. What is actually achieved depends on the material. The simulator's model, which assumes absorption in red, green and blue bands, does not reach pure red and pure green accurately with one layer (a visible colour difference). See [Limits and caveats](limits-and-caveats.md).

---

## The mathematical relation

```
I_out(λ) = I_in(λ) × [1 − A(λ, S)]
```

where `I_in` is the input white spectrum and `A` is the absorption of the black layer (from 0 to 1) at wavelength λ, depending on S. In **theory** S can take any value between 0% and 100% (because any amount of absorption changes the output light). In a real device this is limited by the precision of the electronics and the material.

---

## Response speed

The goal is below 1 millisecond. **This has not been achieved**: liquid crystals typically respond in a range of a few milliseconds to tens of milliseconds, and electrochromic materials are typically slower. This is a research goal, not a guaranteed property.

---

## Conceptual comparison with additive display technologies

| Property | WB-Pixel (theoretical design) | Additive RGB (common) |
|---------|----------|-----|
| Principle | Subtraction from white | Additive mixing of three lights |
| Blue light | The source contains it, and the layer reduces it in colours that do not need it (benefit to the eye unproven) | A blue channel is emitted |
| Black | Goal: full absorption at S = 1 | Varies with the technology |
| Efficiency in dark colours | **Unproven**, possibly worse unless the source brightness is lowered | Varies with the technology |
| Number of basic layers (conceptually) | 2 | Several technologies; their real structure is complex |

---

## Summary

In the concept, the pixel starts from full white light, and a black layer absorbs the unwanted wavelengths so that the desired colour remains. This concept still **needs experimental testing** to prove the material, the colours, the speed and the efficiency.

---

**White Black-Pixel: an open idea waiting to be tested.**
