# Remote Sensing Study Guide

This guide connects the satellites used in Science Olympiad Remote Sensing with the measurements they make. It covers instruments, image interpretation, climate processes, and Earth’s energy balance.

For a broader review of radiation, orbits, image geometry, and satellite datasets, see the [Remote Sensing Study Guide](remote-sensing-study-guide.md).

> Event rules vary by season and division. Check the current Science Olympiad rules for the exact topics, permitted references, and event format. Some missions below produce profiles, spectra, or measurements rather than ordinary camera-like images.

## 1. Instrumentation and satellite missions

### At a glance

| Mission / instrument | Platform and orbit | Main instrument or measurement | What it observes well |
|---|---|---|---|
| **MODIS on Aqua** | Aqua, sun-synchronous polar orbit; afternoon equator crossing | MODIS multispectral radiometer, 36 bands | Clouds, aerosols, fires, vegetation, snow/ice, ocean color, and land/sea-surface temperature |
| **CALIPSO** | Sun-synchronous orbit, in the A-Train formation | CALIOP lidar; also a wide-field camera and infrared imager | Vertical profiles of clouds and aerosols, cloud layers, aerosol layers, and their heights |
| **CloudSat** | Sun-synchronous orbit, originally part of the A-Train | 94-GHz Cloud Profiling Radar | Vertical structure of clouds and precipitation, especially cloud layers difficult to see from the surface |
| **GOES** | Geostationary orbit | ABI multispectral imager; GLM lightning mapper on GOES-R series | Rapidly changing weather, cloud tops, storms, hurricanes, fires, volcanic ash, and lightning |
| **Suomi NPP** | Sun-synchronous polar orbit | VIIRS, CrIS, ATMS, OMPS, CERES | Day/night imagery, weather, temperature and humidity profiles, ozone, aerosols, fires, and radiation budget |
| **GPM** | Core Observatory in a non-sun-synchronous inclined orbit, with partner satellites | Dual-frequency precipitation radar (DPR) and GPM Microwave Imager (GMI) | Rain and snow intensity, storm structure, precipitation over land and ocean, and global precipitation patterns |
| **OCO-2** | Sun-synchronous polar orbit, near the A-Train | Three high-resolution grating spectrometers | Atmospheric carbon dioxide column abundance and its geographic variability |
| **Aura** | Sun-synchronous polar orbit, A-Train | OMI, MLS, and TES; HIRDLS observations ended in 2008 | Ozone, atmospheric chemistry, trace gases, aerosols, and vertical atmospheric structure |
| **PACE** | Sun-synchronous polar orbit | Ocean Color Instrument (OCI), SPEXone, HARP2 | Ocean color, phytoplankton, aerosols, clouds, and atmospheric particles |
| **TROPOMI on Sentinel-5P** | Sun-synchronous polar orbit | Imaging spectrometer | Atmospheric ozone, nitrogen dioxide, sulfur dioxide, carbon monoxide, methane, and aerosols |
| **ASTER on Terra** | Terra, sun-synchronous polar orbit | Visible/near-infrared, shortwave-infrared, and thermal-infrared instrument | Detailed land cover, surface temperature, volcanoes, glaciers, elevation, and geological features |
| **ECOSTRESS** | International Space Station, variable low-Earth orbit | Imaging thermal radiometer | Land-surface temperature and plant water stress at different local times |
| **CrIS** | Suomi NPP and NOAA JPSS polar-orbiting satellites | Cross-track infrared Fourier transform spectrometer | Atmospheric temperature, water vapor, and trace-gas profiles; supports weather forecasting |

### MODIS on Aqua

MODIS is a passive multispectral radiometer with 36 bands spanning visible to thermal-infrared wavelengths. Aqua crosses the equator in the early afternoon on its descending orbit, complementing Terra’s morning observations. MODIS is used to track clouds, aerosols and smoke, active fires and burned-area context, vegetation, snow and sea ice, ocean color and chlorophyll, and land- and sea-surface temperature.

MODIS is valued for broad coverage and frequent repeat observations. Its pixels are generally coarser than Landsat or ASTER, so it is strong for regional-to-global patterns rather than detailed individual objects.

### CALIPSO

CALIPSO (Cloud-Aerosol Lidar and Infrared Pathfinder Satellite Observations) carried CALIOP, an active lidar that sends laser pulses and measures backscattered light. Its narrow track produces a vertical profile rather than a broad surface image, making it useful for finding cloud and aerosol heights, distinguishing some layers, studying thin cirrus or elevated smoke and dust, and examining how clouds and aerosols affect radiation. CALIPSO also carried a wide-field camera and an infrared imaging radiometer. The mission flew in formation with other A-Train satellites; its science mission concluded in 2023.

