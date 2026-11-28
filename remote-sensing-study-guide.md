# Remote Sensing Study Guide

Use this guide to connect what a sensor measures with what you can infer from its data. It covers sensors, radiation, orbits, image geometry, and satellite datasets. Check the current event rules and official reference tables too; topics and permitted resources can vary by year and division.

## 1. Start with the big picture

**Remote sensing** measures properties of Earth from a distance by detecting electromagnetic radiation or changes in gravity. When you look at a measurement, start with four questions:

1. **What is being measured?** Reflected sunlight, thermal emission, returned radar/laser energy, or gravity-related motion?
2. **What can the signal see through?** Clouds, smoke, vegetation, or the ocean surface?
3. **What are the sampling limits?** Spatial detail, spectral bands, revisit time, and sensitivity?
4. **What does the dataset actually report?** A radiance/brightness temperature, a retrieved geophysical property, or a model-assisted estimate?

### Active vs. passive

| Type | Energy source | Examples | Key strengths and limits |
|---|---|---|---|
| **Passive** | Naturally available radiation: reflected sunlight or emitted thermal/microwave energy | Optical/IR imagers, radiometers, OCO-2 | Reflected-light measurements usually need daylight and clear views. Thermal emission can be measured at night, but clouds may still block the surface. |
| **Active** | Instrument transmits energy and measures its return | Radar, lidar, laser/radar altimeters | Can operate day or night. Microwave radar often sees through clouds; lidar gives fine vertical detail but is strongly attenuated by clouds/aerosols. Penetration depends on wavelength and material. |

**Important distinction:** “Active” does not automatically mean “sees through clouds.” Microwave radar is often cloud-penetrating; visible/NIR lidar is not.

## 2. Instruments: what each one measures

| Instrument | Signal and measurement | Typical use |
|---|---|---|
| Optical / IR imager | 2D image in visible, NIR, SWIR, or thermal-IR bands | Land cover, clouds, fires, surface temperature |
| Radiometer | Radiance or radiant energy in one or more bands; may image or make a point/profile measurement | Radiation budget, temperature, ocean/atmosphere observations |
| Lidar | Transmitted laser pulse; return time and strength | Elevation, aerosols, cloud layers, vegetation structure |
| Radar altimeter | Microwave pulse travel time, usually looking nadir | Sea-surface height, wave height, ice/surface elevation |
| Precipitation radar | Microwave backscatter through a vertical column | 3D rain/snow structure and precipitation rate |
| Doppler radar | Frequency/phase shift of returned signal | Radial motion of precipitation or other targets; does not directly give full wind direction/speed without geometry or additional measurements |
| Space gravimetry | Changes in satellite motion or satellite-to-satellite distance | Changes in water, ice, and ocean mass; e.g., GRACE/GRACE-FO |

A **radiance** is energy arriving from a direction per area, solid angle, and wavelength interval; it is not automatically the same as surface reflectance or temperature. Many geophysical products are retrieved from calibrated measurements using physical models and corrections.

## 3. Radiation, atmosphere, and surface interactions

Radiation may be **reflected**, **transmitted**, **absorbed**, or **emitted**. The atmosphere and surface alter the signal before it reaches a sensor.

- **Refraction:** bending at a boundary between materials with different refractive indices: $n_1\sin\theta_1=n_2\sin\theta_2$.
- **Attenuation:** reduction of the direct beam by absorption and scattering.
- **Rayleigh scattering:** particles much smaller than the wavelength; approximately proportional to $1/\lambda^4$. Short blue wavelengths scatter more strongly than red, helping explain the blue sky.
- **Mie scattering:** particles comparable in size to the wavelength, such as aerosols and haze; often has strong forward scattering and weaker wavelength dependence.
- **Non-selective scattering:** particles much larger than visible wavelengths, such as cloud droplets, scatter visible colors more similarly, making clouds appear white.

### Spectral fingerprints

