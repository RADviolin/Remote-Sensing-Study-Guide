# 01 — Remote-sensing instrumentation and physics

## 1. The remote-sensing system

A remote-sensing system measures energy or another physical signal from a distance. A **platform** carries an instrument; a **sensor** detects the signal; an **instrument** converts the signal into measurements; processing turns measurements into products that can be interpreted.

```mermaid
flowchart LR
    S[Source: Sun, Earth, or instrument] --> A[Atmosphere]
    A --> T[Target: cloud, ocean, land, vegetation]
    T --> R[Signal travels back]
    R --> D[Detector / sensor]
    D --> P[Processing and calibration]
    P --> I[Image, map, spectrum, or time series]
```

The Sun is a common source for reflected-light imaging. Earth itself emits thermal infrared radiation. Active systems such as radar and LiDAR transmit their own energy and measure the return.

## 2. Active versus passive sensors

| Feature | Passive sensing | Active sensing |
|---|---|---|
| Energy | Detects naturally available radiation | Transmits energy and measures the return |
| Common examples | Optical imagers, many infrared radiometers | Radar, LiDAR, radar altimeters |
| Sunlight | Reflected-solar optical observations usually need illumination; thermal emission does not | Supplies its own signal, so it does not rely on sunlight |
| Typical products | Reflectance, radiance, brightness temperature, spectra | Radar backscatter, range, elevation, velocity, laser-return profiles |

**Important distinction:** “Infrared” does not automatically mean active or passive. Classify a system by whether it transmits its own probing signal, not simply by wavelength.

### Quick check
- A camera measuring sunlight reflected by a forest: passive.
- A radar sending microwave pulses and recording echoes: active.
- A thermal sensor measuring radiation emitted by a warm surface: passive.

## 3. Main instrument types

### Optical imagers
Measure reflected solar energy, commonly in visible and near-infrared bands. They are useful for land cover, vegetation, water, clouds, and surface patterns. Clouds and haze can obscure or alter the signal.

### Infrared imagers and radiometers
Infrared instruments may measure reflected near-infrared energy or emitted thermal energy, depending on the band and design. Thermal infrared measurements can be used to estimate surface or cloud-top temperature after calibration and atmospheric correction.

A **radiometer** measures radiant energy in selected wavelength bands. It does not simply take an ordinary photograph; the output is a quantitative measurement of radiation.

### LiDAR
Light Detection and Ranging transmits laser pulses and measures returned light. Travel time can be used to estimate distance. Repeated measurements can reveal surface elevation or vertical structure in vegetation, clouds, or aerosols.

### Space-based gravimetry
Measures tiny changes in Earth's gravity field. These changes can reveal redistribution of mass, such as changes in ice, groundwater, or ocean mass. Gravimetry is not a camera image of water; it infers mass changes from gravity-field measurements.

### Radar altimetry
Sends microwave pulses toward a surface and measures the return time. With satellite position and range, surface height can be estimated. Over oceans, radar altimetry is important for sea-surface height and wave-related measurements.

### Precipitation radar
Uses radar returns from precipitation particles to estimate the location and intensity/structure of precipitation. Radar reflectivity is related to the returned signal; it is not identical to rainfall rate without assumptions and retrieval algorithms.

### Doppler radar
Uses changes in the returned signal associated with motion to estimate radial velocity. Ground, airborne, and satellite-based Doppler systems can be used in different contexts. “Radial” means toward or away from the radar, not the full wind vector.

## 4. Electromagnetic spectrum

From shortest wavelength / highest frequency to longest wavelength / lowest frequency:

**Gamma rays → X-rays → ultraviolet → visible → infrared → microwave → radio**

```text
Higher frequency / energy                               Lower frequency / energy
Shorter wavelength                                      Longer wavelength
Gamma | X-ray | UV | Visible | Infrared | Microwave | Radio
```

Visible light runs approximately from violet (shorter wavelength) through blue, green, yellow, orange, to red (longer wavelength).

### Core relationships

\[
c=f\lambda
\]

- \(c\): speed of light in vacuum, approximately \(3.00\times10^8\ \mathrm{m/s}\)
- \(f\): frequency in hertz (Hz)
- \(\lambda\): wavelength in meters (m)

\[
E=hf
\]

