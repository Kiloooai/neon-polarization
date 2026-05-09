# Neon Polarization

Interactive light polarization simulator — explore Malus's law and Brewster's angle with neon visuals.

**Malus mode**: Linear polarized light passes through a rotatable polarizer. Transmitted intensity follows I = I₀ cos²(θ_incident − φ_polarizer). Drag the polarizer angle to watch intensity change.

**Brewster mode**: Light reflects at an interface between two media (refractive indices n₁→n₂). p-polarized reflectance vanishes at the Brewster angle θ_B = arctan(n₂/n₁). Adjust incident angle and index ratio to see reflection/transmission behavior.

Controls:
- **Incident angle θ** — angle of incidence (0–90°)
- **Polarizer angle φ** — polarizer transmission axis (0–180°)
- **n₂ / n₁** — relative refractive index (for Brewster)
- **Glow** — neon bloom
- **Color mode** — three neon palettes
- **Malus law / Brewster angle** — switch modes
- **Reset** — defaults
- **Pause/Resume**

Stats show transmission percent and Brewster angle.

---

Built with vanilla HTML/CSS/JS — Canvas 2D ray/beam visualization.

Live demo: https://kiloooai.github.io/neon-polarization/