**Key limitation:** A lidar profile samples a narrow ground track; it does not provide the broad swath of a conventional imager.

### CloudSat

CloudSat’s Cloud Profiling Radar (CPR) is an active 94-GHz radar that observes the vertical structure of clouds and precipitation. It was designed to complement CALIPSO’s lidar: radar is especially sensitive to larger cloud particles and precipitation, while lidar can detect thin clouds and smaller particles. CloudSat’s primary mission ended in 2023.

CloudSat is especially useful for measuring cloud-layer height, cloud water and ice, and precipitation profiles, and for comparing radar observations with CALIPSO lidar and other A-Train data. It observes a narrow track, and heavy precipitation can attenuate its radar signal.

### GOES

GOES satellites remain above approximately the same longitude, providing frequent views of the same broad region. On GOES-R series satellites, the Advanced Baseline Imager (ABI) measures multiple visible, near-infrared, and infrared bands; the Geostationary Lightning Mapper (GLM) detects lightning flashes.

GOES is well suited to tracking cloud motion, rapidly developing thunderstorms, hurricanes, fronts, fog, and severe weather. Its instruments also estimate cloud-top temperature and water vapor, detect fires and volcanic ash, and monitor lightning across a broad region. The tradeoff is frequent coverage at coarser spatial detail than many low-Earth-orbit land imagers; geostationary views are also less useful at high latitudes.

### Suomi NPP

Suomi National Polar-orbiting Partnership (Suomi NPP) is a polar-orbiting weather and environmental satellite. Its principal instruments measure different parts of the Earth system:

- **VIIRS:** Visible/infrared imaging, including day-night imagery, clouds, fires, vegetation, snow, sea ice, and surface temperature.
- **CrIS:** Infrared spectra used to retrieve atmospheric temperature, moisture, and trace-gas profiles.
- **ATMS:** Microwave sounder observations of atmospheric temperature and moisture, including through many cloud conditions.
- **OMPS:** Ozone and related atmospheric composition measurements.
- **CERES:** Broadband reflected solar and emitted thermal radiation for Earth’s radiation budget.

Suomi NPP is part of the Joint Polar Satellite System partnership and provides continuity for operational weather and climate observations.

### GPM

The Global Precipitation Measurement (GPM) mission uses a constellation of partner satellites. Its Core Observatory carries:

- **GPM Microwave Imager (GMI):** Passive microwave observations of precipitation and related conditions.
- **Dual-frequency Precipitation Radar (DPR):** Active radar observations at Ku and Ka frequencies, providing three-dimensional information about precipitation structure.

GPM maps rain and snow over much of the globe, measures precipitation intensity and storm structure, and observes over oceans where ground-radar coverage is limited. It combines measurements from multiple satellites into frequent global estimates, including observations of tropical cyclones and other precipitation systems. Microwave instruments can see through many clouds, but the resulting estimates still depend on assumptions about precipitation particles.

### OCO-2

The Orbiting Carbon Observatory-2 measures reflected sunlight in narrow spectral regions sensitive to carbon dioxide and molecular oxygen. It estimates the average carbon dioxide amount in a column of atmosphere above each observation; it is not a direct camera image of emissions at the surface.

OCO-2 helps map regional and global atmospheric CO₂ patterns, track seasonal uptake and release by land and ocean carbon sinks, and compare column measurements with surface-flux models and other observations. Clouds, aerosols, surface reflectance, and retrieval uncertainty can complicate or prevent measurements. OCO-2 measures atmospheric concentration, not emissions directly.

### Aura

Aura studies atmospheric composition and chemistry. Its instruments do not all make conventional pictures:

- **OMI (Ozone Monitoring Instrument):** Maps ozone and other trace gases, including nitrogen dioxide and sulfur dioxide, using ultraviolet and visible light.
- **MLS (Microwave Limb Sounder):** Measures vertical profiles of ozone, water vapor, temperature, and other chemicals by viewing the atmosphere near the horizon.
- **TES (Tropospheric Emission Spectrometer):** Used infrared spectra to study tropospheric chemistry; its science operations ended in 2018.
- **HIRDLS:** A limb-sounding instrument whose observations ended in 2008.

Aura observations help study ozone depletion, air pollution, volcanic gases, and atmospheric transport.

### PACE