- \(E\): photon energy in joules
- \(h\): Planck constant, approximately \(6.626\times10^{-34}\ \mathrm{J\,s}\)

Shorter wavelength means higher frequency and higher photon energy.

### Unit conversions
- 1 micrometer (µm) = \(10^{-6}\) m
- 1 nanometer (nm) = \(10^{-9}\) m
- 1 kilometer (km) = \(10^3\) m

## 5. How radiation interacts with matter

| Interaction | Meaning | Remote-sensing consequence |
|---|---|---|
| Reflection | Energy bounces from a surface/interface | Sensor detects reflected energy |
| Refraction | Direction changes as a wave enters a medium with a different propagation speed | Can affect paths through air/water |
| Absorption | Matter takes up energy at particular wavelengths | Creates spectral features; energy may become internal energy |
| Transmission | Energy passes through a medium | Determines whether a sensor can see through atmosphere/cloud/water |
| Scattering | Energy is redirected by particles or molecules | Changes direction and apparent brightness |
| Attenuation | Signal becomes weaker | Can result from absorption and scattering along the path |

An **atmospheric window** is a wavelength region where the atmosphere transmits radiation relatively effectively. Sensors are designed around wavelength regions that carry useful information and can reach the instrument.

### Scattering
- **Rayleigh scattering:** strongest when particles are much smaller than the wavelength; shorter visible wavelengths are scattered more strongly. This contributes to the blue appearance of the daytime sky.
- **Mie scattering:** important for particles with sizes comparable to the wavelength, including many aerosols and droplets; often less strongly wavelength-selective than Rayleigh scattering.
- **Nonselective scattering:** occurs when particles are much larger than the wavelength, such as many cloud droplets; visible wavelengths can be scattered similarly, helping clouds look white.

**Aerosols** are tiny solid particles or liquid droplets suspended in air, such as dust, smoke, sea salt, and sulfate particles. They can scatter and absorb radiation and influence cloud formation and climate.

## 6. Spectroscopy

Spectroscopy studies how radiation varies with wavelength. Atoms and molecules interact with particular wavelengths, producing characteristic spectral patterns.

| Spectrum | Appearance | Interpretation |
|---|---|---|
| Continuous | Broad, smooth range of wavelengths | No prominent discrete gaps/lines in the observed range |
| Emission | Bright lines or bands | A substance emits at characteristic wavelengths |
| Absorption | Dark lines or reduced intensity | A substance absorbs selected wavelengths from a background spectrum |

```text
Relative
intensity
  ^
  | Continuous:  ─────────────────────
  |
  | Emission:    ────|──────|─────────
  |
  | Absorption:  ────\____/──\____/───
  +------------------------------------> Wavelength
```

Greenhouse and trace gases can be identified or quantified because they absorb radiation in characteristic spectral bands. Actual retrievals require calibration, atmospheric modeling, and careful treatment of overlapping absorption features.

## 7. Blackbody radiation

A **blackbody** is an idealized object that absorbs all incident radiation and emits a spectrum determined by its temperature. Real surfaces are not perfect blackbodies, but the model is useful for understanding thermal emission.

### Wien's displacement law

\[
\lambda_{\max}=\frac{b}{T}
\]

- \(\lambda_{\max}\): wavelength of peak emission (m)
- \(T\): absolute temperature (K)
- \(b\): Wien constant, approximately \(2.898\times10^{-3}\ \mathrm{m\,K}\)

Hotter objects peak at shorter wavelengths.

### Stefan–Boltzmann law

\[
M=\sigma T^4
\]

- \(M\): emitted power per unit area for an ideal blackbody (W/m²)
- \(\sigma\): Stefan–Boltzmann constant, approximately \(5.670\times10^{-8}\ \mathrm{W\,m^{-2}\,K^{-4}}\)
- \(T\): temperature in kelvin

A temperature ratio can be compared without calculating absolute power:

\[
\frac{M_2}{M_1}=\left(\frac{T_2}{T_1}\right)^4
\]

### Rayleigh–Jeans law

The Rayleigh–Jeans law is a classical approximation to blackbody spectral radiance at long wavelengths (low frequencies). In wavelength form:

\[
B_\lambda(T)\approx\frac{2ckT}{\lambda^4}
\]

