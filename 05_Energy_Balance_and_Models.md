# 05 — Energy balance and climate models

## 1. Earth's energy budget

Earth's climate is influenced by the balance between incoming solar radiation and outgoing energy. Some incoming sunlight is reflected; the rest is absorbed by the atmosphere and surface. Earth emits thermal infrared radiation.

```text
                    INCOMING SOLAR
                         ↓
                ┌─────────────────┐
                │   Atmosphere    │ ← some energy reflected
                └────────┬────────┘
                         ↓
                  Surface absorbs
                         ↓
                Surface emits IR ↑
                         ↑
        Atmosphere absorbs and emits IR
                 ↑              ↓
             to space       back downward
```

A simplified global energy-balance statement:

\[
\text{Net energy}=\text{absorbed incoming energy}-\text{outgoing energy}
\]

| Condition | Result |
|---|---|
| Absorbed incoming > outgoing | Energy accumulates; warming tendency |
| Absorbed incoming < outgoing | Energy is lost; cooling tendency |
| Absorbed incoming = outgoing | Energy balance / equilibrium in the simplified model |

The real climate system includes heat storage in oceans, land, ice, and atmosphere, plus transport between regions. A global average model is a simplification.

## 2. Albedo

**Albedo** is the fraction of incoming radiation reflected by a surface or system. It ranges from 0 (no reflection) to 1 (all reflected) in the idealized definition.

\[
\alpha=\frac{\text{reflected solar radiation}}{\text{incoming solar radiation}}
\]

\[
\text{absorbed fraction}=1-\alpha
\]

| Surface / condition | Typical relative albedo |
|---|---|
| Fresh snow | High |
| Sea ice / many clouds | Often high, varies with condition |
| Vegetation | Moderate and wavelength-dependent |
| Ocean | Often low at many sun angles, but strongly angle-dependent |
| Dark asphalt | Low |

**Example:** If albedo is 0.30, then 30% is reflected and 70% is absorbed in this simplified calculation.

Albedo depends on wavelength, viewing angle, surface condition, cloud properties, and illumination. A single albedo value is an approximation.

## 3. Radiative forcing

Radiative forcing describes a change in Earth's energy balance caused by a factor such as greenhouse gases, aerosols, solar changes, or surface reflectivity. It is often expressed in W/m².

- Positive forcing tends to warm the climate system.
- Negative forcing tends to cool the climate system.

Examples:
- Increased greenhouse gases generally produce positive forcing by reducing the rate at which infrared energy escapes to space.
- Increased reflective aerosol loading can produce negative forcing, though aerosol-cloud effects are complex.
- Reduced snow/ice cover lowers albedo and can increase absorbed sunlight.

## 4. Climate feedback loops

A feedback is a process that responds to an initial change and affects that change.

### Positive feedback
Amplifies the initial change.

**Ice–albedo example:**

```mermaid
flowchart TD
    A[Initial warming] --> B[Snow / ice melts]
    B --> C[Surface albedo decreases]
    C --> D[More sunlight absorbed]
    D --> E[Additional warming]
    E --> B
```

### Negative feedback
Counteracts the initial change. For example, a warming response may increase outgoing infrared radiation, which tends to oppose further warming. Actual climate feedback strengths depend on the full system and timescale.

**Do not confuse:** “Positive” does not mean good, and “negative” does not mean bad. The words describe whether the feedback amplifies or opposes the initial change.

## 5. Stefan–Boltzmann law and Earth

For an ideal blackbody:

\[
F=\sigma T^4
\]

where \(F\) is emitted power per unit area (W/m²), \(\sigma=5.670\times10^{-8}\ \mathrm{W\,m^{-2}\,K^{-4}}\), and \(T\) is temperature in kelvin.

For a simplified graybody with emissivity \(\epsilon\):

\[
F=\epsilon\sigma T^4
\]

An idealized planetary energy balance often uses a globally averaged incoming solar flux \(S/4\), because a planet intercepts sunlight over a disk but distributes energy over its full spherical surface. With planetary albedo \(\alpha\):

\[
\frac{S(1-\alpha)}{4}=\sigma T_e^4
\]

Therefore:

\[
T_e=\left(\frac{S(1-\alpha)}{4\sigma}\right)^{1/4}
\]

where:
- \(S\) is solar irradiance at the planet (W/m²),
- \(\alpha\) is planetary albedo,
- \(T_e\) is effective radiating/equilibrium temperature (K).

This simplified model ignores the detailed greenhouse effect, atmospheric structure, clouds, heat transport, and internal heat storage. It is useful for reasoning about how albedo and incoming solar energy affect equilibrium temperature.

### Example
If albedo increases while solar irradiance stays constant, \(S(1-\alpha)/4\) decreases. The equilibrium temperature in this simplified model decreases.

If the atmosphere changes how efficiently infrared radiation escapes to space, the surface/troposphere may warm even though the planet must still balance energy over the long term at the top of the atmosphere.

## 6. Heating and cooling functions

The event includes linear, piecewise-linear, and exponential functions for changes in heating and cooling rates over time. No calculus is required.

### Linear model

\[
T(t)=T_0+rt
\]

- \(T_0\): starting temperature
- \(r\): constant rate
- \(t\): elapsed time

Example: temperature rises from 12°C to 20°C in 4 hours.

\[
r=(20-12)/4=2\ ^\circ\mathrm{C/hour}
\]

### Piecewise-linear model
Different straight-line equations apply over different time intervals. The slope changes at a breakpoint.

```text
Temperature
   ^
   |            /----
   |          /
   |        /
   |_______/________________> Time
        rate changes
```

To solve, identify the interval containing the requested time and use that interval's equation. Check whether the model is continuous at the breakpoint if the question requires it.

### Exponential approach to an equilibrium

A common first-order model is:

\[
T(t)=T_{\infty}+(T_0-T_{\infty})e^{-kt}
\]

- \(T_\infty\): long-term limiting temperature
- \(T_0\): starting temperature
- \(k\): positive rate constant (1/time)
- \(t\): time

The difference from the limiting value shrinks exponentially. Change is usually faster at first and slows as the system approaches the limit.

### Comparing model shapes

| Model | Rate behavior | Graph |
|---|---|---|
| Linear | Constant rate | Straight line |
| Piecewise linear | Constant rate within each interval; changes at breakpoints | Connected line segments |
| Exponential approach | Rate magnitude decreases toward a limit | Curved approach / leveling off |

## 7. Climate model reasoning checklist

When given a model or graph:
1. Identify the dependent variable and its units.
2. Identify the independent variable and its units.
3. Read the time interval and baseline.
4. Determine whether the model is linear, piecewise, or exponential.
5. Calculate the rate or change requested.
6. Interpret the sign and magnitude.
7. Connect the model to energy gain/loss or a physical process.
8. State the model's limitations.

## 8. Common mistakes
- Using Celsius in a Stefan–Boltzmann or Wien calculation. Use kelvin.
- Forgetting the fourth power in Stefan–Boltzmann.
- Treating albedo as the absorbed fraction; it is the reflected fraction.
- Saying positive feedback is necessarily beneficial.
- Assuming equilibrium means no energy is entering or leaving; it means net energy change is zero in the model.
- Confusing Earth's effective radiating temperature with the average surface temperature.
- Treating a simple equilibrium model as a full climate model.
