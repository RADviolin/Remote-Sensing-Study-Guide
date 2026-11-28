# Remote Sensing Study Guide

This guide connects the satellites used in Science Olympiad Remote Sensing with the measurements they make. It covers instruments, image interpretation, climate processes, and Earth’s energy balance.

> Event rules vary by season and division. Check the current Science Olympiad rules for the exact topics, permitted references, and event format. Some missions below produce profiles, spectra, or measurements rather than ordinary camera-like images.

## Remote sensing foundations

**Remote sensing** measures Earth from a distance using electromagnetic radiation or changes in gravity. When you interpret a dataset, ask what signal was measured, what it can pass through, how it was sampled, and whether the displayed value is a direct measurement or a retrieved estimate.

### Active and passive sensors

| Type | Energy source | Examples | Strengths and limits |
|---|---|---|---|
| **Passive** | Naturally available radiation: reflected sunlight or emitted thermal/microwave energy | Optical/IR imagers, radiometers, OCO-2 | Reflected-light measurements usually need daylight and a clear view. Thermal emission can be measured at night, but clouds may still block the surface. |
| **Active** | The instrument transmits energy and measures its return | Radar, lidar, laser/radar altimeters | Can operate day or night. Microwave radar often sees through clouds; lidar provides fine vertical detail but is strongly attenuated by clouds and aerosols. Penetration depends on wavelength and material. |

“Active” does not automatically mean “sees through clouds”: microwave radar often penetrates clouds, while visible/NIR lidar does not.

### What different instruments measure

| Instrument | Signal and measurement | Typical use |
|---|---|---|
| Optical / IR imager | 2D images in visible, NIR, SWIR, or thermal-IR bands | Land cover, clouds, fires, surface temperature |
| Radiometer | Radiance in one or more bands; may image or make point/profile measurements | Radiation budget, temperature, ocean and atmosphere observations |
| Lidar | Transmitted laser pulse; return time and strength | Elevation, aerosols, cloud layers, vegetation structure |
| Radar altimeter | Microwave pulse travel time, usually looking nadir | Sea-surface height, wave height, ice/surface elevation |
| Precipitation radar | Microwave backscatter through a vertical column | 3D rain/snow structure and precipitation rate |
| Doppler radar | Frequency/phase shift of returned signal | Radial motion; full wind direction and speed require geometry or additional measurements |
| Space gravimetry | Changes in satellite motion or satellite-to-satellite distance | Changes in water, ice, and ocean mass, such as GRACE/GRACE-FO |

A **radiance** is energy arriving from a direction per area, solid angle, and wavelength interval. It is not automatically surface reflectance or temperature. Many geophysical products are retrieved from calibrated measurements using physical models and corrections.

### Radiation and spectral fingerprints

Radiation may be **reflected**, **transmitted**, **absorbed**, or **emitted**; the atmosphere and surface change the signal before it reaches a sensor.

- **Refraction** bends a ray at a boundary between materials with different refractive indices: $n_1\sin\theta_1=n_2\sin\theta_2$.
- **Attenuation** reduces the direct beam through absorption and scattering.
- **Rayleigh scattering** occurs for particles much smaller than the wavelength and is approximately proportional to $1/\lambda^4$. Short blue wavelengths scatter more strongly than red.
- **Mie scattering** occurs for particles comparable in size to the wavelength, such as aerosols and haze; it often scatters strongly forward and depends less on wavelength.
- **Non-selective scattering** occurs for particles much larger than visible wavelengths, such as cloud droplets, and scatters visible colors more similarly.

Surface and atmospheric spectra also help identify what a sensor sees:

- **Water** strongly absorbs NIR and SWIR, so open water is usually dark in those bands. Turbid or algae-rich water can be brighter in visible bands.
- **Healthy vegetation** absorbs much blue and red light through chlorophyll and reflects strongly in NIR. SWIR responds to leaf water content.
- **Snow and ice** are often bright in visible light; SWIR absorption helps distinguish snow from many clouds and other bright surfaces.
- **Clouds** are often bright in visible imagery and obscure the surface; thermal bands help estimate cloud-top temperature.

A spectrum plots signal against wavelength and can show a broad **continuum**, bright **emission** lines/bands, or dark **absorption** lines/bands. Molecules such as H₂O, CO₂, O₃, CH₄, and NO₂ absorb at characteristic wavelengths, while satellite instruments measure finite-width bands rather than infinitely narrow lines.