It is an approximation, not a replacement for Planck's full law at all wavelengths. Know its long-wavelength role and why classical physics fails at short wavelengths.

### Worked examples
**Wien:** At 300 K,

\[
\lambda_{\max}=\frac{2.898\times10^{-3}}{300}
=9.66\times10^{-6}\ \mathrm{m}=9.66\ \mu\mathrm{m}
\]

**Stefan–Boltzmann ratio:** Compare 330 K with 300 K:

\[
(330/300)^4=1.464
\]

The 330 K blackbody emits about 1.46 times as much power per unit area.

## 8. Orbits and Kepler's laws

A satellite's orbit affects coverage, viewing geometry, revisit opportunities, and illumination conditions.

### Kepler's laws
1. **First law:** Orbits are ellipses, with the central body at one focus.
2. **Second law:** A line from the satellite to the central body sweeps out equal areas in equal times; orbital speed is greater near periapsis and lower near apoapsis.
3. **Third law:** The square of orbital period is proportional to the cube of the orbit's semi-major axis:

\[
T^2\propto a^3
\]

For objects orbiting the same central body, a larger semi-major axis means a longer orbital period.

### Orbit types

| Orbit | Description | Common use/feature |
|---|---|---|
| LEO | Low Earth orbit | Relatively close; useful for detailed Earth observation |
| MEO | Medium Earth orbit | Between LEO and high Earth orbit |
| HEO | High Earth orbit | Higher-altitude orbit; broad coverage and longer period |
| Geosynchronous | Orbital period matches Earth's rotation (sidereal day) | Satellite returns to similar Earth-relative geometry |
| Geostationary | Circular, equatorial, prograde geosynchronous orbit | Appears fixed over one equatorial longitude |
| Polar | Passes near both poles as Earth rotates below | Enables broad global coverage over time |
| Sun-synchronous | Orbit precesses to maintain nearly constant local solar time at a given latitude | Similar illumination for repeat optical observations |

**Do not confuse:** Every geostationary orbit is geosynchronous, but not every geosynchronous orbit is geostationary. A geosynchronous orbit can be inclined or elliptical, so the satellite may appear to move in the sky.

## 9. Imaging geometry, resolution, and coverage

| Term | Definition | What it affects |
|---|---|---|
| Angular resolution | Ability to distinguish small angular separations | Detecting fine detail |
| IFOV | Instantaneous Field of View of one detector element | Ground footprint of one sample |
| GSD | Ground Sample Distance; ground spacing represented by adjacent image samples/pixels | Pixel-scale spatial detail |
| FOV | Total Field of View of the instrument | Overall angular scene width |
| Swath | Ground width observed during a pass | Area covered per pass |
| Orbital period | Time for one orbit | How often the satellite circles Earth |
| Revisit period | Time between observation opportunities for a location | How frequently a site can be observed |
| Framerate | Rate at which image frames are acquired | Sampling frequency along the motion path |

A simplified nadir-looking approximation is:

\[
\mathrm{GSD}\approx H\times\mathrm{IFOV}
\]

where \(H\) is sensor altitude and IFOV is in radians. This approximation assumes small angles and near-nadir viewing. Actual geometry can be more complicated.

- Lower altitude generally reduces the ground footprint for the same angular IFOV.
- Smaller IFOV generally produces smaller GSD and finer spatial sampling.
- Wider FOV or larger swath generally covers more ground per pass, but may involve tradeoffs in viewing geometry or detail.
- Revisit period is **not** the same as orbital period. A satellite can orbit many times before its ground track provides a suitable observation of a particular location.
- Clouds, daylight, pointing limits, and data collection schedules can affect usable revisit.

### Quick comparison
A 10 m GSD image samples the ground more finely than a 100 m GSD image. The 10 m image does not automatically have better spectral or radiometric resolution; those are different properties.

## 10. Common misconceptions

- A satellite image is not always a natural-color photograph.
- Brightness does not always mean temperature.
- Infrared does not automatically mean active sensing.
- A radar image is a measurement product, not an ordinary photograph.
- A satellite's orbital period is not its revisit period.
- Smaller pixels do not guarantee better accuracy in every measurement.
- A sensor can measure radiation, while a derived product estimates a physical quantity from those measurements.