- **Water:** strongly absorbs NIR and SWIR, so open water is usually dark in those bands. Turbid or algae-rich water can be brighter in visible bands.
- **Healthy vegetation:** chlorophyll absorbs much blue and red light; leaves reflect strongly in NIR. This red/NIR contrast supports vegetation indices. SWIR responds to leaf water content.
- **Snow/ice:** often bright in visible light; SWIR absorption can help distinguish snow from many clouds and other bright surfaces.
- **Clouds:** often bright in visible imagery and can obscure the surface; thermal bands help estimate cloud-top temperature.

### Spectroscopy

A spectrum plots signal against wavelength. A source may show a broad **continuum**, bright **emission** lines/bands, or dark **absorption** lines/bands. Molecules such as H₂O, CO₂, O₃, CH₄, and NO₂ absorb at characteristic wavelengths. A sensor measures bands over finite wavelength ranges, not infinitely narrow lines.

**Band ratios and indices** combine bands to emphasize a property and sometimes reduce illumination or slope effects. For vegetation:

$$\mathrm{NDVI}=\frac{\mathrm{NIR}-\mathrm{Red}}{\mathrm{NIR}+\mathrm{Red}}$$

NDVI is generally larger for green vegetation than bare soil or water, but clouds, shadows, soil background, season, and saturation in dense vegetation can affect it. A ratio is not a direct measurement of “health” without context.

## 4. Thermal radiation and two laws to know

Use **Kelvin** for temperature in radiation equations.

**Wien’s displacement law** predicts the wavelength of peak emission:

$$\lambda_{\max}=\frac{b}{T},\qquad b\approx 2898\;\mu\mathrm{m\,K}$$

Hotter objects peak at shorter wavelengths. The Sun peaks near visible wavelengths; Earth’s much cooler surface peaks in thermal infrared.

**Stefan–Boltzmann law** gives total emitted radiant exitance for an idealized graybody:

$$M=\varepsilon\sigma T^4,\qquad \sigma\approx5.67\times10^{-8}\;\mathrm{W\,m^{-2}\,K^{-4}}$$

Here $\varepsilon$ is emissivity (0 to 1). Real satellite retrievals also account for atmosphere, reflected radiation, and sensor response; brightness temperature is not always identical to actual surface temperature.

## 5. Orbits and observation timing

Kepler’s laws: (1) orbits are ellipses with the system’s center of mass at a focus; (2) equal areas are swept in equal times, so a satellite moves faster near periapsis; (3) period squared is proportional to semi-major axis cubed.

$$T^2=\frac{4\pi^2}{GM}a^3$$

| Orbit | Core idea | Typical remote-sensing role |
|---|---|---|
| **LEO** | Low Earth Orbit, roughly 160–2,000 km; about 90–120 min per orbit | High spatial detail; polar and sun-synchronous satellites commonly operate here |
| **MEO** | Between LEO and geosynchronous altitude | Navigation and some Earth-observation missions |
| **Geosynchronous** | Period equals one sidereal day (about 23 h 56 min) | Repeated views of the same broad region |
| **Geostationary** | Circular, equatorial geosynchronous orbit; appears fixed over one longitude; about 35,786 km altitude | Frequent weather images, with coarser ground sampling than nearby LEO instruments |
| **Polar / near-polar** | High inclination; passes over or near both poles as Earth rotates beneath it | Global coverage over time |
| **Sun-synchronous** | Near-polar LEO with precession that keeps local solar crossing time nearly constant | Comparable illumination between repeat observations |
| **Highly elliptical orbit (HEO)** | Eccentric orbit with large altitude variation; often lingers near apogee | Long dwell over high-latitude regions in some designs |

**Do not confuse** geosynchronous (period matches Earth’s rotation) with geostationary (also equatorial and nearly circular). Revisit time depends on orbit, swath width, latitude, and off-nadir pointing; it is not necessarily equal to orbital period.

## 6. Image geometry and the four resolutions

- **Angular resolution:** ideal diffraction limit $\alpha\approx1.22\lambda/D$, where $\lambda$ is wavelength and $D$ is aperture diameter. Actual resolution also depends on optics, detector, motion, and processing.
- **IFOV:** angular footprint of one detector element. Near nadir and for small angles, ground footprint $\approx H\times\mathrm{IFOV}_{\mathrm{angular}}$, with angle in radians and altitude/range $H$ in matching length units.
- **GSD:** ground distance between neighboring pixel centers. GSD is a sampling interval, not always the same as true resolving power.
- **FOV / swath:** total viewing angle / ground width covered across-track.
- **Frame rate and line rate:** how quickly image frames or scan lines are collected; adequate rate and overlap help avoid gaps along track.