The Plankton, Aerosol, Cloud, ocean Ecosystem (PACE) mission observes ocean color and atmospheric particles. Its primary instrument is OCI, supported by polarimeters SPEXone and HARP2.

PACE observes ocean color and phytoplankton pigments and groups, changes in ocean ecosystems, aerosol types and properties, and interactions among aerosols, clouds, and ocean ecosystems. Its hyperspectral observations cover many narrow wavelength bands. Atmospheric correction matters because the ocean signal is relatively small compared with light scattered by the atmosphere.

### TROPOMI on Sentinel-5P

TROPOMI (TROPOspheric Monitoring Instrument) is an imaging spectrometer on Sentinel-5P. It measures reflected sunlight and some atmospheric radiation in ultraviolet, visible, near-infrared, and shortwave-infrared bands.

TROPOMI maps nitrogen dioxide (NO₂), often associated with combustion and urban pollution; sulfur dioxide (SO₂), including volcanic plumes; carbon monoxide (CO); methane (CH₄); ozone (O₃); aerosols; and cloud properties. It combines a wide swath with fine spatial sampling for an atmospheric instrument. A mapped concentration or enhancement is not a direct measurement of its emission source: wind, clouds, background concentration, and retrieval quality all matter.

### ASTER on Terra

ASTER (Advanced Spaceborne Thermal Emission and Reflection Radiometer) is an instrument on Terra. It has visible/near-infrared, shortwave-infrared, and thermal-infrared subsystems, and it can acquire stereo imagery for elevation data.

ASTER is used to map land cover and vegetation, surface temperature and thermal anomalies, volcanoes and geothermal activity, minerals and geology, and glaciers, snow, and elevation. Its targeted observations provide more detail than global, coarse-resolution instruments such as MODIS, but not the same frequent, full-global coverage.

### ECOSTRESS

ECOSTRESS (Ecosystem Spaceborne Thermal Radiometer Experiment on Space Station) is mounted on the International Space Station. It measures thermal infrared radiation and estimates land-surface temperature and evapotranspiration-related plant water stress. Because the ISS orbit is not sun-synchronous, ECOSTRESS can observe the same location at different local times on different passes.

ECOSTRESS can reveal plant water and heat stress, daytime heating and cooling patterns, urban heat, agricultural water use, and ecosystem responses to drought and heat waves. It measures surface temperature, not air temperature or the exact water use of each plant. Its changing observation times help researchers study daily patterns, but images taken at different times need careful comparison.

### CrIS

CrIS (Cross-track Infrared Sounder) is a Fourier transform spectrometer flown on Suomi NPP and NOAA JPSS satellites. It measures infrared spectra in many channels. Retrieval algorithms use these spectra to estimate vertical profiles of atmospheric temperature, water vapor, and selected trace gases.

CrIS supports weather forecasting and atmospheric sounding by providing temperature and humidity profiles and measurements of some trace gases and atmospheric variability. Its data are spectra and retrieved profiles, not ordinary visible-light photographs. Clouds can limit infrared sounding, so microwave sounders such as ATMS provide complementary observations.

## 2. Image Interpretation

### Start by identifying the data type

Before interpreting an image or map, check the **mission, instrument, variable, wavelength, units, date, location, scale, and legend**. The output may be a photograph-like image, a vertical profile, a spectrum, or a retrieved data map.

1. Is it visible, near-infrared, shortwave infrared, thermal infrared, microwave, lidar, or a derived product?
2. Is the displayed color true color, false color, temperature, radar backscatter, concentration, or a classification?
3. What is the footprint: a broad swath, a narrow track, or a vertical atmospheric profile?
4. Does the instrument observe the surface, atmosphere, ocean, or radiation leaving Earth?
5. What is the spatial and temporal resolution?
6. Could clouds, aerosols, viewing geometry, or retrieval assumptions affect the result?

### Match the mission to the image or measurement

- **MODIS/Aqua and VIIRS/Suomi NPP:** Broad-swath visible/infrared imagery and derived maps for clouds, fires, vegetation, snow, aerosols, and temperature.
- **GOES/ABI:** Frequent regional weather imagery; **GLM:** lightning observations.
- **CALIPSO/CALIOP:** Narrow-track lidar backscatter profiles showing vertical cloud and aerosol layers.
- **CloudSat/CPR:** Narrow-track radar profiles showing cloud and precipitation structure.
- **GPM/DPR and GMI:** Precipitation maps and vertical rain/snow structure.
- **OCO-2, Aura, TROPOMI, and CrIS:** Spectral measurements or retrieved atmospheric composition and profile products.
- **PACE/OCI:** Hyperspectral ocean-color and atmospheric products.
- **ASTER and ECOSTRESS:** Targeted land observations, including thermal imagery; ASTER also provides multispectral land imagery and stereo elevation data.

