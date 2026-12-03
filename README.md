# Capillary Bioreactor for Microgravity Food Production

Conceptual design of a 3D-printable bioreactor that uses capillary forces instead of gravity to hold the culture, separate gas bubbles passively and guide the liquid to a single outlet. It was submitted to the *3D Printable Bioreactor for Deep Space Food Production* challenge (NASA Game Changing Development Program, hosted on GrabCAD, January 2025).

Original entry: [grabcad.com/library/capillary-bioreactor-1](https://grabcad.com/library/capillary-bioreactor-1) · Report: [`docs/`](docs/3D%20Printable%20Bioreactor%20for%20Deep%20Space%20Food%20Production%20_%20final.pdf)

![Flow simulation of the capillary cup](media/flow_simulation.gif)

*SolidWorks flow simulation of liquid injected into the capillary cup. Higher quality: [`media/flow_simulation.mp4`](media/flow_simulation.mp4).*

## Concept

- **Capillary cup.** It has a teardrop-shaped section that narrows to a single vertex. In microgravity, capillary forces push the liquid toward the vertex, where a luer-lock port is located. Bubbles migrate the other way and leave through the free surface (passive phase separation, after Jenson et al. and Weislogel et al.). Fillets on the secondary corners keep liquid from collecting anywhere else.
- **Tupper-type lid (PTFE).** It is a snap seal like a food container: leak-proof, easy to clean and autoclavable. Its hydrophobic surface sends stray droplets back to the main liquid volume.
- **Gas exchange filters.** Up to three filters sit in the lid's filter container and can be combined freely:
  - *Zeolite (SSZ-13)* filters for CO₂ separation.
  - *Chlorella vulgaris* filters that fix CO₂ and release O₂.

  Slits in the lid let CO₂ out without pressurizing the bioreactor.
- **Materials.** Polypropylene (PP): food-safe, autoclavable at 121 °C, chemically resistant, recyclable and printable. PTFE for the hydrophobic lid.

### Parts

| Part | Material | Qty | CAD file |
|---|---|---|---|
| Capillary cup | PP | 1 | `CAD/Capillary_cup.STEP` |
| Tupper-type lid | PTFE | 1 | `CAD/tupper-type lid.STEP` |
| Filter container lip | PP | 1 | `CAD/Filter container lip.STEP` |
| Gasket | PP | 3 | `CAD/Gasket.STEP` |
| Zeolite filter | Zeolite | 2 | `CAD/Zeolite filter.STEP` |
| Chlorella vulgaris filter | Chlorella vulgaris | 1 | `CAD/Chlorella vulgaris filter.STEP` |

Full assembly: `CAD/Capillary Bioreactor.STEP`. All files are STEP, so they open in any CAD software.

### Challenge requirements addressed

Liquid volume of 30–100 mL, aerobic growth through gas exchange, pH 4–8, food-safe materials, 4–82 °C operation, sterilizable, leak-proof, luer-lock compatible, access for adding organisms and removing the product, and no sharp edges.

## Repository structure

```
CAD/     STEP files of every part and the assembly
docs/    Challenge report (PDF)
media/   Flow simulation animation
```

## Errata and corrected calculations

This was a solo student entry, and a later review found the errors below. The PDF is kept as submitted, and the corrections are documented here.

### 1. Bond number: wrong density difference

The report checks that capillary forces dominate with the Bond (Eötvös) number:

$$Bo = \frac{\Delta\rho \, g \, R^2}{\sigma} < 1$$

It used Δρ = 1000 − 895 kg/m³, the difference between **water and polypropylene**. In the Bond number, Δρ must be the density difference across the **liquid interface**, the same interface whose surface tension σ appears in the denominator: here **water and air**. The container material enters through the **contact angle** (wettability), not through Δρ.

With water at 82 °C (ρ ≈ 970 kg/m³) and air, Δρ ≈ 969 kg/m³. Keeping σ = 0.062 N/m and the report's 0.2 g, the maximum radius drops from **17.35 mm to 5.71 mm**.

### 2. Acceleration level: 0.2 g is not the ISS environment

The report assumed 0.2 g as the "maximum value experienced" on the ISS. Measured ISS accelerations are several orders of magnitude lower: the quasi-steady level is on the order of a few micro-g, and vibrations reach about 10 milli-g at high frequencies (NASA, *A Researcher's Guide to: Acceleration Environment*, 2015). The 0.2 g figure is more likely a structural design load for transient events than the operating environment.

Also, the cup's inner radius is **40 mm** (drawing 000 002). It exceeded even the report's own 17.35 mm limit, so the original calculation did not support the design.

Corrected check for R = 40 mm and Δρ = 969 kg/m³:

| Acceleration | Max. radius for Bo = 1 | Bo of the cup |
|---|---|---|
| 0.2 g (report's assumption) | 5.7 mm | 49 |
| 10⁻² g (high-frequency vibration peaks) | 25.5 mm | 2.5 |
| 10⁻³ g | 81 mm | 0.25 |
| 10⁻⁶ g (quasi-steady ISS level) | 2.5 m | 2.5 × 10⁻⁴ |

**Conclusion.** Under the real ISS environment, capillary forces dominate by a wide margin, so the concept holds. Short vibration or handling peaks around 10⁻² g can briefly reach Bo > 1 and displace the liquid; the converging geometry is what returns it to the vertex afterwards.

### 3. Typo in the Bond number equation

The substituted equation shows "(9.81 × 2)". It should read 9.81 × 0.2; the reported 17.34 mm was calculated with 0.2.

### 4. Other statements

- **PTFE printability:** the report calls PTFE 3D-printable. PTFE does not flow when melted and cannot be printed by FDM. A PTFE lid would need machining or a specialized process; an alternative is a printable hydrophobic polymer or a PTFE coating.
- **"PP is the only plastic allowed for food (WHO)"** is overstated and based on a weak source. Several plastics (e.g. PET, HDPE) are approved for food contact.
- **Wettability:** capillary transport toward the vertex requires the liquid to wet the walls (Concus–Finn condition, θ + α < 90°). Untreated PP is hydrophobic (water contact angle ≈ 90–105°), so the inside of the cup would need a hydrophilic treatment or coating, e.g. plasma treatment.
- **"100 % phase separation"** is an idealization. Passive separation is very effective in converging geometries, but the report does not quantify it.
- **Flow simulation:** standard single-phase flow simulation does not model surface tension, so the animation shows flow paths but cannot demonstrate capillary behavior. Validation would need a multiphase model with surface tension (e.g. VOF) or a drop-tower test.
- **Materials:** the parts list assigns PP to the filter container lip, while the text suggests PTFE for it.
- **Wording:** "radium" should be "radius".

## Credits

Designed by **Carlos E. Franco A.** (Universidad Autónoma del Estado de México). The challenge was posed by NASA's Game Changing Development Program on GrabCAD.

## License

CAD files, report and media are released under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may use and adapt them with credit to the author.
