# 2026-12-10 — Feasibility of a low-cost fibre-fed laser interferometer

**Role(s):** engineering, measurement, purchasing

## Summary

We studied a low-cost laser interferometer to calibrate linear stages. The idea uses a
polarization-maintaining (PM) fibre, a wire grid polarizer (WGP) and a corner cube. The study
was on paper only: nothing has been built or measured.

- **It can work, with four changes** to the first concept (see below).
- **Expected uncertainty (estimate, to verify):** U(k=2) ≈ 30 nm + 0.5 ppm × L in a good lab, and
  about 1 ppm × L in a workshop. That is 0.08–0.13 µm at 100 mm and 0.18–0.33 µm at 300 mm. This
  is well inside the 1 µm repeatability target in `architecture/machine.sysml`.
- **Laser:** a used Agilent/HP 5517 stabilized HeNe head is the best value (eBay asking prices
  €560–1,100).
- **Cost (estimates, excl. VAT):** about €3,200 for a budget build and about €6,900 with
  brand-name optics. With a new stabilized HeNe laser it is about €11–12k.
- **Main technical risk:** recovering the quadrature (sin) signal after the light returns
  through the PM fibre. Prototype this first. A fallback uses the same parts.

The first concept used a reflection on the fibre edge as the reference. The study replaces it
with a direct reflection on the WGP.

![Concept drawing: whole system, measurement head and detection block](images/2026-12-10-01.svg)

*Figure 1: Concept drawing. Fig. 1 shows the whole system, Fig. 2 the measurement head and Fig. 3
the detection block. Not to scale.*

| # | Part | Key point |
| --- | --- | --- |
| 1 | Stabilized HeNe (used HP 5517) | 632.99137 nm vacuum, ±0.1 ppm lifetime |
| 2 | Faraday isolator, 633 nm | Blocks the return light (a few %) that disturbs the laser lock |
| 3 | Linear polarizer | Selects one Zeeman frequency; axis along the fibre slow axis |
| 4 | BS1, non-polarizing 50:50 | Separates the return light towards detection |
| 5 | Launch collimator FC/APC + kinematic mount | Coupling 50–70 % |
| 6 | PM fibre PM630, FC/APC | Common path out and back |
| 7 | Head: APC collimator + WGP | Zero head dead path; one-time alignment |
| 8 | Detection: 2 NPBS, PBS, QWP, 2 polarizers, 4 Si photodiodes | ≈ 3 µW per photodiode |
| 9 | Corner cube ≤ 10 arcsec, AR coated, slightly tilted | Return shear < 0.3 mm for re-coupling |
| 10 | 4-channel transimpedance amplifier (TIA) | ≈ 1 MΩ, DC coupled |
| 11 | Existing 4-channel DAQ | Sample rate sets the maximum speed |
| 12 | Air temperature and humidity, air pressure, 3× material temperature | Pressure is required |
| 13 | Microcontroller | Time-stamped sensor data over USB |
| 14 | PC software | Fringe counting, Heydemann fit, air index, report |

## Goal

Answer five questions. Could the proposed path work? Does a similar system exist? Which cheap
stable laser with a known wavelength can we use? What uncertainty can we reach? What does the
system cost?

The first concept was this path: laser → polarizer → BS1 → collimator → PM fibre → collimator →
WGP → corner cube → back through the fibre → BS1 → polarizing beam splitter (PBS), quarter-wave
plate (QWP) and 4 photodiodes → DAQ. A temperature and humidity sensor would correct for the air.

## Work Done

### What already works in the concept

- **A WGP as a common-path splitter is a known idea.** The reflected s-light is the reference and
  the transmitted p-light is the measurement beam. A patent family (US 8,659,761 and related)
  describes it.
- **The single-mode fibre is a spatial filter.** Both beams leave the fibre in the same mode. The
  fringe contrast then depends only on the power ratio, not on the alignment.
- **Re-coupling into the fibre aligns the beam for us.** A 2 mm beam only couples back when the
  return angle is within about λ/(πw) ≈ 0.2 mrad. So the beam must stay parallel to the stage
  within about 0.3 mrad. The cosine error is then below 0.05 ppm.