### Common interpretation cautions

- A false-color composite does not show what the eye would see; read its band assignment.
- A thermal image shows emitted radiation or a retrieved surface temperature, not reflected sunlight.
- Radar brightness depends on roughness, moisture, slope, wavelength, polarization, and viewing geometry.
- A lidar or radar curtain is a vertical cross-section along a narrow path, not a wide-area photograph.
- A gas map from a spectrometer is usually a retrieved atmospheric column or profile, not a direct image of the gas source.
- A precipitation estimate, vegetation index, or surface temperature is a derived product with uncertainty.
- High revisit frequency and high spatial detail are different capabilities; one satellite may not maximize both.

### Useful surface patterns

- **Healthy vegetation:** Strong near-infrared reflectance and lower red reflectance; often red in a standard false-color infrared composite.
- **Water:** Usually dark in near-infrared; ocean-color instruments can detect water-leaving light related to phytoplankton and particles.
- **Snow and ice:** Often bright in visible bands and lower in shortwave infrared than in visible; radar and microwave are useful during polar darkness or cloud cover.
- **Clouds:** Bright in visible imagery; thermal imagery can reveal cold cloud tops; lidar and radar show vertical layers and particles.
- **Fire:** Thermal hotspots can locate active fires; smoke and aerosol products show plumes, while later optical images reveal burn scars.
- **Urban surfaces:** Built patterns and thermal contrasts may be visible, but surface temperature changes with time of day and material.

### Change detection

For comparisons over time:

- Use comparable instruments, seasons, viewing geometry, and units where possible.
- Check whether a difference is a real change or a change in local observation time, clouds, atmosphere, or retrieval method.
- Distinguish concentration from source emissions and surface temperature from air temperature.
- Report uncertainty and avoid claiming causation from a map alone.

## 3. Climate Processes

### Clouds and aerosols

Clouds and aerosols interact with both incoming sunlight and outgoing infrared radiation. GOES tracks cloud development, CALIPSO profiles thin and layered clouds and aerosols, CloudSat detects cloud and precipitation structure, MODIS and VIIRS map broad cloud and aerosol patterns, and PACE measures aerosol properties and ocean color.

- Aerosols can scatter or absorb sunlight and can affect cloud formation.
- Thin cirrus can be difficult to detect with some passive imagery; lidar is particularly useful for vertical structure.
- Cloud height, thickness, particle phase, and optical properties influence climate effects.

### Precipitation and the water cycle

The water cycle moves water through evaporation, transpiration, condensation, precipitation, runoff, and storage. GPM measures global precipitation; GOES observes rapidly developing storms; CloudSat provides cloud and precipitation profiles; MODIS and VIIRS map snow and cloud patterns; CrIS and ATMS contribute atmospheric temperature and moisture information.

### Greenhouse gases and atmospheric chemistry

- **OCO-2:** Atmospheric carbon dioxide column measurements.
- **TROPOMI/Sentinel-5P:** Maps several trace gases and pollutants, including methane, nitrogen dioxide, sulfur dioxide, carbon monoxide, and ozone.
- **Aura:** Studies ozone and atmospheric chemical composition.
- **CrIS:** Retrieves temperature, water vapor, and selected trace-gas profiles.

These instruments observe different molecules and atmospheric layers. Satellite concentration measurements are not automatically direct measurements of emissions: source estimation requires atmospheric transport, background levels, and other evidence.

### Vegetation, drought, and heat

MODIS and ASTER can observe vegetation and land-cover patterns; ECOSTRESS measures land-surface temperature and helps identify plant water stress. These measurements can reveal drought impacts, agricultural stress, and heat waves, but they are not interchangeable with direct soil-moisture or air-temperature measurements.

### Oceans and ecosystems

PACE and MODIS measure ocean color and can estimate phytoplankton-related properties. GPM observes precipitation over oceans, while Aqua and other missions provide sea-surface temperature and cloud data. Ocean color depends on phytoplankton, suspended sediment, dissolved material, and atmospheric correction.

### Mission complementarity

Climate processes are best studied by combining measurements. For example, CALIPSO lidar, CloudSat radar, and MODIS imagery together provide complementary information about cloud layers, particle properties, and broad context. GPM precipitation observations can be interpreted alongside GOES storm evolution. OCO-2 and TROPOMI concentration maps require atmospheric transport and surface data to investigate sources.

