# Guide to building a White Black-Pixel prototype

[العربية](../كيفية_البناء.md) · **English**

**Author: Mohammed Haider Abduljabbar**  
**Year: 2026**  
**Licence: CC BY 4.0 (see [LICENSE.txt](../../LICENSE.txt))**

> **Notice:** this is a **proposed first experiment**, not a recipe guaranteed to succeed. No prototype has been built so far. The first experiment is expected to reveal problems (see [Limits and caveats](limits-and-caveats.md)), and that is part of the purpose. **Publish the results whether they succeed or fail.**

---

## Introduction

This guide explains the steps of a first laboratory experiment to test the physical principle and to measure the resulting spectra. Its first aim is **not** to make a display but to answer a question: *is there a material whose absorption can be changed electrically from 0 to 100% across the visible spectrum, and how does the shape of its spectrum change?*

---

## Proposed materials and tools

| Material/tool | Role | Note |
|---------------|-------|--------|
| Broad-spectrum white LED (6500K) | Universal white layer | Preferably measure its spectrum too |
| A liquid-crystal cell **with an absorbing dye (guest–host)** or **with polarisers** | Black control layer | A liquid-crystal cell alone between two electrodes **does not absorb light** |
| Two transparent electrodes (ITO) | Applying the voltage | Often supplied with the cell |
| Clear glass | Base for the layers | |
| Variable voltage source (for example 0–5 V) | Controlling absorption | Use a current-limited source; the cell may need alternating current |
| Spectrometer | Measuring the resulting spectra | Covering 380–780 nanometres |

---

## Experiment steps

### Step 1: Prepare the white source
- Mount the white LED on a holder and measure its spectrum alone (this is `I_in`).

### Step 2: Prepare the black layer
- Prepare the variable-absorption material cell between two transparent electrodes. If the cell is liquid crystal, use a system that really absorbs light (an absorbing dye or polarisers).

### Step 3: Assembly
- Place the black layer over the white source so that all the light passes through it.

### Step 4: Electrical connection
- Connect the electrodes to the voltage source. Start at 0 V and raise it gradually within the limits specified by the cell's manufacturer.

### Step 5: Measurement
- At each voltage, measure the spectrum of the output light `I_out(λ)`.
- Compute the absorption: `A(λ) = 1 − I_out(λ) / I_in(λ)`.
- Repeat each measurement several times and record the temperature and the time after applying the voltage.

---

## Suggested results table

| Voltage (V) | Mean total absorption | Output colour (if computed) | Notes (settling time, temperature) |
|-----------|------------------------|------------------------|--------------------------------|
| 0.0 | | | |
| 1.0 | | | |
| 2.5 | | | |
| 5.0 | | | |

**The questions the results answer:**
- Does the material pass all the light at 0 V (colourless)?
- Does it approach total closure at the highest voltage? How much light remains?
- **Does the shape of the absorption curve change with voltage** (or does the material only darken to grey)? This is the most important point for reaching red, blue and green.

---

## Using the results in the simulator

You can import the white-source spectrum and the absorption spectra (CSV) in the [simulator](https://rebel-leap.github.io/WB-Pixel_Simulator_Web/), in the “Measured data” section, to see what your material gives compared with the paper's table, with the colour difference ΔE₀₀. The file format is explained in the [guide for labs](https://github.com/rebel-leap/WB-Pixel_Simulator_Web/blob/main/docs/en/06-for-labs.md).

**Start with a simpler step:** a neutral grey material first (white → grey → black). This tests graded darkness and full closure before moving on to colour change.

---

## Safety precautions

- Do not look directly at a strong LED.
- Wear goggles and gloves when handling chemicals (liquid crystals and dyes can be hazardous), and read the material's safety data sheet (SDS).
- Observe electrical safety when handling voltage sources, and use a current-limited source.
- Do not run the experiment with materials of unknown origin, or without expert supervision if you lack laboratory experience.

---

## Sharing the results

After the experiment, share your results (spectra, tables and notes, **even the negative ones**) by opening an Issue, forking the repository or publishing in scientific forums. When benefiting from this work, please credit the author according to the [CC BY 4.0 licence](../../LICENSE.txt).

---

**Together we test the idea, experiment after experiment.**