- **The corner cube returns the beam antiparallel.** The beam goes straight back into the fibre
  core. It does not need the fibre-edge reflection.

### Change 1: use a direct WGP reflection, not the fibre edge, for the reference

In the first concept, the reference light reflects on the ferrule face next to the fibre core.
Optically this works: the lens and the ferrule form a "cat's eye" (a lens with a mirror in its
focus), so WGP tilt does not matter. But it has three problems:

1. **A strong ghost reflection.** The cat's eye needs a flat (PC) connector. The core of that
   connector reflects about 3.5 % of the outgoing light back into the fibre. This ghost is about
   as strong as the reference, because the ferrule reflects only about 4–13 %. It gives a large
   phase error that drifts. An angled (APC) connector removes the ghost, but then the cat's eye
   sends the light about 16° off axis, outside the lens. The two needs conflict.
2. **Head dead path.** The reference crosses the gap between the WGP, the lens and the ferrule
   more often than the measurement beam. The extra optical path is 2(g + d) ≈ 40 mm. In an
   aluminium head it drifts by about 0.5–0.9 µm/K, which is almost the whole error budget.
3. **10–15 dB less reference power.**

**Recommended:** an APC fibre with an APC collimator, and the WGP fixed at normal incidence with
the wires facing the lens. The s-light then reflects straight back into the core. There is no
head dead path and no power loss. It needs a one-time alignment to about 0.1 mrad and a rigid
mount. The small polarization leakage of the WGP in reflection is constant. The Heydemann
correction removes it: this is a standard fit of the ellipse that the two fringe signals draw.

### Change 2: turn the WGP 45° to the fibre slow axis

The PM fibre delivers linear light along its slow axis. If the wires are parallel to that axis,
all the light reflects and there is no measurement beam. Turn the WGP 45° about the beam axis, or
add a half-wave plate, to get a 50/50 split.

### Change 3: detection that keeps quadrature through the fibre

Both beams return through the same PM fibre. Each beam is at 45° to the fibre axes, so each beam
uses both axes. The phase between the two fibre axes drifts by about 5 rad per K per metre. We
calculated this from the measured birefringence coefficient of about −5.3·10⁻⁷/K; the source
does not give it directly. A calculation with Jones matrices (a standard method for
polarization) gives this result:

- **Analyzers along the fibre axes (0° and 90°)** give 1 ± V·cos Δ. These signals do **not**
  depend on the fibre drift.
- **Analyzers at 45°** (one plain, one behind a QWP aligned to the fibre axis) give a **pure
  sin Δ** signal, with amplitudes ∝ sin γ and cos γ. Here γ is the fibre drift plus a constant.
  The drift **only moves signal between these two channels**. It adds no phase error. One of the
  two channels always has at least 71 % amplitude.
- Two orthogonal outputs alone can never give quadrature. Their sum is the total power, so they
  are always in anti-phase.

This gives the detection in Fig. 3, still with 4 photodiodes:

- PD1 and PD2 behind a PBS aligned to the fibre axes give +cos Δ and −cos Δ.
- PD3 behind a 45° polarizer gives sin γ · sin Δ.
- PD4 behind a QWP and a 45° polarizer gives cos γ · sin Δ.

To get the position, the software computes:

- cos Δ = (PD1 − PD2)/(PD1 + PD2). This also cancels laser power noise.
- |sin Δ| = √(PD3ac² + PD4ac²). This needs no γ.
- The sign of sin Δ comes from tracking γ slowly.

This is the main risk. **Fallback with the same parts:** put the detection block inside the head
and send the photodiode currents over coax cables. The head does not move (only the corner cube
does), so its size does not matter. The fibre then only delivers light.

### Change 4: pressure sensor, isolator and the right amplifiers

- **Air pressure was missing.** At 633 nm the air index changes by about 0.27 ppm/hPa, 0.93 ppm/K
  and 0.009 ppm/%RH (Edlén formula). Weather moves the pressure by ±10–30 hPa. Add a barometer.
  Also add contact sensors on the stage for the material temperature: steel expands 11.5 ppm/K.
