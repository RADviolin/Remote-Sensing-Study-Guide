# 03 — Image and dataset interpretation

This is the largest approximate portion of the event. The goal is to interpret what the data actually show, not guess based on colors or a familiar satellite name.

## 1. The seven-step interpretation method

1. **Read the caption and metadata:** satellite, instrument, date/time, geographic area, units, and product name.
2. **Identify the measurement:** reflected light, emitted thermal radiation, radar return, lidar profile, gravity change, or retrieved gas concentration.
3. **Read the legend:** determine what each color, symbol, or line represents and its units.
4. **Describe the pattern:** location, direction, maximum/minimum, gradient, plume, boundary, or change.
5. **Quantify:** calculate differences, rates, ratios, percentages, averages, or anomalies when data allow.
6. **Explain the physical process:** scattering, absorption, emission, precipitation, motion, mass redistribution, circulation, etc.
7. **Connect to climate:** forcing, feedback, climate process, or Earth-system effect.

## 2. Never assume a color means a physical quantity

A red pixel may represent:
- High temperature in a thermal product.
- Healthy vegetation in a particular false-color composite.
- High radar backscatter.
- A high concentration or anomaly in a mapped dataset.
- A category selected by a cartographer.

The **legend and product definition control the meaning**.

## 3. Natural-color and false-color imagery

### Natural-color / true-color
A composite approximating human vision, commonly using red, green, and blue visible bands. It can help identify clouds, water, vegetation, urban areas, and sediment, but appearance is affected by atmosphere, illumination, and processing.

### False-color
A composite assigns non-visible bands or different band combinations to display colors. For example, near-infrared may be assigned to the red display channel. Healthy vegetation reflects strongly in near-infrared, so it can appear bright red in a common false-color composite.

**Never memorize “red = vegetation” without checking the band assignment.**

## 4. Vegetation and spectral response

Leaves absorb much visible red and blue light for photosynthesis and reflect more green light, which contributes to their green appearance. Healthy vegetation often reflects strongly in near-infrared because of leaf internal structure.

A simplified spectral signature:

```text
Reflectance
  high |                          ______ Near-IR plateau
       |                         /
       |                        /
       |       green bump      /
       |      /\              /
  low  |_____/  \____red_____/________________
       +--------------------------------------> Wavelength
          Blue   Green   Red    Near-infrared
```

Vegetation indices compare spectral bands to estimate vegetation properties. The index is a proxy and should not be treated as a direct measurement of every aspect of plant health.

### NDVI — Normalized Difference Vegetation Index

\[
NDVI=\frac{NIR-Red}{NIR+Red}
\]

- NIR: near-infrared reflectance
- Red: red-band reflectance
- Typical theoretical range: −1 to +1

General interpretation (context matters):
- Higher positive values often indicate dense, green vegetation.
- Values near zero often indicate bare soil or sparse vegetation.
- Negative values can indicate water, snow, clouds, or other non-vegetated surfaces.

**Example:** NIR = 0.60 and Red = 0.20:

\[
NDVI=(0.60-0.20)/(0.60+0.20)=0.50
\]

## 5. Clouds, precipitation, and extreme weather

When interpreting cloud or storm imagery, ask:
- Is this visible, infrared, water-vapor, microwave, or radar data?
- Is the image showing cloud-top temperature, cloud optical properties, precipitation, or motion?
- What time interval separates frames?
- Is the storm moving, strengthening, weakening, or changing structure?

Visible imagery depends on illumination. Thermal infrared imagery can observe emitted radiation at night. Radar can provide information about precipitation structure and motion depending on the instrument.

### Radar interpretation
Radar reflectivity is related to returned energy from targets such as raindrops, snow, hail, or other scatterers. Doppler velocity is related to motion along the radar beam. These are different variables and often appear in different products.

## 6. Aerosols and smoke

Aerosol optical depth (AOD) is a measure of how strongly aerosols reduce direct transmission of light through the atmospheric column at a specified wavelength. Higher AOD generally indicates more aerosol extinction along the path, but does not by itself identify aerosol type or surface-level air quality.

For a wildfire smoke plume:
1. Locate the plume and note its direction.
2. Identify whether the product is true-color, aerosol optical depth, lidar profile, or another variable.
3. Check the time and wind/circulation context.
4. Explain that smoke aerosols scatter and absorb radiation.
5. Avoid claiming a specific ground-level exposure from a column measurement unless supporting data are supplied.

## 7. Temperature datasets

- Read whether the map shows land-surface temperature, sea-surface temperature, cloud-top temperature, or atmospheric temperature.
- Check units: kelvin (K), degrees Celsius (°C), or another scale.
- Check whether values are absolute temperatures, anomalies, or departures from a baseline.
- A cold cloud top can indicate high cloud tops in some contexts, but the exact interpretation depends on the product and atmosphere.

Conversion:

\[
T(K)=T(^{\circ}C)+273.15
\]

\[
T(^{\circ}C)=T(K)-273.15
\]

## 8. Sea-level and ocean datasets

### Sea-surface height
Altimetry estimates the height of the sea surface relative to a reference. Long-term sea-level studies require corrections for tides, atmospheric effects, orbit, waves, and other influences.

### Sea-level rise mechanisms
- **Thermal expansion:** seawater expands as it warms.
- **Added ocean mass:** melting land ice adds water to the ocean.
- **Regional variability:** currents, winds, gravity, and vertical land motion make local sea-level change differ from the global average.

GRACE-type gravity data provide information about mass changes; altimetry provides sea-surface height. Combining independent measurement types can strengthen an explanation.

## 9. Graph and dataset skills

### Difference

\[
\Delta y=y_2-y_1
\]

### Rate / slope

\[
m=\frac{\Delta y}{\Delta t}=\frac{y_2-y_1}{t_2-t_1}
\]

Include units, such as °C/year or mm/year.

### Percent change

\[
\%\ \mathrm{change}=\frac{\mathrm{new}-\mathrm{old}}{\mathrm{old}}\times100\%
\]

A negative result indicates a decrease relative to the starting value.

### Mean

\[
\bar{x}=\frac{x_1+x_2+\cdots+x_n}{n}
\]

### Anomaly
An anomaly is a value minus a stated baseline or average:

\[
\mathrm{anomaly}=x-\bar{x}_{baseline}
\]

A +2 °C anomaly means 2 °C above the stated baseline, not necessarily an absolute temperature of 2 °C.

### Correlation and causation
Two variables changing together does not prove that one caused the other. A strong explanation identifies a plausible physical mechanism and considers other influences.

## 10. Uncertainty and limitations

Consider:
- Spatial resolution: can the sensor resolve the feature?
- Temporal resolution/revisit: was the event observed often enough?
- Clouds and atmospheric interference.
- Calibration and retrieval assumptions.
- Measurement uncertainty and missing data.
- Baseline choice and time period.
- Whether a product measures the variable directly or estimates it from other measurements.

## 11. Practice image-analysis template

Use this paragraph structure:

> The dataset shows **[variable]** over **[region]** during **[time period]**. The legend indicates that **[color/value]** represents **[meaning and units]**. The strongest pattern is **[location/direction/magnitude]**. This is consistent with **[physical process]** because **[mechanism]**. One limitation is **[resolution, clouds, time coverage, uncertainty, or other factor]**.

## 12. Common traps

- Do not interpret color without a legend.
- Do not call every temperature product “air temperature.”
- Do not equate radar reflectivity with rainfall rate without a retrieval context.
- Do not confuse sea-surface height with ocean mass.
- Do not infer a long-term trend from one image.
- Do not infer causation from correlation alone.
- Do not ignore units, dates, baselines, or missing data.
