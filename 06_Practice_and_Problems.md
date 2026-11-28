# 06 — Worked problems and practice test

Try each question before reading the answer key. Show units and explain reasoning in words.

## Part A — Short-answer practice

1. A sensor transmits microwave pulses and measures the returned signal. Is it active or passive? Explain.
2. Put gamma, visible, infrared, and microwave in order from shortest to longest wavelength.
3. Which has greater photon energy: 450 nm or 900 nm light? Why?
4. What is the difference between radar altimetry and space-based gravimetry?
5. Why can a lidar profile provide information that a standard overhead image may not?
6. Explain the difference between orbital period and revisit period.
7. What does GSD represent?
8. Why must a student read the legend before interpreting a false-color image?
9. Why is a single satellite image insufficient to prove a long-term climate trend?
10. Explain one way aerosols can influence Earth's energy balance.

## Part B — Calculations

### 1. Frequency from wavelength
A sensor observes radiation with wavelength \(6.0\times10^{-7}\) m. Calculate its frequency.

### 2. Photon energy
Calculate the energy of a photon with frequency \(5.0\times10^{14}\) Hz. Use \(h=6.626\times10^{-34}\ \mathrm{J\,s}\).

### 3. Wien's law
Calculate the peak wavelength for a blackbody at 290 K. Give your answer in micrometers.

### 4. Stefan–Boltzmann ratio
A blackbody warms from 280 K to 308 K. By what factor does its emitted power per unit area change?

### 5. NDVI
A pixel has NIR reflectance 0.72 and red reflectance 0.18. Calculate NDVI.

### 6. Percent change
A measured value changes from 250 to 275. Calculate the percent change.

### 7. Rate
A sea-level dataset changes from 4 mm to 16 mm over 6 years. Calculate the average rate of change.

### 8. Albedo
A surface has albedo 0.65. What fraction of incoming solar energy is absorbed in the simplified model?

### 9. Temperature conversion
Convert 18°C to kelvin.

### 10. Exponential model
A quantity follows \(X(t)=20+40e^{-0.2t}\). Find \(X(0)\). What value does it approach as time becomes very large?

## Part C — Satellite and instrument identification

Match the clue to the best listed system/instrument.

1. Atmospheric CO₂ distribution.
2. Vertical profiles of clouds and aerosols using lidar.
3. Cloud-profiling radar.
4. Global precipitation observations.
5. Sea-surface height by radar altimetry.
6. Gravity-field changes associated with mass redistribution.
7. Frequent weather monitoring of a fixed broad region.
8. Thermal infrared ecosystem/surface observations.
9. Atmospheric temperature sounding using microwave observations.
10. Broadband radiative energy flux.

## Part D — Data interpretation scenarios

### Scenario 1: Smoke plume
A satellite product shows an elongated aerosol plume extending downwind from a wildfire. The legend gives aerosol optical depth (AOD).

Answer:
- What variable is mapped?
- What does a higher AOD generally indicate?
- Name two reasons not to equate AOD directly with ground-level air quality.
- Explain one way the aerosol plume may affect radiation.

### Scenario 2: Sea level
A time series of satellite-altimeter sea-surface height shows an upward trend over several decades.

Answer:
- What does altimetry measure?
- Name two major physical contributions to global mean sea-level rise.
- Why might local sea-level trends differ from the global average?
- What independent information could gravity measurements provide?

### Scenario 3: Vegetation composite
A false-color composite assigns near-infrared to the red display channel. Healthy vegetation appears bright red.

Answer:
- Why does vegetation reflect strongly in near-infrared?
- Does red necessarily mean high temperature?
- What additional band would be needed to calculate NDVI?

### Scenario 4: Radiation budget
A graph shows absorbed incoming energy exceeding outgoing energy for a sustained interval.

Answer:
- What is the net energy tendency?
- What temperature tendency would be expected if the imbalance persists?
- Name one atmospheric or surface process that could alter the balance.

### Scenario 5: Orbit and coverage
Satellite A has a smaller GSD than Satellite B but a narrower swath.

Answer:
- Which satellite samples smaller ground features more finely?
- Which may cover more ground in one pass?
- Why is it not possible to decide which is “better” without knowing the task?

## Answer key

### Part A
1. Active: it transmits its own signal and measures the return.
2. Gamma → visible → infrared → microwave.
3. 450 nm: shorter wavelength means higher frequency and higher photon energy.
4. Radar altimetry measures distance to the surface and estimates surface height; gravimetry detects gravity-field changes associated with mass redistribution.
5. Lidar measures return signals by range/time and can resolve vertical layers or profiles.
6. Orbital period is time for one orbit; revisit is time between observation opportunities for a particular location.
7. Ground Sample Distance: ground spacing represented by adjacent image samples/pixels.
8. Display colors are assigned by band combinations or product scales; colors have no universal meaning.
9. A single image is a snapshot; a trend requires repeated observations over time and appropriate context.
10. Aerosols can scatter and absorb radiation; their net effect depends on type, altitude, location, and cloud interactions.