## 4. Earth's Energy Balance

### Shortwave and longwave radiation

- The Sun supplies mostly shortwave radiation, including visible and near-infrared light.
- Earth and its atmosphere emit mostly longwave thermal infrared radiation.
- Earth’s energy budget depends on incoming solar energy, reflected sunlight, absorbed energy, outgoing infrared radiation, and heat transport by the atmosphere and ocean.

### Albedo and reflected sunlight

**Albedo = reflected solar radiation / incoming solar radiation**

Snow, ice, and many clouds reflect substantial sunlight. Dark ocean and some land surfaces absorb more. Changes in snow, sea ice, clouds, vegetation, and land cover can change the amount of solar energy absorbed.

- **CERES on Suomi NPP:** Measures broad-band reflected solar and outgoing thermal radiation to study Earth’s radiation budget.
- **MODIS and VIIRS:** Provide cloud, snow, ice, aerosol, and land-surface context that affects reflected sunlight.
- **PACE:** Helps characterize ocean color and aerosols relevant to reflected radiation.

### Greenhouse effect and outgoing infrared

Greenhouse gases absorb and emit selected wavelengths of outgoing longwave radiation. Spectrometers and sounders provide different views of this process:

- **CrIS:** Measures infrared spectra used to retrieve atmospheric temperature, moisture, and gases.
- **OCO-2:** Measures CO₂-sensitive spectral features.
- **TROPOMI and Aura:** Measure atmospheric composition in different spectral regions.
- **GOES and MODIS:** Observe infrared brightness temperatures and cloud-top patterns.

A satellite’s measured radiance is not itself a complete energy-budget estimate; the wavelength, viewing geometry, calibration, atmosphere, and retrieval must be considered.

### Clouds and vertical structure

Clouds may reflect incoming shortwave radiation and absorb outgoing longwave radiation. Their net influence depends on altitude, thickness, particle phase, and time of day.

- **GOES:** Repeatedly observes cloud development over a region.
- **CALIPSO:** Profiles aerosol and cloud layers with lidar.
- **CloudSat:** Profiles clouds and precipitation with radar.
- **MODIS and VIIRS:** Provide broader cloud-property and scene context.

### Surface energy and temperature

Land and ocean surfaces absorb and emit energy. Some energy heats the surface and nearby air; some drives evaporation and transpiration. Thermal sensors observe surface emission:

- **ASTER:** Detailed multispectral land and thermal observations.
- **ECOSTRESS:** Land-surface temperature and water-stress patterns at changing local observation times.
- **MODIS and VIIRS:** Broad, frequent land- and sea-surface temperature products.

Surface temperature is not the same as air temperature. A surface can heat rapidly during the day and cool at night; vegetation, moisture, wind, material, and shade affect the result.

### Practice questions

1. Which mission would best monitor a fast-developing storm continuously: GOES or ASTER? Explain the orbit and revisit tradeoff.
2. Which instruments can reveal the vertical structure of clouds, and how do their lidar and radar measurements differ?
3. Why is CloudSat useful with CALIPSO rather than redundant with it?
4. Which mission would you select for a global precipitation map, and which for a detailed storm cross-section?
5. Does OCO-2 directly photograph carbon dioxide emissions? Explain what it measures and one limitation.
6. Which satellites can help study plant water stress, and what variable does ECOSTRESS measure?
7. How do CERES, MODIS, and CrIS contribute different information about Earth’s energy balance?
8. Why should ECOSTRESS images taken at different local times be compared cautiously?
9. What can TROPOMI observe that an ordinary visible-light camera cannot directly identify?
10. Which missions provide broad global coverage, and which use narrow tracks or targeted observations?

## How to prepare

For each mission, learn its **orbit, instrument, measured variable, coverage, and main application**. When you interpret a dataset, first check its legend, units, date, scale, and color assignments. Be ready to distinguish a conventional image from a profile, spectrum, or derived map, and to explain what the sensor measures directly versus what a retrieval calculates. Note resolution, clouds, viewing time, assumptions, and uncertainty when they matter. Check the current Science Olympiad rules for the event scope and permitted resources.

## Starting points for further study

- NASA Earth Observatory and NASA mission pages.
- NASA Aqua/MODIS, CALIPSO, CloudSat, GPM, OCO-2, PACE, ASTER, and ECOSTRESS mission pages.
- NOAA GOES, Suomi NPP, JPSS, and CrIS resources.
- ESA Sentinel-5P/TROPOMI and Aura mission resources.
- Current Science Olympiad rules and event materials.