Band ratios and indices emphasize selected properties and can sometimes reduce illumination or slope effects. For vegetation:

$$\mathrm{NDVI}=\frac{\mathrm{NIR}-\mathrm{Red}}{\mathrm{NIR}+\mathrm{Red}}$$

NDVI is generally larger for green vegetation than bare soil or water, but clouds, shadows, soil background, season, and saturation in dense vegetation affect it. It is not a direct measurement of “health.”

### Thermal radiation

Use **Kelvin** in radiation equations. **Wien’s displacement law** estimates the wavelength of peak emission:

$$\lambda_{\max}=\frac{b}{T},\qquad b\approx2898\;\mu\mathrm{m\,K}$$

Hotter objects peak at shorter wavelengths: the Sun peaks near visible wavelengths, while Earth’s cooler surface peaks in thermal infrared.

**Stefan–Boltzmann law** gives the total emitted radiant exitance of an idealized graybody:

$$M=\varepsilon\sigma T^4,\qquad \sigma\approx5.67\times10^{-8}\;\mathrm{W\,m^{-2}\,K^{-4}}$$

Here $\varepsilon$ is emissivity (0 to 1). Real satellite retrievals also account for the atmosphere, reflected radiation, and sensor response; brightness temperature is not always actual surface temperature.

### Orbits and observation timing

Kepler’s laws describe orbital motion: orbits are ellipses with the system’s center of mass at a focus; a satellite sweeps equal areas in equal times and moves faster near periapsis; and period squared is proportional to semi-major axis cubed.

$$T^2=\frac{4\pi^2}{GM}a^3$$

| Orbit | Core idea | Typical remote-sensing role |
|---|---|---|
| **LEO** | Roughly 160–2,000 km altitude; about 90–120 minutes per orbit | High spatial detail; polar and sun-synchronous satellites commonly operate here |
| **MEO** | Between LEO and geosynchronous altitude | Navigation and some Earth-observation missions |
| **Geosynchronous** | Period matches a sidereal day (about 23 h 56 min) | Repeated views of the same broad region |
| **Geostationary** | Circular, equatorial geosynchronous orbit; appears fixed over one longitude at about 35,786 km altitude | Frequent weather images, with coarser ground sampling than nearby LEO instruments |
| **Polar / near-polar** | Passes over or near both poles as Earth rotates beneath it | Global coverage over time |
| **Sun-synchronous** | Near-polar LEO precession keeps local solar crossing time nearly constant | Comparable illumination between repeat observations |
| **Highly elliptical (HEO)** | Eccentric orbit with large altitude changes; often lingers near apogee | Long dwell over high-latitude regions in some designs |

Do not confuse **geosynchronous** (period matches Earth’s rotation) with **geostationary** (also equatorial and nearly circular). Revisit time depends on orbit, swath width, latitude, and off-nadir pointing; it is not necessarily equal to orbital period.

### Image geometry and the four resolutions

- **Angular resolution:** ideal diffraction limit $\alpha\approx1.22\lambda/D$, where $\lambda$ is wavelength and $D$ is aperture diameter. Optics, detectors, motion, and processing also affect actual resolution.
- **IFOV:** angular footprint of one detector element. Near nadir and for small angles, ground footprint $\approx H\times\mathrm{IFOV}_{\mathrm{angular}}$, with angle in radians and altitude/range $H$ in matching length units.
- **GSD:** ground distance between neighboring pixel centers. It is a sampling interval, not always the same as true resolving power.
- **FOV / swath:** total viewing angle / ground width covered across-track.
- **Frame rate and line rate:** how quickly frames or scan lines are collected; adequate rate and overlap help avoid gaps along track.

| Resolution | Meaning | Example trade-off |
|---|---|---|
| **Spatial** | Smallest ground detail sampled or resolved | Finer pixels usually mean a narrower swath or more data |
| **Spectral** | Number and width of wavelength bands | More or narrower bands can separate materials, but may have less signal per band |
| **Temporal** | How often the same place is observed | Geostationary: frequent regional views; polar LEO: global coverage with less-frequent local views |
| **Radiometric** | Sensitivity to signal differences, often related to bit depth/noise | More quantization levels can represent finer intensity differences but do not alone guarantee better data |

