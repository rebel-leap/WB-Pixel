# Limits and caveats: what we do not know and what must be proven

[العربية](../الحدود_والمحاذير.md) · **English**

**Author: Mohammed Haider Abduljabbar**  
**Year: 2026**  
**Licence: CC BY 4.0 (see [LICENSE.txt](../../LICENSE.txt))**

---

## Why this file?

WB-Pixel is a **theoretical concept**. There is no prototype, no laboratory measurement and no independent scientific review. This file gathers in one place everything that may be **an error, an exaggeration or an open question**, so that nothing is built on the concept beyond what it can bear. If you find a missing point, please open an Issue.

---

## 1. A single S traces a single path of colours

The paper defines one colour for each value of S (0 white, 0.1 yellow, 0.2 orange, 0.3 red, 0.4 violet, 0.5 blue, 0.6 green, 0.7 cyan, 0.8 deeper cyan, 0.9 near black, 1 black). So one S moves through a fixed sequence of colours: **one path** through colour space.

An ordinary display needs three independent dimensions (brightness, hue, saturation) to show any colour. A single controller S therefore **cannot by itself** show every colour, such as skin tones, mid-greys or dark green. Whether more than one independent controller is needed is an open research question.

## 2. The claim “zero blue light” was not correct as written

- Full white light **contains blue** (around 450 nm). At S = 0 it all passes through, and for blue and white colours it must.
- The layer absorbs blue only in colours that do not need it (yellow and red, for example). That is a **reduction in those colours**, not “zero” for the display.
- Moreover, **harm to the eye from screen blue light is not conclusively established** in the scientific literature. We therefore do not claim “complete eye protection”.
- The correct wording: *“The design may allow blue light to be reduced in colours that do not need it; whether that benefits the eye needs study.”*

## 3. “True black” is a goal, not a fact

At S = 1 full absorption is intended. But:
- The layer material may not reach full absorption at every wavelength.
- Light may leak at pixel edges or between layers.
- Ambient light reflects off the screen surface, so contrast does not remain infinite.

“Contrast ∞:1” means that the **equation** gives zero, not that a real device will.

## 4. “Infinite colour precision” is not correct

Control is **continuous in the mathematical model**. In a real device it is limited by:
- The resolution of the digital-to-analogue converter and electronic noise.
- Stability of the material with temperature and time.
- The eye's own ability to discriminate, so precision beyond it has no use.

## 5. Energy efficiency is unproven, and may be worse

The hypothesis written before: “high efficiency in dark colours”. In the design, however, the white source **is lit at full power** and the black layer **absorbs the excess** and turns it into heat. In dark colours most of the light is absorbed, so the source's energy is wasted, **unless the source brightness is lowered along with the image**, which needs extra design that the present concept does not contain. Displays with a permanent backlight (such as LCD) face part of the same problem.

## 6. Response speed: a goal not yet achieved

Written before: “below 1 millisecond, and achievable”. There is currently no evidence for that:
- Liquid crystals typically respond in the range of a few milliseconds to tens of milliseconds.
- Electrochromic materials are typically slower; many need fractions of a second to seconds.

The speed required depends on the application (reading tolerates slowness; video and virtual reality do not). This is a **research goal**.

## 7. The controlling material is not identified

- “A liquid-crystal cell between two transparent electrodes” **does not absorb light on its own**. It needs polarisers or an absorbing dye inside it (a guest–host system).
- We do not know of (and have not systematically searched for) a documented material giving **continuous absorption from 0 to 100%** across the whole visible spectrum, with sufficient speed and stability.
- Changing the shape of the absorption spectrum with S (not merely darkening to grey) is a much harder requirement, and it is **the requirement that lets S pass through red, blue and green**.

## 8. S in the paper is not simply “the amount of absorption”

The idea is that raising S raises absorption. But the paper's table shows, for example, green at S = 0.6 far brighter than blue at S = 0.5. Brightness **does not decrease steadily** with S, so the **total amount of absorption is not a simple increasing function** of S. Hence the nominal transmittance T = 1 − S is not the same as the actual luminous transmittance, and the relation between S and the absorption spectrum needs a precise definition of the material.

## 9. The paper's colour table is hard to reach with one layer

In the simulator (a mathematical model with assumed Gaussian absorption bands, **without optical loss**; see point 13):
- The mean colour difference from the paper's table (ΔE₀₀) is about **1.5**, close to what the eye notices in a direct comparison.
- But **pure red and pure green are harder**: about **7.3** at S = 0.3 (red) and **9** at S = 0.6 (green), a clearly visible difference.

**Reservations about these numbers:** they are outputs of a mathematical model with assumptions (the shape of the Gaussian bands), not measurements of a device. Changing the assumptions changes the numbers. They must not be read as experimental results.

