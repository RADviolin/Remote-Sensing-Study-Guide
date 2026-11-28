# 04 — Climate processes

## 1. Weather versus climate

- **Weather** describes atmospheric conditions over short periods: hours to days.
- **Climate** describes statistical patterns and variability over longer periods, commonly decades.

A heat wave is a weather extreme. A changing frequency or intensity of heat waves can be part of a climate trend. A single event alone does not establish a long-term climate trend.

## 2. Greenhouse effect

Earth receives much of its solar energy at relatively short wavelengths. The surface absorbs energy and emits thermal infrared radiation. Greenhouse gases absorb and emit infrared radiation in characteristic bands, affecting how energy moves through the atmosphere and to space.

```mermaid
flowchart TD
    A[Sunlight enters atmosphere] --> B[Some reflected to space]
    A --> C[Surface absorbs energy]
    C --> D[Surface emits infrared radiation]
    D --> E[Greenhouse gases absorb at specific bands]
    E --> F[Atmosphere emits infrared in multiple directions]
    F --> G[Energy eventually escapes to space]
```

The greenhouse effect is a natural process. Increasing concentrations of long-lived greenhouse gases alter the climate system's energy balance.

## 3. Important gases and aerosols

| Substance | Formula / group | Climate and atmospheric relevance |
|---|---|---|
| Carbon dioxide | CO₂ | Long-lived greenhouse gas; central to carbon cycle and fossil-fuel emissions |
| Water vapor | H₂O | Greenhouse gas; concentration strongly responds to temperature and circulation; important feedback |
| Methane | CH₄ | Potent greenhouse gas over climate-relevant time horizons; sources include wetlands, agriculture, fossil fuels |
| Nitrous oxide | N₂O | Long-lived greenhouse gas; linked to soils, agriculture, and nitrogen cycling |
| Sulfur dioxide | SO₂ | Trace gas and aerosol precursor; can form sulfate aerosols |
| Ozone | O₃ | Greenhouse gas; effects depend on altitude (stratospheric ozone also absorbs UV) |
| CFCs | Chlorofluorocarbons | Halogenated gases; many are strong greenhouse gases and affect stratospheric ozone |
| HFCs | Hydrofluorocarbons | Halogenated greenhouse gases; generally do not deplete ozone like CFCs |
| Ammonia | NH₃ | Reactive nitrogen gas; contributes to atmospheric particle formation |
| Other halogenated gases | Various | Some are potent greenhouse gases; identify the specific gas if supplied |

### Greenhouse gases versus aerosols
Greenhouse gases absorb and emit radiation at specific wavelengths. Aerosols are particles/droplets that can scatter and absorb radiation and influence clouds. Their net climate effect depends on type, altitude, location, size, and cloud interactions.

## 4. Factors that influence climate

The rules name:
- Solar activity.
- Volcanic activity.
- Earth's orbit and seasons.
- Atmospheric circulation.
- Ocean circulation.

### Solar activity
Changes in solar output affect incoming energy. Solar variability is one natural influence on climate, but it does not explain all modern climate change.

### Volcanic activity
Large explosive eruptions can inject sulfur-containing gases into the stratosphere, where sulfate aerosols reflect some incoming sunlight and can cause temporary global cooling. Volcanoes also emit CO₂, but typical volcanic CO₂ emissions are much smaller than current human emissions.

### Earth's orbit and seasons
Earth's axial tilt, orbital eccentricity, and precession change the distribution of sunlight by latitude and season over long timescales. Seasons are primarily caused by Earth's axial tilt, not by large seasonal changes in Earth–Sun distance.

### Atmospheric circulation
Winds transport heat, moisture, aerosols, and gases. Circulation patterns influence rainfall, temperature, storm tracks, and regional climate.

### Ocean circulation
Ocean currents redistribute heat and influence regional climate. The ocean also stores and exchanges large amounts of heat and carbon with the atmosphere.

## 5. El Niño–Southern Oscillation (ENSO)

ENSO is a coupled ocean–atmosphere pattern in the tropical Pacific. It has three broad phases:

| Phase | Tropical Pacific sea-surface temperature | Broad atmospheric/ocean pattern |
|---|---|---|
| El Niño | Warmer than average in the central/eastern equatorial Pacific | Weakened trade winds and shifted tropical rainfall patterns |
| La Niña | Cooler than average in the central/eastern equatorial Pacific | Often stronger trade winds and altered rainfall patterns |
| Neutral | No sustained El Niño or La Niña pattern | Conditions closer to long-term average |

ENSO affects regional precipitation, drought, floods, temperature, storms, marine ecosystems, and agriculture. Impacts vary by region and event; do not assume every El Niño or La Niña produces identical local weather.