Larger altitude increases ground footprint for the same angular IFOV; a larger aperture improves ideal diffraction-limited angular resolution. Off-nadir views stretch footprints and add atmospheric path length.

## 1. Instrumentation and satellite missions

### At a glance

| Mission / instrument | Platform and orbit | Main instrument or measurement | What it observes well |
|---|---|---|---|
| **MODIS on Aqua / Terra** | Sun-synchronous polar orbits; Aqua crosses the equator in the afternoon and Terra in the morning | MODIS multispectral radiometer, 36 bands | Clouds, aerosols, fires, vegetation, snow/ice, ocean color, and land/sea-surface temperature |
| **VIIRS on Suomi NPP / NOAA-20 / NOAA-21** | Sun-synchronous polar orbits | Visible/infrared imaging, including day-night observations | Clouds, fires, night lights, aerosols, storms, vegetation, and snow/ice |
| **CALIPSO** | Sun-synchronous orbit, in the A-Train formation | CALIOP lidar; also a wide-field camera and infrared imager | Vertical profiles of clouds and aerosols, cloud layers, aerosol layers, and their heights |
| **CloudSat** | Sun-synchronous orbit, originally part of the A-Train | 94-GHz Cloud Profiling Radar | Vertical structure of clouds and precipitation, especially cloud layers difficult to see from the surface |
| **GOES** | Geostationary orbit | ABI multispectral imager; GLM lightning mapper on GOES-R series | Rapidly changing weather, cloud tops, storms, hurricanes, fires, volcanic ash, and lightning |
| **Suomi NPP** | Sun-synchronous polar orbit | VIIRS, CrIS, ATMS, OMPS, CERES | Day/night imagery, weather, temperature and humidity profiles, ozone, aerosols, fires, and radiation budget |
| **GPM** | Core Observatory in a non-sun-synchronous inclined orbit, with partner satellites | Dual-frequency precipitation radar (DPR) and GPM Microwave Imager (GMI) | Rain and snow intensity, storm structure, precipitation over land and ocean, and global precipitation patterns |
| **Jason series / Sentinel-6** | Low Earth orbit; repeat ocean tracks | Radar altimetry | Sea-surface height, sea-level trends, ocean circulation, and significant wave height |
| **GRACE / GRACE-FO** | Twin near-polar satellites | Satellite-to-satellite tracking and gravimetry | Changes in ice sheets, groundwater, and ocean mass |
| **OCO-2** | Sun-synchronous polar orbit, near the A-Train | Three high-resolution grating spectrometers | Atmospheric carbon dioxide column abundance and its geographic variability |
| **Aura** | Sun-synchronous polar orbit, A-Train | OMI, MLS, and TES; HIRDLS observations ended in 2008 | Ozone, atmospheric chemistry, trace gases, aerosols, and vertical atmospheric structure |
| **PACE** | Sun-synchronous polar orbit | Ocean Color Instrument (OCI), SPEXone, HARP2 | Ocean color, phytoplankton, aerosols, clouds, and atmospheric particles |
| **TROPOMI on Sentinel-5P** | Sun-synchronous polar orbit | Imaging spectrometer | Atmospheric ozone, nitrogen dioxide, sulfur dioxide, carbon monoxide, methane, and aerosols |
| **ASTER on Terra** | Terra, sun-synchronous polar orbit | Visible/near-infrared, shortwave-infrared, and thermal-infrared instrument | Detailed land cover, surface temperature, volcanoes, glaciers, elevation, and geological features |
| **ECOSTRESS** | International Space Station, variable low-Earth orbit | Imaging thermal radiometer | Land-surface temperature and plant water stress at different local times |
| **CrIS** | Suomi NPP and NOAA JPSS polar-orbiting satellites | Cross-track infrared Fourier transform spectrometer | Atmospheric temperature, water vapor, and trace-gas profiles; supports weather forecasting |
| **CERES** | Aqua and Suomi NPP, polar low-Earth orbits | Broadband radiometers | Reflected shortwave and outgoing longwave radiation; Earth’s energy budget |

### MODIS on Aqua

MODIS is a passive multispectral radiometer with 36 bands spanning visible to thermal-infrared wavelengths. Aqua crosses the equator in the early afternoon on its descending orbit, complementing Terra’s morning observations. MODIS is used to track clouds, aerosols and smoke, active fires and burned-area context, vegetation, snow and sea ice, ocean color and chlorophyll, and land- and sea-surface temperature.