## 10. Prior work has not been reviewed

We have not carried out a systematic literature review. Ideas and display or light-control technologies based on **subtractive colour** probably exist (such as electrochromic materials and variable dyes), so we do not claim “unique” or “new” here. A literature review should answer: what is new in this concept specifically?

## 11. The proposed applications are not validated

E-reading, design, medical devices, children's screens and virtual reality are **applications that might benefit**. Nothing proves their suitability. In particular: **no screen should be used for medical purposes** on the basis of these documents.

## 12. “Simple structure: two layers”

This describes the **concept**. Any real device also needs substrates, electrodes, encapsulation and drive circuits, and may need polarisers and precision optics; and each pixel needs its white source (or a shared backlight). Comparing with “3 layers” in current displays is a gross simplification, since their structure is also far more complex.

## 13. Optical loss: a real device keeps only part of the light

The equation in the paper has no losses. A real device loses light at every step: at glass surfaces, in transparent electrodes, in the opaque parts of each pixel, and in the black layer itself, which is never perfectly clear and never perfectly closed.

We estimated this from published values. **These are calculations, not measurements of a WB-Pixel device.** We looked at two variants:

- **Backlit:** a white lamp behind the pixel, as in a phone screen. Light crosses the black layer once. This is what the paper describes.
- **Reflective:** no lamp; a mirror behind the pixel returns room light, as in an e-reader. Light crosses the layer twice. The paper does not describe this variant.

| | White | Black | Contrast | Mean ΔE₀₀ from the paper |
|---|---|---|---|---|
| Equation without loss | 100% | 0% | unlimited | 1.5 |
| Backlit, typical | 34.5% | 9.2% | 3.8:1 | 20.6 |
| Reflective, typical | 30.8% | 2.2% | 14.2:1, or 5.6:1 with the surface reflection | 6.4 |

From the highest to the lowest loss we considered, white is 23–56% (backlit) or 22–58% (reflective).

**This result weakens the idea:**
- **In the backlit variant the black layer is the main cause.** In a published measurement a cell with black dye passed 65.6% of the light when open and still 17.4% when closed ([Talukder et al. 2019](https://doi.org/10.1364/OE.27.004480)). Better glass or electrodes cannot raise contrast above what this layer allows.
- **Colours fade,** because the light that leaks through the closed layer is white.
- **The reflective variant is weaker than electronic ink** in the typical case. Electronic ink reaches 44% white reflectance and a contrast of 23 ([Herle et al. 2024](https://doi.org/10.1117/1.JOM.4.2.020901)).
- **The backlit variant passes more light than a colour LCD panel** (about 5–10%), because it has no polarisers or colour filters. Its contrast is about a thousand times lower than a good LCD.
- **The figures are optimistic for colour.** They assume a material whose absorption colour changes with S, and we know of no such material (see point 7).

**What would a material need?** With typical values for everything else:
- **Backlit:** the closed cell must pass no more than 1.9% of the light for a mean ΔE₀₀ of 3, or 3.2% for a contrast of 20:1.
- **Reflective:** plain glass caps contrast at 8.7:1 even with a perfect layer. With an anti-reflection coating, a closed cell at 11.6% is enough for 20:1. This assumes the worst case, that all of the surface reflection reaches the eye.

Closing that tightly is not impossible. Published windows that deposit metal go below 0.001% ([Strand et al. 2021](https://doi.org/10.1038/s41560-021-00816-7)). They need up to about 3 minutes to darken and are colour-neutral, so they cannot serve as this display. What is missing is one material that closes tightly, switches fast **and** changes the colour it absorbs.

Aperture in the reflective variant (90%) and glass thickness (1.4 mm) are assumptions. All values, sources and calculations are in the simulator's [optical loss document](https://github.com/rebel-leap/WB-Pixel_Simulator_Web/blob/main/docs/en/09-optical-loss.md), and you can change each value yourself in the simulator.

---

## What would prove the idea?

| Question | Test |
|--------|-----------|
| Is there a material that absorbs from 0 to 100%, colourless at S = 0 and fully closing at S = 1? | Measure the transmittance spectrum at different voltages (see the [build guide](build-guide.md)) |
| Does the spectrum's shape change with S as needed for red, green and blue? | Measure the absorption spectrum at many levels and import it into the [simulator](https://rebel-leap.github.io/WB-Pixel_Simulator_Web/) |
| Is one controller enough? | Compare the material's colours with the paper's table and compute ΔE₀₀ |
| Are speed and stability sufficient? | Measure response time and repeatability |
| Is there an efficiency advantage? | Measure power consumption for several image patterns against an ordinary display |

Negative results are welcome and useful.