### Remote-sensing connections
- Sea-surface temperature maps reveal ocean temperature patterns.
- Satellite precipitation products reveal rainfall distribution.
- Cloud imagery and atmospheric observations show changes in convection and circulation.
- Time series help distinguish phases and compare events.

## 6. Carbon cycle

The carbon cycle moves carbon among the atmosphere, biosphere, oceans, soils, and geologic reservoirs.

```mermaid
flowchart TD
    A[Atmospheric CO₂] <--> B[Ocean surface]
    A -->|Photosynthesis| C[Plants]
    C -->|Respiration and decay| A
    C --> D[Soil organic carbon]
    D -->|Decomposition| A
    D --> E[Long-term storage]
    F[Fossil fuels] -->|Combustion| A
    G[Land-use change / deforestation] -->|Emissions and reduced uptake| A
```

Important processes:
- **Photosynthesis:** plants take up CO₂ and store carbon in biomass.
- **Respiration:** organisms release CO₂ as they use stored chemical energy.
- **Decomposition:** microbes break down organic matter, releasing carbon.
- **Combustion:** burning biomass or fossil fuels releases stored carbon.
- **Ocean–atmosphere exchange:** CO₂ moves in both directions depending on conditions.
- **Long-term storage:** carbon can be stored in sediments, rocks, and fossil reservoirs.

Human influences include fossil-fuel combustion, cement production, and land-use change. Remote sensing can observe atmospheric CO₂ distributions, vegetation, fire, and land-cover change, but no single sensor measures the entire carbon cycle.

## 7. Nitrogen cycle

Nitrogen is essential for proteins and nucleic acids. Most atmospheric nitrogen is N₂, which most organisms cannot use directly.

```mermaid
flowchart TD
    A[Atmospheric N₂] -->|Nitrogen fixation| B[Ammonia / ammonium]
    B -->|Nitrification| C[Nitrite then nitrate]
    C -->|Assimilation| D[Plants and organisms]
    D -->|Waste and decomposition| E[Organic nitrogen]
    E -->|Ammonification| B
    C -->|Denitrification| A
```

| Process | What happens |
|---|---|
| Nitrogen fixation | N₂ is converted into biologically usable nitrogen compounds |
| Nitrification | Microbes oxidize ammonium toward nitrite and nitrate |
| Assimilation | Plants and microbes take up inorganic nitrogen and incorporate it into organic molecules |
| Ammonification | Decomposers convert organic nitrogen into ammonium |
| Denitrification | Microbes convert nitrate into gaseous nitrogen forms, returning nitrogen to the atmosphere |

Human influences include synthetic fertilizer production/use, fossil-fuel combustion, livestock and manure management, and land-use changes. Excess reactive nitrogen can contribute to eutrophication, air pollution, and nitrous oxide emissions.

## 8. Climate-change effects named in the event scope

### Clouds and rainfall
Clouds affect Earth's energy budget by reflecting sunlight and absorbing/emitting infrared radiation. Changes in cloud amount, height, thickness, and type can produce different warming or cooling effects. Rainfall patterns respond to moisture, circulation, and temperature.

### Flooding
Flood risk can be affected by extreme precipitation, snowmelt, storm surge, sea-level rise, land cover, drainage, and river management. Remote sensing can map flood extent and monitor changes, but local risk depends on more than rainfall alone.

### Sea-level rise
Global mean sea level rises mainly through ocean thermal expansion and added water from melting land ice. Local relative sea level also depends on vertical land motion, currents, winds, and gravity-related effects.

### Heat waves
Heat waves are periods of unusually high temperature relative to local conditions. Remote sensing can map land-surface temperature and observe atmospheric patterns. Land-surface temperature and air temperature are not identical.

### Wildfires and atmospheric effects
Wildfires emit smoke aerosols and gases, including CO₂ and other compounds. Satellite imagery can map burn scars, active fire, smoke transport, and vegetation recovery. Aerosol effects depend on particle properties and altitude.

### Vegetation and biome distributions
Temperature, precipitation, seasonality, soil, disturbance, and human land use influence vegetation. Long-term climate shifts can alter biome boundaries, growing seasons, drought stress, and ecosystem composition.

## 9. Cause, evidence, and uncertainty

For a strong climate explanation:
1. Name the observed variable.
2. Describe the measured change.
3. Identify the mechanism linking the change to climate.
4. Separate natural variability from long-term trends where possible.
5. State what the data cannot establish by themselves.

A satellite image is evidence, but interpretation requires physical understanding, context, and uncertainty awareness.