MODIS is valued for broad coverage and frequent repeat observations. Its pixels are generally coarser than Landsat or ASTER, so it is strong for regional-to-global patterns rather than detailed individual objects.

<a href="https://images.nasa.gov/details/PIA18097"><img src="assets/satellite-gallery/modis-aqua-hurricane.jpg" alt="MODIS image of Hurricane Amanda off Mexico, captured by NASA's Aqua satellite on May 25, 2014." width="320"></a>

*Hurricane Amanda in a MODIS image from Aqua. [NASA image record](https://images.nasa.gov/details/PIA18097). Credit: NASA/GSFC.*

### CALIPSO

CALIPSO (Cloud-Aerosol Lidar and Infrared Pathfinder Satellite Observations) carried CALIOP, an active lidar that sends laser pulses and measures backscattered light. Its narrow track produces a vertical profile rather than a broad surface image, making it useful for finding cloud and aerosol heights, distinguishing some layers, studying thin cirrus or elevated smoke and dust, and examining how clouds and aerosols affect radiation. CALIPSO also carried a wide-field camera and an infrared imaging radiometer. The mission flew in formation with other A-Train satellites; its science mission concluded in 2023.

**Key limitation:** A lidar profile samples a narrow ground track; it does not provide the broad swath of a conventional imager.

**Example data:** NASA’s [CALIPSO mission and data-access page](https://science.nasa.gov/mission/calipso/) links to the LaRC Atmospheric Science Data Center, where CALIOP lidar profiles show cloud and aerosol layers.

### CloudSat

CloudSat’s Cloud Profiling Radar (CPR) is an active 94-GHz radar that observes the vertical structure of clouds and precipitation. It was designed to complement CALIPSO’s lidar: radar is especially sensitive to larger cloud particles and precipitation, while lidar can detect thin clouds and smaller particles. CloudSat’s primary mission ended in 2023.

CloudSat is especially useful for measuring cloud-layer height, cloud water and ice, and precipitation profiles, and for comparing radar observations with CALIPSO lidar and other A-Train data. It observes a narrow track, and heavy precipitation can attenuate its radar signal.

<a href="https://images.nasa.gov/details/PIA21947"><img src="assets/satellite-gallery/cloudsat-irma-profile.jpg" alt="Data visualization of Hurricane Irma's three-dimensional structure based on CloudSat radar observations from September 6, 2017." width="320"></a>

*A visualization based on CloudSat radar observations shows Hurricane Irma’s vertical structure. [NASA image record](https://images.nasa.gov/details/PIA21947). Credit: NASA/JPL-Caltech/CIRA.*

### GOES

GOES satellites remain above approximately the same longitude, providing frequent views of the same broad region. On GOES-R series satellites, the Advanced Baseline Imager (ABI) measures multiple visible, near-infrared, and infrared bands; the Geostationary Lightning Mapper (GLM) detects lightning flashes.

GOES is well suited to tracking cloud motion, rapidly developing thunderstorms, hurricanes, fronts, fog, and severe weather. Its instruments also estimate cloud-top temperature and water vapor, detect fires and volcanic ash, and monitor lightning across a broad region. The tradeoff is frequent coverage at coarser spatial detail than many low-Earth-orbit land imagers; geostationary views are also less useful at high latitudes.

<a href="https://images.nasa.gov/details/GSFC_20171208_Archive_e000007"><img src="assets/satellite-gallery/goes-16-eclipse.jpg" alt="GOES-16 ABI image showing the Moon's shadow crossing the continental United States during the 2017 solar eclipse." width="320"></a>

*GOES-16 ABI captured the Moon’s shadow crossing the United States during the 2017 eclipse. [NASA image record](https://images.nasa.gov/details/GSFC_20171208_Archive_e000007).*

### Suomi NPP

Suomi National Polar-orbiting Partnership (Suomi NPP) is a polar-orbiting weather and environmental satellite. Its principal instruments measure different parts of the Earth system:

- **VIIRS:** Visible/infrared imaging, including day-night imagery, clouds, fires, vegetation, snow, sea ice, and surface temperature.
- **CrIS:** Infrared spectra used to retrieve atmospheric temperature, moisture, and trace-gas profiles.
- **ATMS:** Microwave sounder observations of atmospheric temperature and moisture, including through many cloud conditions.
- **OMPS:** Ozone and related atmospheric composition measurements.
- **CERES:** Broadband reflected solar and emitted thermal radiation for Earth’s radiation budget.

Suomi NPP is part of the Joint Polar Satellite System partnership and provides continuity for operational weather and climate observations.

<a href="https://images.nasa.gov/details/PIA18033"><img src="assets/satellite-gallery/viirs-suomi-earth.jpg" alt="Global Blue Marble composite made from VIIRS observations by Suomi NPP; it combines multiple images rather than showing one instant." width="320"></a>

*A global Blue Marble composite made from Suomi NPP VIIRS observations—not one instantaneous view. [NASA image record](https://images.nasa.gov/details/PIA18033). Credit: NASA.*

### GPM

The Global Precipitation Measurement (GPM) mission uses a constellation of partner satellites. Its Core Observatory carries:

- **GPM Microwave Imager (GMI):** Passive microwave observations of precipitation and related conditions.
- **Dual-frequency Precipitation Radar (DPR):** Active radar observations at Ku and Ka frequencies, providing three-dimensional information about precipitation structure.

GPM maps rain and snow over much of the globe, measures precipitation intensity and storm structure, and observes over oceans where ground-radar coverage is limited. It combines measurements from multiple satellites into frequent global estimates, including observations of tropical cyclones and other precipitation systems. Microwave instruments can see through many clouds, but the resulting estimates still depend on assumptions about precipitation particles.

<a href="https://science.nasa.gov/mission/gpm/"><img src="assets/satellite-gallery/gpm-cyclone.jpg" alt="Extratropical cyclone in the Pacific Ocean off Japan, observed by the GPM Microwave Imager on March 10, 2014." width="320"></a>

*The GPM Microwave Imager observed an extratropical cyclone off Japan on March 10, 2014. [NASA GPM mission page](https://science.nasa.gov/mission/gpm/). Credit: NASA Goddard.*

### Jason series and Sentinel-6

Jason-series satellites and Sentinel-6 use radar altimeters to measure sea-surface height along their tracks. These measurements help track sea-level change, ocean circulation, and significant wave height. A sea-surface-height image is an altimetry-derived data product, not an ordinary photograph.

<a href="https://images.nasa.gov/details/PIA07219"><img src="assets/satellite-gallery/jason-tsunami-height.jpg" alt="Sea-surface height measured by Jason radar altimetry two hours after the 2004 Sumatra earthquake." width="320"></a>

*Jason altimetry mapped sea-surface height after the 2004 Sumatra earthquake. [NASA image record](https://images.nasa.gov/details/PIA07219). Credit: NASA/JPL/CNES/National Institute of Advanced Industrial Science and Technology, Japan.*

### GRACE and GRACE-FO

The GRACE twin satellites measured tiny changes in the distance between them as variations in Earth’s gravity changed their motion. GRACE-FO continues this approach, with an additional laser-ranging instrument. The missions track large-scale mass changes, including ice-sheet loss, groundwater storage, and ocean mass; they do not directly image sea-surface height.

<a href="https://images.nasa.gov/details/PIA16840"><img src="assets/satellite-gallery/grace-groundwater.jpg" alt="Groundwater storage trends across the United States measured by GRACE satellites from 2003 to 2012." width="320"></a>

*GRACE measurements show groundwater-storage trends across the United States from 2003–2012. [NASA image record](https://images.nasa.gov/details/PIA16840). Credit: NASA/JPL-Caltech/University of Texas Center for Space Research.*

### OCO-2

The Orbiting Carbon Observatory-2 measures reflected sunlight in narrow spectral regions sensitive to carbon dioxide and molecular oxygen. It estimates the average carbon dioxide amount in a column of atmosphere above each observation; it is not a direct camera image of emissions at the surface.

OCO-2 helps map regional and global atmospheric CO₂ patterns, track seasonal uptake and release by land and ocean carbon sinks, and compare column measurements with surface-flux models and other observations. Clouds, aerosols, surface reflectance, and retrieval uncertainty can complicate or prevent measurements. OCO-2 measures atmospheric concentration, not emissions directly.

<a href="https://images.nasa.gov/details/PIA23781"><img src="assets/satellite-gallery/oco2-co2-map.jpg" alt="OCO-2 map of atmospheric carbon dioxide columns over Las Vegas on February 8, 2018." width="320"></a>

*OCO-2 mapped atmospheric CO₂ columns over Las Vegas on February 8, 2018. [NASA image record](https://images.nasa.gov/details/PIA23781). Credit: NASA/JPL-Caltech/University of Utah.*

### Aura

Aura studies atmospheric composition and chemistry. Its instruments do not all make conventional pictures:

- **OMI (Ozone Monitoring Instrument):** Maps ozone and other trace gases, including nitrogen dioxide and sulfur dioxide, using ultraviolet and visible light.
- **MLS (Microwave Limb Sounder):** Measures vertical profiles of ozone, water vapor, temperature, and other chemicals by viewing the atmosphere near the horizon.
- **TES (Tropospheric Emission Spectrometer):** Used infrared spectra to study tropospheric chemistry; its science operations ended in 2018.
- **HIRDLS:** A limb-sounding instrument whose observations ended in 2008.

Aura observations help study ozone depletion, air pollution, volcanic gases, and atmospheric transport.

<a href="https://images.nasa.gov/details/GSFC_20171208_Archive_e001962"><img src="assets/satellite-gallery/aura-omi-ozone.jpg" alt="Antarctic ozone concentrations measured by Aura's Ozone Monitoring Instrument on September 12, 2010." width="320"></a>

*OMI on Aura mapped Antarctic ozone on September 12, 2010. [NASA image record](https://images.nasa.gov/details/GSFC_20171208_Archive_e001962). Credit: NASA Earth Observatory/NASA Goddard.*

### PACE

The Plankton, Aerosol, Cloud, ocean Ecosystem (PACE) mission observes ocean color and atmospheric particles. Its primary instrument is OCI, supported by polarimeters SPEXone and HARP2.

PACE observes ocean color and phytoplankton pigments and groups, changes in ocean ecosystems, aerosol types and properties, and interactions among aerosols, clouds, and ocean ecosystems. Its hyperspectral observations cover many narrow wavelength bands. Atmospheric correction matters because the ocean signal is relatively small compared with light scattered by the atmosphere.

<a href="https://pace.oceansciences.org/gallery_more.htm?id=2329"><img src="assets/satellite-gallery/pace-chatham-bloom.jpg" alt="PACE Ocean Color Instrument image of a phytoplankton bloom near the Chatham Islands, captured November 6, 2025." width="320"></a>

*PACE’s Ocean Color Instrument captured a phytoplankton bloom near the Chatham Islands on November 6, 2025. [NASA PACE gallery entry](https://pace.oceansciences.org/gallery_more.htm?id=2329). Credit: NASA PACE.*

### TROPOMI on Sentinel-5P

TROPOMI (TROPOspheric Monitoring Instrument) is an imaging spectrometer on Sentinel-5P. It measures reflected sunlight and some atmospheric radiation in ultraviolet, visible, near-infrared, and shortwave-infrared bands.

TROPOMI maps nitrogen dioxide (NO₂), often associated with combustion and urban pollution; sulfur dioxide (SO₂), including volcanic plumes; carbon monoxide (CO); methane (CH₄); ozone (O₃); aerosols; and cloud properties. It combines a wide swath with fine spatial sampling for an atmospheric instrument. A mapped concentration or enhancement is not a direct measurement of its emission source: wind, clouds, background concentration, and retrieval quality all matter.

**Example imagery:** ESA’s [Sentinel-5P mission page](https://www.esa.int/missions/about-us/directorates/earth-observation-programmes/copernicus/sentinel-5p) features TROPOMI observations, including maps of ozone and other trace gases. It is linked rather than copied here because reuse terms for an individual ESA image were not verified.

### ASTER on Terra

ASTER (Advanced Spaceborne Thermal Emission and Reflection Radiometer) is an instrument on Terra. It has visible/near-infrared, shortwave-infrared, and thermal-infrared subsystems, and it can acquire stereo imagery for elevation data.

ASTER is used to map land cover and vegetation, surface temperature and thermal anomalies, volcanoes and geothermal activity, minerals and geology, and glaciers, snow, and elevation. Its targeted observations provide more detail than global, coarse-resolution instruments such as MODIS, but not the same frequent, full-global coverage.

<a href="https://images.nasa.gov/details/PIA23426"><img src="assets/satellite-gallery/aster-kincade-fire.jpg" alt="ASTER image of burn damage from California's Kincade Fire, captured by NASA's Terra satellite on November 3, 2019." width="320"></a>

*ASTER on Terra imaged burn damage from California’s Kincade Fire on November 3, 2019. [NASA image record](https://images.nasa.gov/details/PIA23426). Credit: NASA/JPL-Caltech.*

### ECOSTRESS

ECOSTRESS (Ecosystem Spaceborne Thermal Radiometer Experiment on Space Station) is mounted on the International Space Station. It measures thermal infrared radiation and estimates land-surface temperature and evapotranspiration-related plant water stress. Because the ISS orbit is not sun-synchronous, ECOSTRESS can observe the same location at different local times on different passes.

ECOSTRESS can reveal plant water and heat stress, daytime heating and cooling patterns, urban heat, agricultural water use, and ecosystem responses to drought and heat waves. It measures surface temperature, not air temperature or the exact water use of each plant. Its changing observation times help researchers study daily patterns, but images taken at different times need careful comparison.

<a href="https://images.nasa.gov/details/PIA23148"><img src="assets/satellite-gallery/ecostress-europe-heatwave.jpg" alt="ECOSTRESS surface-temperature maps of four European cities during the June 2019 heat wave." width="320"></a>

*ECOSTRESS mapped surface temperatures in four European cities during the June 2019 heat wave. [NASA image record](https://images.nasa.gov/details/PIA23148). Credit: NASA/JPL-Caltech.*

### CrIS

CrIS (Cross-track Infrared Sounder) is a Fourier transform spectrometer flown on Suomi NPP and NOAA JPSS satellites. It measures infrared spectra in many channels. Retrieval algorithms use these spectra to estimate vertical profiles of atmospheric temperature, water vapor, and selected trace gases.

CrIS supports weather forecasting and atmospheric sounding by providing temperature and humidity profiles and measurements of some trace gases and atmospheric variability. Its data are spectra and retrieved profiles, not ordinary visible-light photographs. Clouds can limit infrared sounding, so microwave sounders such as ATMS provide complementary observations.

**Example data:** NOAA STAR’s [CrIS product page](https://www.star.nesdis.noaa.gov/jpss/CrIS.php) describes CrIS spectral observations and links to calibration and monitoring products.

### CERES

The Clouds and the Earth’s Radiant Energy System (CERES) instruments measure broadband reflected shortwave and outgoing longwave radiation at the top of the atmosphere. Together with cloud observations, these data help scientists study Earth’s energy budget.

**Example data:** NASA Langley’s [CERES data-products page](https://ceres.larc.nasa.gov/data/) describes the radiation-budget products and provides data ordering and visualization tools.

## 2. Image Interpretation

### A reliable way to read a satellite dataset

1. **Start with the metadata:** check the mission, instrument, variable, wavelength/bands, acquisition time, units, spatial resolution, location, color scale, and whether values are measurements or retrieved products.
2. **Identify the signal:** visible reflectance, thermal brightness temperature, microwave brightness temperature/backscatter, lidar/radar profile, gravity anomaly, or a derived index. The display may be true color, false color, a spectrum, a vertical profile, or a retrieved map.
3. **Check the footprint and viewing conditions:** determine whether it is a broad swath, narrow track, or profile and whether daylight, clouds, smoke, viewing angle, season, or surface type affects the observation.
4. **Read the axes and scale:** distinguish a color-enhanced image from numerical values; check whether the scale is linear, logarithmic, anomaly-based, or clipped.
5. **Compare like with like:** align times, units, footprints, and reference baselines before comparing sensors or locations.
6. **Describe evidence and limits:** point to the pattern and supporting values or locations, then name a plausible limitation. A map correlation does not prove a cause.

### Match the mission to the image or measurement

- **MODIS/Aqua and VIIRS/Suomi NPP:** Broad-swath visible/infrared imagery and derived maps for clouds, fires, vegetation, snow, aerosols, and temperature.
- **GOES/ABI:** Frequent regional weather imagery; **GLM:** lightning observations.
- **CALIPSO/CALIOP:** Narrow-track lidar backscatter profiles showing vertical cloud and aerosol layers.
- **CloudSat/CPR:** Narrow-track radar profiles showing cloud and precipitation structure.
- **GPM/DPR and GMI:** Precipitation maps and vertical rain/snow structure.
- **Jason/Sentinel-6 and GRACE/GRACE-FO:** Altimetry measures sea-surface height; gravimetry tracks mass changes in ice, groundwater, and oceans.
- **OCO-2, Aura, TROPOMI, and CrIS:** Spectral measurements or retrieved atmospheric composition and profile products.
- **PACE/OCI:** Hyperspectral ocean-color and atmospheric products.
- **ASTER and ECOSTRESS:** Targeted land observations, including thermal imagery; ASTER also provides multispectral land imagery and stereo elevation data.
- **CERES:** Broadband measurements of reflected shortwave and outgoing longwave radiation.

### Common interpretation cautions

- A false-color composite does not show what the eye would see; read its band assignment.
- A thermal image shows emitted radiation or a retrieved surface temperature, not reflected sunlight.
- A dark pixel can reflect the selected band, absorption, or weak backscatter; it does not always mean the target is absent.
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

### Practice calculations

Keep units consistent and show your setup.

1. **Wien:** An object is at 300 K. Estimate its peak wavelength using $b=2898\;\mu\mathrm{m\,K}$.
2. **Stefan–Boltzmann ratio:** If temperature rises from 300 K to 330 K and emissivity stays constant, by what factor does emitted exitance change?
3. **IFOV:** A sensor at 700 km altitude has angular IFOV of 20 microradians. Estimate its nadir ground footprint.
4. **NDVI:** A pixel has NIR = 0.60 and Red = 0.20. Calculate NDVI.
5. **Orbit comparison:** Which is better suited to tracking minute-by-minute changes over one region: a polar-orbiting LEO imager or a geostationary imager? Name one trade-off.
6. **Instrument match:** Choose an instrument for (a) vertical aerosol-layer height, (b) rapid hurricane imagery, (c) global mass change in groundwater, and (d) 3D precipitation structure.

#### Answer key

1. $\lambda_{\max}=2898/300\approx9.66\;\mu\mathrm{m}$, in thermal infrared.
2. $M_2/M_1=(330/300)^4\approx1.46$; about a 46% increase.
3. $700\;\mathrm{km}\times20\times10^{-6}=0.014\;\mathrm{km}=14\;\mathrm{m}$ (idealized nadir footprint; actual GSD/resolution may be larger).
4. $(0.60-0.20)/(0.60+0.20)=0.50$.
5. Geostationary: frequent updates over a fixed region, but usually coarser spatial detail and limited coverage away from its viewing disk.
6. (a) CALIPSO/CALIOP; (b) GOES/ABI; (c) GRACE/GRACE-FO; (d) GPM/DPR.

## Quick recall

- **Radar = microwave return; lidar = laser return.** Both are active; cloud penetration depends on wavelength and target.
- **NIR bright + red dark** often indicates healthy green vegetation; **water is usually dark in NIR/SWIR**.
- **Wien:** hotter means a shorter peak wavelength. **Stefan–Boltzmann:** emitted energy scales as $T^4$.
- **Geostationary = fixed view, frequent updates. Polar LEO = broad global sampling over time.**
- **Spatial, spectral, temporal, and radiometric** resolution describe different properties.
- **Altimetry = height; Doppler = radial motion; gravimetry = mass change; spectroscopy = composition.**

## How to prepare

For each mission, learn its **orbit, instrument, measured variable, coverage, and main application**. When you interpret a dataset, first check its legend, units, date, scale, and color assignments. Be ready to distinguish a conventional image from a profile, spectrum, or derived map, and to explain what the sensor measures directly versus what a retrieval calculates. Note resolution, clouds, viewing time, assumptions, and uncertainty when they matter. Check the current Science Olympiad rules for the event scope and permitted resources.

## Starting points for further study

- NASA Earth Observatory and NASA mission pages.
- NASA Aqua/MODIS, CALIPSO, CloudSat, GPM, OCO-2, PACE, ASTER, and ECOSTRESS mission pages.
- NOAA GOES, Suomi NPP, JPSS, and CrIS resources.
- ESA Sentinel-5P/TROPOMI and Aura mission resources.
- [Science Olympiad Remote Sensing event guide](https://www.scio.ly/guides/remote-sensing) and [Remote Sensing Wiki](https://scioly.org/wiki/Remote_Sensing).
- [NASA image and media usage guidelines](https://www.nasa.gov/nasa-brand-center/images-and-media/).
- Current Science Olympiad rules and event materials.