| Resolution | Meaning | Example trade-off |
|---|---|---|
| **Spatial** | Smallest ground detail sampled/resolved | Finer pixels usually mean narrower swath or more data |
| **Spectral** | Number and width of wavelength bands | More/narrower bands can separate materials, but may have lower signal per band |
| **Temporal** | How often the same place is observed | Geostationary: frequent regional views; polar LEO: global coverage with less-frequent local views |
| **Radiometric** | Sensitivity to signal differences, often related to bit depth/noise | More quantization levels can represent finer intensity differences, but do not alone guarantee better data |

**Geometry check:** larger altitude increases the ground footprint for the same angular IFOV. Larger aperture improves ideal diffraction-limited angular resolution. Off-nadir views stretch footprints and add atmospheric path length.

## 7. Satellite and instrument recognition

| Mission / instrument | Measurement signature | Best match among common questions |
|---|---|---|
| **MODIS — Aqua / Terra** | 36-band passive visible-to-thermal-IR imaging | Clouds, aerosols, fires, land/ocean color, land and sea-surface temperature |
| **VIIRS — Suomi NPP / NOAA-20/21** | Visible/IR imaging, including day-night observations | Clouds, fires, night lights, aerosols, storms |
| **GOES / ABI + GLM** | Geostationary visible/IR/water-vapor imagery; lightning mapping | Rapidly evolving storms, hurricanes, cloud-top changes, lightning |
| **CALIPSO / CALIOP** | Active lidar vertical profiles | Height and layering of clouds and aerosols; fine vertical structure, but cloud attenuation matters |
| **CloudSat / CPR** | Active 94 GHz (W-band) cloud-profiling radar | Vertical cloud structure and cloud water/ice; radar may miss some very thin clouds |
| **GPM / DPR + GMI** | Ku/Ka-band precipitation radar plus microwave imager | 3D precipitation structure and global rain/snow estimates |
| **Jason series / Sentinel-6** | Radar altimetry | Sea-surface height, sea-level trends, ocean circulation, significant wave height |
| **GRACE / GRACE-FO** | Twin-satellite gravity/mass-change observations | Changes in ice sheets, groundwater, and ocean mass; not direct sea-surface-height imaging |
| **OCO-2** | High-resolution NIR/SWIR absorption spectroscopy | Column-averaged dry-air CO₂, reported as $X\mathrm{CO}_2$ |
| **Aura / OMI, MLS, TES** | UV/visible and IR/microwave atmospheric composition measurements | Ozone and trace gases such as NO₂ and SO₂; atmospheric chemistry and profiles |
| **TROPOMI / Sentinel-5P** | Wide-swath UV-visible-NIR-SWIR spectroscopy | Maps of NO₂, O₃, SO₂, CO, CH₄, formaldehyde, and aerosols |
| **PACE / OCI, SPEXone, HARP2** | Hyperspectral ocean color plus multi-angle polarimetry | Phytoplankton, ocean color, aerosols, and particle properties |
| **ASTER / Terra** | Higher-spatial-resolution VNIR/SWIR/TIR imaging | Surface geology/mineralogy, volcanoes, thermal anomalies, land-surface temperature |
| **ECOSTRESS / ISS** | Five-band thermal-IR radiometer; varying local observation times | High-resolution land-surface temperature, evapotranspiration, and plant water stress |
| **CrIS / Suomi NPP** | Hyperspectral infrared sounding | Atmospheric temperature and water-vapor profiles |
| **CERES / Aqua and Suomi NPP** | Broadband radiometry | Top-of-atmosphere reflected shortwave and outgoing longwave radiation; Earth energy budget |

### Example imagery and data pages

