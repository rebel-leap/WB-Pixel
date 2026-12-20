# White paper: the White Black-Pixel technology

[العربية](../الورقة_البيضاء.md) · **English**

**Author: Mohammed Haider Abduljabbar**  
**Year: 2026**  
**Licence: CC BY 4.0 (see [LICENSE.txt](../../LICENSE.txt))**

> **Revision note (2026-12-20):** this paper was reviewed to remove exaggerations and unproven claims, such as “zero blue light”, “complete eye protection”, “infinite precision”, “very high energy efficiency” and “infinite contrast”. They were replaced with wording that distinguishes the **theoretical goal** from **what has been proven**. Details are in [Limits and caveats](limits-and-caveats.md). The Git history shows every change.

---

## Executive summary

The **White Black-Pixel** technology is a **theoretical concept** for producing colour in displays. It relies on subtractive colour from a white base instead of additive mixing of lights (RGB).

In the concept, the pixel consists of two layers:
- The universal white layer: a full-spectrum white light source.
- The black control layer: a transparent layer of variable absorption.

**There is no prototype, no laboratory measurement and no independent scientific review so far.**

---

## What does the concept try to improve?

The aim is to explore whether subtraction from white can offer, compared with common displays (LCD, OLED, MicroLED):
1. Less blue light in colours that do not need it. (The health benefit of this is **unproven**.)
2. Blacker blacks, approaching total black at full closure. (A goal, depending on the material and on light leakage.)
3. A possibility of better energy efficiency in dark colours. (**Unproven**, and possibly worse if the white source stays at full brightness.)
4. A simpler structure conceptually (two layers). (A real device will need other components.)

---

## The core principle

> Instead of adding lights, we start with full white light, then absorb the unwanted wavelengths so that the desired colour remains.

This principle is similar to how natural pigments and inks work, and it differs from the logic of additive displays.

---

## Pixel structure and operation

### First layer: the universal white
- A white light source covering the visible spectrum (380–780 nanometres).
- It could be implemented, for example, with a white LED.

### Second layer: the black control
- A thin transparent layer of variable-absorption material (not yet identified).
- The absorption value (black intensity S) is intended to be controlled electrically.
- As S increases, the absorption and the output colour change according to the paper's table.

### How colour is extracted
Output colour = white light − the wavelengths absorbed according to S

Mathematically:
```
I_out(λ) = I_in(λ) × [1 − A(λ, S)]
```

---

## Control precision and colour gradations

S is continuous in the mathematical model, so any change in absorption changes the output light. In a real device, gradations are limited by electronic control precision, noise, material stability and the eye's ability to discriminate. We therefore do not say “infinite precision”.

**A fundamental constraint:** the paper's table defines one colour for each S, that is, **one path** through colour space. One controller is theoretically not enough to show every colour, and this remains a research question. See [Limits and caveats](limits-and-caveats.md).

---

## Design goals

| Goal | Status |
|--------|--------|
| Reduce blue light in colours that do not need it | Theoretical; full white contains blue; we do not claim eye protection |
| Near-total black at S = 100% | A goal; depends on the material |
| Continuous gradations | Theoretical; limited by electronics and material |
| Energy efficiency | Unproven |
| Simple structure | Conceptual only |

---

## Applications that might benefit (not validated)

- E-reading screens
- Graphic design displays
- Displays in contexts that need visual comfort
- Virtual and augmented reality

This technology must not be used in any medical application or for children's safety on the basis of this document.

---

## Engineering challenges

| Challenge | Proposed solutions (for study) |
|--------|------------------|
| The controlling material | Liquid crystals (with polarisers or an absorbing dye), electrochromic materials, nanomaterials; no material has been proven yet |
| Control precision | A high-resolution digital-to-analogue converter |
| Response speed | Improving materials; the goal of below 1 ms is not achieved |
| Preventing light leakage and ambient reflection | Optical design that needs study |
| Cost | Not estimated |

---

## Conceptual comparison with current technologies

The table compares **hoped-for design properties** with what is known about current technologies; it is not measurement results:

| Aspect | LCD | OLED | MicroLED | WB-Pixel (theoretical design) |
|--------|-----|------|----------|----------|
| Blue light | Contains it | Contains it | Contains it | The white source contains it and control reduces it in some colours |
| Black | Affected by backlight leakage | Usually near total | Usually near total | Goal: full absorption (unproven) |
| Energy efficiency (dark) | Affected by the permanent backlight | Usually falls with darkness | Usually likewise | Unproven, possibly worse |
| Structure | Complex | Complex | Complex | Two layers conceptually; a real device is more complex |

---

## Conclusion

**White Black-Pixel** offers a different idea for producing colour by subtraction from white. It **needs experimental verification** that a suitable material exists and that the table's colours, the speed and the efficiency can be reached. The idea is published openly so that others can test and criticise it.

---

**White Black-Pixel: open-source optics waiting to be tested.**