- **The DAQ has only 4 channels, and the photodiodes use all 4.** Read the environment sensors
  through a microcontroller over USB, with time stamps, or add channels.
- **Optical isolator.** A few % of the light returns to the laser. Return light can disturb a
  stabilized HeNe laser; check the laser manual.
- **Transimpedance amplifiers, not charge amplifiers.** Charge amplifiers are for pulses. Here
  we need a steady photocurrent turned into a voltage: about 3 µW → about 1 µA → 1 MΩ → about 1 V.
- **Speed limit.** The fringe rate is 2v/λ, which is 3.16 kHz per mm/s. With about 4 samples per
  fringe, the maximum speed is about 0.08 µm × the sample rate. For example, 100 kS/s per channel
  gives about 8 mm/s. The DAQ sample rate must be checked.

### Similar systems

- WGP as a common-path homodyne reference and probe splitter: US 8,659,761, US 7,612,889 and
  US 8,064,066.
- A fibre-coupled heterodyne interferometer with a corner cube target, at sub-nm level: a TU
  Delft thesis.
- We found no published system with exactly this combination (WGP, fibre return, corner cube,
  homodyne). So the detection risk above is real.

### Laser options

| Option | Wavelength and stability | Price (check) |
| --- | --- | --- |
| **Used Agilent/HP 5517 head (recommended)** | 632.99137 nm vacuum, ±0.1 ppm lifetime (3σ), ±0.002 ppm/h; 180 µW–1 mW | eBay asking prices €560–1,100 |
| DIY two-mode stabilized HeNe (Sam's Laser FAQ kits) | Accuracy unknown: verify against a reference laser | about €200–500 plus time |
| New stabilized HeNe (MKS N-STP-910 class) | ±1 MHz over 8 h class | about US $6,060 |

The 5517 is a Zeeman laser with two frequencies about 3 MHz apart. The polarizer (part 3) selects
one of them for homodyne use, so expect about half the power. The laser needs its own power
supply; check the manual. An unstabilized HeNe laser is **not** suitable: it runs on several
modes, has a short coherence length and its wavelength is only known to about 1 ppm.

### Uncertainty estimate

Standard uncertainties for a good lab (±0.5 K), the head of Change 1 and a used 5517. All values
are estimates and must be checked by measurement.

| Term | u |
| --- | --- |
| Laser vacuum wavelength | 0.03 ppm |
| Air temperature (sensor and gradient, about 0.17 K) | 0.16 ppm |
| Air pressure (±1 hPa sensor) | 0.16 ppm |
| CO₂, humidity, Edlén formula, cosine error | about 0.06 ppm |
| **Proportional total** | **about 0.24 ppm → U(k=2) ≈ 0.5 ppm** |
| Periodic error after the Heydemann correction | about 5 nm |
| Fibre cross-talk drift (PM extinction ratio 20–25 dB) | about 4 nm |
| Dead path, head thermal drift, noise, vibration | about 12 nm |
| **Constant total** | **about 14 nm → U(k=2) ≈ 30 nm** |

For comparison, Renishaw specifies its XL-80 with the XC-80 compensator at ±0.5 ppm (k=2),
without the setup terms. **The setup terms usually dominate, for any laser:**

- Abbe error: an offset between the beam and the calibrated point turns stage tilt into a length
  error. For example, 10 mm × 20 µrad = 0.2 µm.
- Stage material temperature: 0.1 K on steel gives 1.2 ppm.

With the fibre-edge head of the first concept, add about 0.5–0.9 µm/K of head drift.

### Cost estimate (EUR, excl. VAT, prices to check)

| Group | Budget | Mid (Thorlabs/Edmund) |
| --- | ---: | ---: |
| Laser (used 5517) + power supply | 900 | 1,100 |
| Isolator 633 nm (used / new) | 400 | 1,500 |
| Polarizer, BS1, 2 APC collimators, launch mount | 370 | 1,060 |
| PM630 fibre FC/APC 2–3 m | 200 | 400 |
| WGP + corner cube (≤ 10 arcsec) | 350 | 600 |
| Detection optics (2 NPBS, PBS, QWP, 2 polarizers) | 200 | 800 |
| 4 photodiodes + DIY 4-channel TIA | 140 | 210 |
| Mechanics, head housing | 500 | 1,000 |
| Environment sensors + microcontroller | 130 | 180 |
| **Total** | **≈ 3,200** | **≈ 6,900** |

- A new stabilized HeNe laser adds about €5,000 (total about €11–12k).
- Without the isolator and with lab mechanics we already have: about €2,000.
- For traceable results, each sensor needs an accredited calibration: about €100–300 per sensor
  (check).

## Decisions Made

- The study recommends the direct WGP reflection (Change 1) over the fibre-edge reference. This
  is a recommendation; no design decision is recorded in `docs/decisions/` yet.
- No requirement was added to `architecture/machine.sysml` yet.

## Open Questions

- [ ] What is the sample rate per channel of the existing DAQ? It sets the maximum stage speed.
- [ ] Which travel and which target uncertainty must the calibration tool reach? This could
      become a SysML requirement.
- [ ] Is a used 5517 head in good condition available, and what does its power supply need?
- [ ] How sensitive is the chosen laser to return light? This decides whether we need the isolator.

## Next Steps

- [ ] Bench test: fibre re-coupling with a WGP and a corner cube, and the return power.
- [ ] Record PD1–PD4 while we heat the fibre, to confirm the γ behaviour of Change 3.
- [ ] Compare the prototype with a reference interferometer over 100 mm.

## Sources

| Topic | Link |
| --- | --- |
| WGP as a common-path reference | [US 8,659,761](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8659761) · [US 7,612,889](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7612889) · [US 8,064,066](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8064066) |
| Fibre-coupled interferometer with a corner cube | [TU Delft thesis](https://repository.tudelft.nl/file/File_712a79a1-2089-4581-aa85-4b49310f4d64) |
| HP/Agilent 5517 specifications | [Keysight 5517D](https://www.keysight.com/us/en/product/5517D) · [Keysight 5517A](https://keysight.com/be/en/product/5517A/5517a-laser-head.html) |
| Used 5517 asking price (example) | [eBay 5517C](https://www.ebay.de/itm/406307352485) |
| New stabilized HeNe | [MKS N-STP-910](https://www.newport.com/p/N-STP-910) |
| DIY stabilized HeNe | [Sam's Laser FAQ](https://repairfaq.org/sam/laserhsl.htm) |
| Commercial reference (XL-80, ±0.5 ppm) | [Renishaw application note](https://www.renishaw.com/media/pdf/en/929f5891505c4a3388051f6b70f32e96.pdf) |
| Air index of refraction | [NIST Edlén](https://emtoolbox.nist.gov/wavelength/Edlen.asp) · [sensitivity table](https://core.ac.uk/download/14922018.pdf) |
| PM fibre birefringence vs temperature | [Optics Letters 36, 2173](https://doi.org/10.1364/OL.36.002173) |

<details>
<summary>Text version of the drawings</summary>

#### Fig. 1: Whole system

```
 STATIONARY BENCH (laser heat kept away from the machine)
 ┌───────────┐  ┌───────────┐  ┌────────────┐  ┌───────────┐  ┌────────────┐
 │ 1 Laser   │─▶│ 2 Isolator│─▶│ 3 Polarizer│─▶│ 4 BS1     │─▶│ 5 Launch   │
 │ HP 5517   │  │ Faraday   │  │ axis ∥ PM  │  │ NPBS 50:50│  │ collimator │
 │ 632.991 nm│  │ 633 nm    │  │ slow axis  │  │           │  │ FC/APC     │
 └───────────┘  └───────────┘  └────────────┘  └─────┬─────┘  └─────╥──────┘
                                                     │ return       ║
                                              ┌──────▼──────┐       ║  6 PM fibre
                                              │ 8 Detection │       ║    PM630, 2–3 m,
                                              │   (Fig. 3)  │       ║    FC/APC ends,
                                              └─┬──┬──┬──┬──┘       ║    forward AND
                                        PD1…PD4 │  │  │  │ µA       ║    return light
                                              ┌─▼──▼──▼──▼──┐       ║
                                              │ 10 TIA × 4  │       ║
                                              └─┬──┬──┬──┬──┘       ║
                                                │  │  │  │ volts    ║
                                              ┌─▼──▼──▼──▼──┐       ║
                                              │ 11 DAQ 4 ch │─USB─▶ 14 PC
                                              └─────────────┘       ║
 ═══════════════════════════════════════════════════════════════════╬═══════════════
 MACHINE UNDER TEST                                                 ║
                                                                    ║
  ┌──────────────┐   beam Ø≈2 mm, ∥ stage axis within 0.3 mrad  ┌───╨───────────┐
  │ 9 Corner cube│◀──────────────────────────────────────────── │ 7 Measurement │
  │ on carriage  │────────────────────────────────────────────▶ │ head (Fig. 2) │
  └──────┬───────┘   D = D0 … D0+L   (keep dead path D0 short)  │ fixed to frame│
   ◀── moves ──▶                                                └───────────────┘
  ═══════╧══════════════════ stage guide ════════════════════
   Abbe offset = distance between beam axis and the point you calibrate: keep it small

   ● air T + RH    ● air pressure    ● ● ● material T on the stage
   └─────── 12 environment sensors ── I²C ──▶ 13 µC ── USB ──▶ 14 PC
                       14 PC: phase unwrap, Heydemann fit, Edlén/Ciddor, position log
```

#### Fig. 2: Measurement head (side view, one rigid low-expansion block)

```
   6 PM fibre      FC/APC        aspheric lens      WGP: wires face the lens,
   slow axis ↕     ferrule,      f ≈ 11 mm,         normal incidence (± 0.1 mrad),
                   8° angle      beam Ø ≈ 2 mm      wires turned 45° to slow axis
      ║              │             │                  ║
 ═════╬══════════════▶┃ ─ ─ ─ ─ ─ (  ) ─────────────▶ ║ ── p (measurement) ──▶ to 9
                      ┃ ◀ ─ ─ ─ ─ (  ) ◀───────────── ║ ◀─ p back, antiparallel ──
                      ┃           (  ) ◀──── s ────── ║
                                   s = reference: reflects at the wires
                                   straight back into the fibre core

   Seen along the beam:
     forward light   ↕ (along slow axis)
     WGP wires       ╱ (45°)  → reference s ╱ (along wires), measurement p ╲ (across)
     Both return through the same fibre; each one excites both fibre axes equally.
```

#### Fig. 3: Detection block (x = fibre slow axis, y = fast axis)

```
 return light from 4 BS1
        │
        ▼
   ┌─────────┐ transmitted ┌──────────────┐ x (0°)
   │ NPBS 2  │────────────▶│ PBS, axes    │──────────────▶ PD1 :  + cos Δ
   │  50:50  │             │ ∥ fibre axes │ y (90°)
   └────┬────┘             └──────────────┘──────────────▶ PD2 :  − cos Δ
        │ reflected
        ▼
   ┌─────────┐ transmitted ┌──────────────┐
   │ NPBS 3  │────────────▶│ polarizer 45°│──────────────▶ PD3 :  sin γ · sin Δ
   │  50:50  │             └──────────────┘
   └────┬────┘
        │ reflected
        ▼
   ┌──────────────┐  ┌──────────────┐
   │ QWP, fast    │─▶│ polarizer 45°│──────────────────▶ PD4 :  cos γ · sin Δ
   │ axis ∥ x     │  └──────────────┘
   └──────────────┘

   cos Δ   = (PD1 − PD2) / (PD1 + PD2)
   |sin Δ| = √(PD3ac² + PD4ac²)          (no γ needed; sign from slow tracking of γ)
   Δ = 4π · n_air · D / λ0   →   D = Δ · λ0 / (4π · n_air)
   γ = slow drift of the fibre's axis phase (~5 rad/K/m): it only moves signal
       between PD3 and PD4. The NPBS retardance adds a constant to γ, which is harmless.
   Align the NPBS planes with the fibre axes.
```


</details>