These are satellite observations or maps made from their data, not spacecraft artwork. The local previews are reduced copies from official agency galleries; follow each source link for the full context and credit. NASA imagery is generally available for educational and informational use with attribution. Check the [NASA media usage guidelines](https://www.nasa.gov/nasa-brand-center/images-and-media/) and each source page for any third-party restrictions before reusing an image.

| Mission family | Example |
|---|---|
| **MODIS — Aqua / Terra** | <a href="https://images.nasa.gov/details/PIA18097"><img src="assets/satellite-gallery/modis-aqua-hurricane.jpg" alt="MODIS image of Hurricane Amanda off Mexico, captured by NASA's Aqua satellite on May 25, 2014." width="320"></a><br>Hurricane Amanda in a MODIS image from Aqua. [NASA image record](https://images.nasa.gov/details/PIA18097).<br><small>Credit: NASA/GSFC.</small> |
| **VIIRS — Suomi NPP / NOAA-20 / NOAA-21** | <a href="https://images.nasa.gov/details/PIA18033"><img src="assets/satellite-gallery/viirs-suomi-earth.jpg" alt="Global Blue Marble composite made from VIIRS observations by Suomi NPP; it combines multiple images rather than showing one instant." width="320"></a><br>A global Blue Marble composite made from Suomi NPP VIIRS observations; it combines multiple images, not one instantaneous view. [NASA image record](https://images.nasa.gov/details/PIA18033).<br><small>Credit: NASA.</small> |
| **GOES / ABI** | <a href="https://images.nasa.gov/details/GSFC_20171208_Archive_e000007"><img src="assets/satellite-gallery/goes-16-eclipse.jpg" alt="GOES-16 ABI image showing the Moon's shadow crossing the continental United States during the 2017 solar eclipse." width="320"></a><br>GOES-16 ABI captured the Moon's shadow crossing the United States during the 2017 eclipse. [NASA image record](https://images.nasa.gov/details/GSFC_20171208_Archive_e000007). |
| **CALIPSO / CALIOP** | CALIPSO's [NASA mission and data-access page](https://science.nasa.gov/mission/calipso/) links to the LaRC Atmospheric Science Data Center, where CALIOP lidar profiles show cloud and aerosol layers. No locally copied profile is included here. |
| **CloudSat / CPR** | <a href="https://images.nasa.gov/details/PIA21947"><img src="assets/satellite-gallery/cloudsat-irma-profile.jpg" alt="Data visualization of Hurricane Irma's three-dimensional structure based on CloudSat radar observations from September 6, 2017." width="320"></a><br>A visualization based on CloudSat radar observations shows Hurricane Irma's vertical structure. [NASA image record](https://images.nasa.gov/details/PIA21947).<br><small>Credit: NASA/JPL-Caltech/CIRA.</small> |
| **GPM / DPR + GMI** | <a href="https://science.nasa.gov/mission/gpm/"><img src="assets/satellite-gallery/gpm-cyclone.jpg" alt="Extratropical cyclone in the Pacific Ocean off Japan, observed by the GPM Microwave Imager on March 10, 2014." width="320"></a><br>The GPM Microwave Imager observed an extratropical cyclone off Japan on March 10, 2014. [NASA GPM mission page](https://science.nasa.gov/mission/gpm/).<br><small>Credit: NASA Goddard.</small> |
| **Jason series / Sentinel-6** | <a href="https://images.nasa.gov/details/PIA07219"><img src="assets/satellite-gallery/jason-tsunami-height.jpg" alt="Sea-surface height measured by Jason radar altimetry two hours after the 2004 Sumatra earthquake." width="320"></a><br>Jason altimetry mapped sea-surface height after the 2004 Sumatra earthquake. [NASA image record](https://images.nasa.gov/details/PIA07219).<br><small>Credit: NASA/JPL/CNES/National Institute of Advanced Industrial Science and Technology, Japan.</small> |
| **GRACE / GRACE-FO** | <a href="https://images.nasa.gov/details/PIA16840"><img src="assets/satellite-gallery/grace-groundwater.jpg" alt="Groundwater storage trends across the United States measured by GRACE satellites from 2003 to 2012." width="320"></a><br>GRACE measurements show groundwater-storage trends across the United States from 2003–2012. [NASA image record](https://images.nasa.gov/details/PIA16840).<br><small>Credit: NASA/JPL-Caltech/University of Texas Center for Space Research.</small> |
| **OCO-2** | <a href="https://images.nasa.gov/details/PIA23781"><img src="assets/satellite-gallery/oco2-co2-map.jpg" alt="OCO-2 map of atmospheric carbon dioxide columns over Las Vegas on February 8, 2018." width="320"></a><br>OCO-2 mapped atmospheric CO₂ columns over Las Vegas on February 8, 2018. [NASA image record](https://images.nasa.gov/details/PIA23781).<br><small>Credit: NASA/JPL-Caltech/University of Utah.</small> |
| **Aura / OMI** | <a href="https://images.nasa.gov/details/GSFC_20171208_Archive_e001962"><img src="assets/satellite-gallery/aura-omi-ozone.jpg" alt="Antarctic ozone concentrations measured by Aura's Ozone Monitoring Instrument on September 12, 2010." width="320"></a><br>OMI on Aura mapped Antarctic ozone on September 12, 2010. [NASA image record](https://images.nasa.gov/details/GSFC_20171208_Archive_e001962).<br><small>Credit: NASA Earth Observatory/NASA Goddard.</small> |
| **TROPOMI / Sentinel-5P** | ESA's [Sentinel-5P mission page](https://www.esa.int/missions/about-us/directorates/earth-observation-programmes/copernicus/sentinel-5p) features examples of TROPOMI observations, including maps of ozone and other trace gases. It is linked rather than copied here because reuse terms for an individual ESA image were not verified. |
| **PACE / OCI** | <a href="https://pace.oceansciences.org/gallery_more.htm?id=2329"><img src="assets/satellite-gallery/pace-chatham-bloom.jpg" alt="PACE Ocean Color Instrument image of a phytoplankton bloom near the Chatham Islands, captured November 6, 2025." width="320"></a><br>PACE's Ocean Color Instrument captured a phytoplankton bloom near the Chatham Islands on November 6, 2025. [NASA PACE gallery entry](https://pace.oceansciences.org/gallery_more.htm?id=2329).<br><small>Credit: NASA PACE.</small> |
| **ASTER / Terra** | <a href="https://images.nasa.gov/details/PIA23426"><img src="assets/satellite-gallery/aster-kincade-fire.jpg" alt="ASTER image of burn damage from California's Kincade Fire, captured by NASA's Terra satellite on November 3, 2019." width="320"></a><br>ASTER on Terra imaged burn damage from California's Kincade Fire on November 3, 2019. [NASA image record](https://images.nasa.gov/details/PIA23426).<br><small>Credit: NASA/JPL-Caltech.</small> |
| **ECOSTRESS / ISS** | <a href="https://images.nasa.gov/details/PIA23148"><img src="assets/satellite-gallery/ecostress-europe-heatwave.jpg" alt="ECOSTRESS surface-temperature maps of four European cities during the June 2019 heat wave." width="320"></a><br>ECOSTRESS mapped surface temperatures in four European cities during the June 2019 heat wave. [NASA image record](https://images.nasa.gov/details/PIA23148).<br><small>Credit: NASA/JPL-Caltech.</small> |
| **CrIS / Suomi NPP** | NOAA STAR's [CrIS product page](https://www.star.nesdis.noaa.gov/jpss/CrIS.php) describes CrIS spectral observations and links to calibration and monitoring products. No locally copied Earth-data image is included here. |
| **CERES / Aqua and Suomi NPP** | NASA Langley's [CERES data-products page](https://ceres.larc.nasa.gov/data/) describes the Earth-radiation-budget products and provides data ordering and visualization tools. No locally copied data image is included here. |

### Match the question to the instrument

- **“When did the storm intensify?”** Look for high-cadence geostationary GOES imagery.
- **“How tall are the cloud/aerosol layers?”** CALIPSO lidar; CloudSat radar adds cloud-column structure.
- **“Where is rain falling through the column?”** GPM DPR, supported by GMI microwave observations.
- **“Is global sea level changing, and why?”** Jason/Sentinel-6 measures sea-surface height; GRACE helps quantify mass contributions from land ice and water storage.
- **“Where is atmospheric CO₂ concentrated?”** OCO-2 absorption spectroscopy; remember it measures a column-average, not a surface-only reading.
- **“How much energy leaves Earth?”** CERES broadband radiometers.
- **“Is vegetation water-stressed?”** ECOSTRESS thermal measurements can reveal surface-temperature/evapotranspiration patterns; interpretation needs weather and land-cover context.

## 8. How to read a satellite dataset

1. **Start with the metadata:** check the platform, instrument, acquisition time, units, spatial resolution, band names, color scale, and whether the values are measurements or retrieved products.
2. **Work out what the signal represents:** visible reflectance, thermal brightness temperature, microwave brightness temperature or backscatter, a lidar/radar profile, a gravity anomaly, or a derived index.
3. **Check the viewing conditions:** note daylight, clouds, smoke, viewing angle, season, surface type, and sensor footprint.
4. **Read the scale carefully:** a color-enhanced image is not the same as a set of numerical values. Check whether the scale is linear, logarithmic, anomaly-based, or clipped.
5. **Make fair comparisons:** align times, units, footprints, and reference baselines before comparing sensors or locations.
6. **Describe both the pattern and its limits:** support your interpretation with values or locations, then mention a plausible limitation. A pattern on a map does not prove its cause.

**Common traps:** confusing brightness temperature with surface temperature; reading a radar/lidar profile as a 2D surface image; assuming a dark pixel means no signal; treating a retrieval as a direct measurement; comparing different seasons or color scales; and assuming a satellite sees through all clouds.

## 9. Practice calculations

Try these before checking the key. Keep units consistent and show the setup.

1. **Wien:** An object is at 300 K. Estimate its peak wavelength using $b=2898\;\mu\mathrm{m\,K}$.
2. **Stefan–Boltzmann ratio:** If temperature rises from 300 K to 330 K and emissivity stays constant, by what factor does emitted exitance change?
3. **IFOV:** A sensor at 700 km altitude has angular IFOV of 20 microradians. Estimate its nadir ground footprint.
4. **NDVI:** A pixel has NIR = 0.60 and Red = 0.20. Calculate NDVI.
5. **Orbit comparison:** Which is better suited to tracking minute-by-minute changes over one region: a polar-orbiting LEO imager or a geostationary imager? Name one trade-off.
6. **Instrument match:** Choose an instrument for (a) vertical aerosol-layer height, (b) rapid hurricane imagery, (c) global mass change in groundwater, and (d) 3D precipitation structure.

### Answer key

1. $\lambda_{\max}=2898/300\approx9.66\;\mu\mathrm{m}$, in thermal infrared.
2. $M_2/M_1=(330/300)^4\approx1.46$; about a 46% increase.
3. $700\;\mathrm{km}\times20\times10^{-6}=0.014\;\mathrm{km}=14\;\mathrm{m}$ (idealized nadir footprint; actual GSD/resolution may be larger).
4. $(0.60-0.20)/(0.60+0.20)=0.50$.
5. Geostationary. It revisits rapidly over a fixed region but has coarser spatial detail than many LEO sensors and limited coverage away from its viewing disk.
6. (a) CALIPSO/CALIOP; (b) GOES/ABI; (c) GRACE/GRACE-FO; (d) GPM/DPR.

## 10. Quick recall

- **Radar = microwave return; lidar = laser return.** Both are active; cloud penetration depends on wavelength and target.
- **NIR bright + red dark** often indicates healthy green vegetation; **water is usually dark in NIR/SWIR**.
- **Wien:** hotter means shorter peak wavelength. **Stefan–Boltzmann:** emitted energy scales as $T^4$.
- **Geostationary = fixed view, frequent updates. Polar LEO = broad global sampling over time.**
- **Spatial / spectral / temporal / radiometric** are four different kinds of resolution.
- **Altimetry = height; Doppler = radial motion; gravimetry = mass change; spectroscopy = composition.**

## Sources to check alongside this guide

- [Science Olympiad Remote Sensing event guide](https://www.scio.ly/guides/remote-sensing)
- [Science Olympiad Remote Sensing Wiki](https://scioly.org/wiki/Remote_Sensing)
