# Remote Sensing Study Guide

A Science Olympiad study guide focused on **instrumentation**, **image interpretation**, **climate processes**, and **Earth’s energy balance**, with mission notes for the satellites and instruments listed below.

For a broader review of remote-sensing fundamentals, radiation, orbits, image geometry, and satellite datasets, see the [Remote Sensing Study Guide](remote-sensing-study-guide.md).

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

MODIS is a passive multispectral radiometer with 36 spectral bands, spanning visible through thermal-infrared wavelengths. Aqua crosses the equator in the early afternoon on its descending orbit, complementing Terra’s morning observations.

**Useful for:**

- Cloud cover and cloud properties.
- Aerosol and smoke distributions.
- Active fires and burned-area context.
- Vegetation greenness and seasonal change.
- Snow and sea-ice extent.
- Ocean color and chlorophyll estimates.
- Land- and sea-surface temperature.

MODIS is valued for broad coverage and frequent repeat observations. Its pixels are generally coarser than Landsat or ASTER, so it is strong for regional-to-global patterns rather than detailed individual objects.

### CALIPSO

CALIPSO (Cloud-Aerosol Lidar and Infrared Pathfinder Satellite Observations) carried CALIOP, an active lidar that sends laser pulses and measures backscattered light. Its narrow track gives a vertical profile rather than a wide, ordinary surface image. CALIPSO also carried a wide-field camera and an infrared imaging radiometer. The mission flew in formation with other A-Train satellites; its science mission concluded in 2023.

**Useful for:**

- Height and layering of clouds and aerosols.
- Distinguishing some aerosol and cloud layers.
- Studying how aerosols and clouds affect radiation.
- Examining thin cirrus and elevated smoke or dust layers.

**Key limitation:** A lidar profile samples a narrow ground track; it does not provide the broad swath of a conventional imager.

### CloudSat

CloudSat’s Cloud Profiling Radar (CPR) is an active 94-GHz radar that observes the vertical structure of clouds and precipitation. It was designed to complement CALIPSO’s lidar: radar is especially sensitive to larger cloud particles and precipitation, while lidar can detect thin clouds and smaller particles. CloudSat’s primary mission ended in 2023.

**Useful for:**

- Cloud-layer height and vertical structure.
- Cloud water and ice structure.
- Precipitation profiles and how precipitation develops within clouds.
- Comparing cloud structure with lidar and other A-Train observations.

**Key limitation:** It observes a narrow track and some heavy precipitation can attenuate the radar signal.

### GOES

GOES satellites remain above approximately the same longitude, providing frequent views of the same broad region. On GOES-R series satellites, the Advanced Baseline Imager (ABI) measures multiple visible, near-infrared, and infrared bands; the Geostationary Lightning Mapper (GLM) detects lightning flashes.

**Useful for:**

- Tracking cloud motion and rapidly developing thunderstorms.
- Monitoring hurricanes, fronts, fog, and severe weather.
- Estimating cloud-top temperature and water vapor.
- Detecting fires and volcanic ash.
- Monitoring lightning continuously over a broad region.

**Tradeoffs:** High temporal frequency and broad regional coverage, but lower spatial detail than many low-Earth-orbit land imagers. Geostationary views are less useful at high latitudes.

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

**Useful for:**

- Mapping rain and snow over much of the globe.
- Measuring precipitation intensity and storm structure.
- Observing precipitation over oceans, where ground radar coverage is limited.
- Tracking tropical cyclones and other precipitation systems.

GPM combines measurements from multiple satellites into frequent global precipitation estimates. Microwave instruments can observe through many clouds, but retrievals still involve uncertainty and depend on assumptions about precipitation particles.

### OCO-2

The Orbiting Carbon Observatory-2 measures reflected sunlight in narrow spectral regions sensitive to carbon dioxide and molecular oxygen. It estimates the average carbon dioxide amount in a column of atmosphere above each observation; it is not a direct camera image of emissions at the surface.

**Useful for:**

- Mapping regional and global atmospheric CO₂ patterns.
- Studying seasonal uptake and release by land and ocean carbon sinks.
- Comparing atmospheric CO₂ with surface flux models and other measurements.

**Key limitation:** Clouds, aerosols, surface reflectance, and retrieval uncertainty can prevent or complicate measurements. OCO-2 observes atmospheric concentration, not emissions directly.

### Aura

Aura studies atmospheric composition and chemistry. Its instruments do not all make conventional pictures:

- **OMI (Ozone Monitoring Instrument):** Maps ozone and other trace gases, including nitrogen dioxide and sulfur dioxide, using ultraviolet and visible light.
- **MLS (Microwave Limb Sounder):** Measures vertical profiles of ozone, water vapor, temperature, and other chemicals by viewing the atmosphere near the horizon.
- **TES (Tropospheric Emission Spectrometer):** Used infrared spectra to study tropospheric chemistry; its science operations ended in 2018.
- **HIRDLS:** A limb-sounding instrument whose observations ended in 2008.