### Part B
1. \(f=c/\lambda=(3.00\times10^8)/(6.0\times10^{-7})=5.0\times10^{14}\) Hz.
2. \(E=hf=(6.626\times10^{-34})(5.0\times10^{14})=3.31\times10^{-19}\) J.
3. \(\lambda_{\max}=2.898\times10^{-3}/290=9.99\times10^{-6}\) m ≈ 9.99 µm.
4. Ratio \(=(308/280)^4=(1.10)^4=1.4641\). About 1.46 times the original emission.
5. \(NDVI=(0.72-0.18)/(0.72+0.18)=0.54/0.90=0.60\).
6. \((275-250)/250\times100=10\%\).
7. \((16-4)/6=2\) mm/year.
8. Absorbed fraction \(=1-0.65=0.35\), or 35%.
9. \(18+273.15=291.15\) K.
10. \(X(0)=20+40=60\). As \(t\) becomes very large, the exponential term approaches zero, so \(X\) approaches 20.

### Part C
1. OCO-2.
2. CALIPSO.
3. CloudSat.
4. GPM.
5. JASON.
6. GRACE.
7. GOES.
8. ECOSTRESS.
9. ATMS.
10. CERES on Suomi NPP.

### Part D — Strong response elements
**Scenario 1:** AOD; higher AOD means greater column aerosol extinction; it is a column measurement and depends on aerosol height/type and retrieval assumptions; aerosols scatter and absorb radiation.

**Scenario 2:** Altimetry estimates sea-surface height; thermal expansion and added ocean mass from land-ice melt; currents, winds, gravity, and vertical land motion cause regional differences; gravity data can reveal mass redistribution.

**Scenario 3:** Leaf internal structure scatters near-infrared strongly; no, red is a display assignment; red and NIR reflectance are required.

**Scenario 4:** Net energy gain; warming tendency; examples include greenhouse gases, clouds, aerosols, and surface albedo.

**Scenario 5:** A has finer spatial sampling; B may cover more area per pass; the best choice depends on whether detail or broad coverage is the priority.

## Short mock test

1. Define attenuation and name two processes that can cause it.
2. State the three Kepler laws in concise form.
3. Explain why geostationary orbit is useful for weather monitoring.
4. Distinguish a continuous, emission, and absorption spectrum.
5. Explain why greenhouse gases absorb selected infrared wavelengths rather than all wavelengths equally.
6. Compare a positive and negative climate feedback.
7. Describe the carbon cycle's connection to atmospheric CO₂.
8. Describe the role of denitrification in the nitrogen cycle.
9. Explain how ENSO can influence regional rainfall.
10. A graph's slope is negative. What does that mean, and why must units still be stated?
11. Explain why a surface temperature product is not identical to a near-surface air temperature observation.
12. A satellite has an orbital period of 100 minutes. Can you conclude that it observes the same location every 100 minutes? Explain.
13. If albedo rises from 0.25 to 0.40, what happens to the absorbed fraction in the simplified model?
14. If a blackbody's absolute temperature doubles, by what factor does its peak wavelength change?
15. If a blackbody's absolute temperature doubles, by what factor does its emitted power per unit area change?

### Mock test answer guide
1. Attenuation is signal reduction; absorption and scattering can contribute.
2. Elliptical orbits; equal areas in equal times; \(T^2\propto a^3\).
3. It remains over approximately the same equatorial location and can observe rapid weather changes frequently.
4. Continuous is broad spectrum; emission has bright features; absorption has reduced/dark features.
5. Molecular energy states create wavelength-specific absorption bands.
6. Positive amplifies; negative counteracts the initial change.
7. Photosynthesis, respiration, decomposition, ocean exchange, combustion, and storage move carbon among reservoirs.
8. Converts nitrate toward gaseous nitrogen forms, returning nitrogen to the atmosphere.
9. ENSO changes tropical Pacific ocean-atmosphere conditions and shifts circulation and precipitation patterns.
10. The measured quantity decreases as the independent variable increases; units identify the rate, e.g. mm/year.
11. One is radiometric surface-skin temperature; the other is air temperature measured in the atmosphere.
12. No. Ground track, swath, viewing geometry, and observation opportunities determine revisit.
13. Absorbed fraction falls from 0.75 to 0.60.
14. Peak wavelength is halved, by Wien's law.
15. Emitted power increases by \(2^4=16\), by Stefan–Boltzmann.