Aura observations help study ozone depletion, air pollution, volcanic gases, and atmospheric transport.

### PACE

The Plankton, Aerosol, Cloud, ocean Ecosystem (PACE) mission observes ocean color and atmospheric particles. Its primary instrument is OCI, supported by polarimeters SPEXone and HARP2.

**Useful for:**

- Ocean color and phytoplankton pigments.
- Phytoplankton groups and ocean ecosystem changes.
- Aerosol type and properties.
- Clouds and interactions among aerosols, clouds, and ocean ecosystems.

PACE’s hyperspectral ocean observations measure many narrow wavelength bands. Ocean-color measurements are sensitive to atmospheric correction because the ocean signal is relatively small compared with light scattered by the atmosphere.

### TROPOMI on Sentinel-5P

TROPOMI (TROPOspheric Monitoring Instrument) is an imaging spectrometer on Sentinel-5P. It measures reflected sunlight and some atmospheric radiation in ultraviolet, visible, near-infrared, and shortwave-infrared bands.

**Useful for mapping:**

- Nitrogen dioxide (NO₂), often associated with combustion and urban pollution.
- Sulfur dioxide (SO₂), including volcanic plumes.
- Carbon monoxide (CO).
- Methane (CH₄).
- Ozone (O₃).
- Aerosols and cloud properties.

TROPOMI provides wide-swath maps with fine spatial sampling for a satellite atmospheric instrument. A mapped concentration or enhancement is not automatically a direct measurement of the emission source; wind, clouds, background concentration, and retrieval quality matter.

### ASTER on Terra

ASTER (Advanced Spaceborne Thermal Emission and Reflection Radiometer) is an instrument on Terra. It has visible/near-infrared, shortwave-infrared, and thermal-infrared subsystems, and it can acquire stereo imagery for elevation data.

**Useful for:**

- Land cover and vegetation.
- Surface temperature and thermal anomalies.
- Volcanoes and geothermal activity.
- Mineral and geological mapping.
- Glaciers, snow, and elevation models.

ASTER offers more detailed targeted observations than global, coarse-resolution instruments such as MODIS, but it does not provide the same frequent, full-global coverage.

### ECOSTRESS

ECOSTRESS (Ecosystem Spaceborne Thermal Radiometer Experiment on Space Station) is mounted on the International Space Station. It measures thermal infrared radiation and estimates land-surface temperature and evapotranspiration-related plant water stress. Because the ISS orbit is not sun-synchronous, ECOSTRESS can observe the same location at different local times on different passes.

**Useful for:**

- Detecting plant water stress and heat stress.
- Comparing daytime heating and cooling patterns.
- Studying urban heat and agricultural water use.
- Examining ecosystem response to drought and heat waves.

ECOSTRESS measures surface temperature; it does not directly measure the temperature of the air or the exact water use of every plant. Its changing observation time is useful for studying daily patterns but requires care when comparing images.

### CrIS

CrIS (Cross-track Infrared Sounder) is a Fourier transform spectrometer flown on Suomi NPP and NOAA JPSS satellites. It measures infrared spectra in many channels. Retrieval algorithms use these spectra to estimate vertical profiles of atmospheric temperature, water vapor, and selected trace gases.

**Useful for:**

- Weather forecasting and atmospheric sounding.
- Temperature and humidity profiles through the atmosphere.
- Monitoring some trace gases and atmospheric variability.

CrIS data are primarily spectral measurements and retrieved profiles, not ordinary visible-light photographs. Clouds can limit some infrared sounding information, so microwave sounders such as ATMS provide complementary observations.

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

## Study strategy

- Learn each mission’s **orbit, instrument type, measured variable, spatial coverage, and main application**.
- Distinguish a conventional image from a profile, spectrum, or derived map.
- Read legends, units, dates, scales, and color assignments before interpreting data.
- Explain what a sensor measures directly and what is calculated from that measurement.
- Mention resolution, clouds, viewing time, retrieval assumptions, and uncertainty when relevant.
- Check the current Science Olympiad event rules and permitted resources.

## Starting points for further study

- NASA Earth Observatory and NASA mission pages.
- NASA Aqua/MODIS, CALIPSO, CloudSat, GPM, OCO-2, PACE, ASTER, and ECOSTRESS mission pages.
- NOAA GOES, Suomi NPP, JPSS, and CrIS resources.
- ESA Sentinel-5P/TROPOMI and Aura mission resources.
- Current Science Olympiad rules and event materials.
