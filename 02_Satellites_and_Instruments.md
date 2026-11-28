# 02 — Satellites and instruments named in the event scope

## 1. How to study the instrument list

Learn each system by linking it to:
1. The physical quantity or phenomenon.
2. The instrument's measurement method.
3. The kind of image or dataset that may appear.
4. A limitation or interpretation caution.

The official rules identify a finite set of satellite/instrument names for image and dataset interpretation. They also say that necessary context, such as sensors and bands, should be provided when needed.

**Accuracy note:** A satellite platform may carry multiple instruments, and an event topic may list several systems together. Do not assume every instrument on the list uses every sensing method in that topic. For example, MODIS is an optical/infrared imaging radiometer, not a Doppler radar. Read the instrument name and the variable shown.

## 2. Master association table

| Satellite / instrument | High-value association | Measurement idea |
|---|---|---|
| MODIS on Aqua | Clouds, precipitation/extreme-weather context, aerosols/trace gases, atmospheric and sea-surface temperature | Broad-swath optical and infrared observations |
| CALIPSO | Clouds and aerosols; vertical atmospheric structure | Space-based lidar profiles |
| CloudSat | Clouds and precipitation | Cloud-profiling radar |
| GOES | Frequent weather and cloud monitoring; atmospheric conditions | Geostationary weather observations |
| Suomi NPP | Earth/atmosphere observations; platform for several listed instruments | Satellite platform |
| GPM | Global precipitation | Precipitation radar and microwave observations within the mission |
| PACE | Ocean and atmosphere; aerosols and radiative-energy context in the event list | Ocean-color and atmospheric observations |
| JASON | Sea-surface height / sea-level and surface-wave context | Radar altimetry |
| GRACE | Mass redistribution and gravity-field changes; sea-level context | Space-based gravimetry |
| OCO-2 | Atmospheric carbon dioxide (CO₂) | Spectroscopic gas measurement |
| Aura | Atmospheric composition and trace gases | Atmospheric remote sensing |
| ECOSTRESS | Surface temperature / thermal ecosystem observations | Thermal infrared imaging |
| ATMS | Atmospheric temperature and moisture sounding | Microwave sounder |
| CrIS on Suomi NPP | Atmospheric temperature and trace-gas sounding | Infrared sounder |
| CERES on Suomi NPP | Earth's radiative energy flux | Broadband radiometry |

## 3. Weather, clouds, precipitation, and extreme events

### MODIS on Aqua
MODIS is a multispectral imaging radiometer that observes Earth in visible, near-infrared, shortwave-infrared, and thermal-infrared bands. It can support observations of cloud properties, aerosols, land, ocean, and temperature-related products.

**Interpretation:** Check which MODIS product is shown. A true-color image, cloud product, aerosol optical depth map, and sea-surface-temperature map do not represent the same variable.

### CALIPSO
CALIPSO used lidar to study vertical distributions of clouds and aerosols. A lidar profile can show where layers occur vertically, which a single two-dimensional surface image may not reveal.

**Interpretation:** A vertical curtain/profile is often about altitude and layer structure, not a conventional overhead color photograph.

### CloudSat
CloudSat's cloud-profiling radar observes cloud structure and precipitation-related properties. Radar returns depend on the size, number, phase, and distribution of hydrometeors, as well as instrument characteristics.

**Interpretation:** Stronger radar return does not translate directly into a simple rainfall amount unless the product's retrieval and legend explain that relationship.

### GOES
GOES is a geostationary weather-satellite series. Its major strength is frequent observation of the same broad region, which supports monitoring of cloud development and rapidly changing weather.

**Interpretation:** Geostationary coverage is excellent for time evolution, but a geostationary view does not provide uniform spatial detail everywhere; viewing geometry becomes more oblique near the edge of the disk.

### Suomi NPP
Suomi National Polar-orbiting Partnership is a satellite platform carrying several instruments used to observe Earth's atmosphere and surface. The event list specifically names CrIS, ATMS, and CERES in relevant categories.

**Interpretation:** Distinguish the spacecraft (platform) from the instrument that makes a particular measurement.

### GPM
The Global Precipitation Measurement mission studies precipitation globally. Its core observatory includes a precipitation radar and microwave imager; the broader mission uses partner satellites to improve sampling.

**Interpretation:** Precipitation estimates are retrieved from microwave/radar observations and algorithms; they are not simply direct readings of rain gauge totals at every pixel.

## 4. Sea level and surface waves

### JASON
The Jason series uses radar altimetry to measure sea-surface height. The satellite measures its distance to the ocean surface and combines that range with precise orbit information to estimate sea-surface height.

Important distinctions:
- Sea-surface height varies with tides, currents, winds, waves, and ocean circulation.
- Long-term sea-level change requires consistent measurements and corrections.
- A single map or pass is not enough to establish a long-term trend.

### GRACE
GRACE and its follow-on mission detect changes in Earth's gravity field by measuring changes in the separation/motion of paired satellites. Gravity changes can reveal changes in mass distribution, including ice sheets, glaciers, groundwater, and ocean mass.

**Key contrast:** JASON measures sea-surface height by radar altimetry; GRACE detects mass redistribution through gravity-field changes. They provide different kinds of evidence.

### PACE
PACE (Plankton, Aerosol, Cloud, ocean Ecosystem) is associated with ocean-color and atmospheric observations. The event rules include PACE in the listed contexts for sea-level/surface-wave, gas/aerosol, and radiative-energy topics. Use the data and context supplied in the question rather than assuming every PACE product measures the same variable.

## 5. Greenhouse gases, trace gases, and aerosols

### OCO-2
The Orbiting Carbon Observatory-2 measures reflected sunlight in spectral bands sensitive to carbon dioxide and oxygen. Spectral analysis supports estimates of column-averaged atmospheric CO₂.

**Interpretation:** A CO₂ map is a retrieved atmospheric concentration/column product, not a direct photograph of carbon dioxide.

### Aura
Aura is a NASA atmospheric-composition mission with instruments that observe gases and aerosols. It helps scientists study ozone, air quality, and atmospheric chemistry.

### MODIS, GOES, Suomi NPP, CALIPSO, and PACE
These systems appear in the event's gas/trace-gas/aerosol topic list. Their instruments and products differ:
- Imaging radiometers can map aerosol-related optical properties.
- Lidar can profile aerosol layers vertically.
- Spectrometers/sounders can estimate atmospheric gas concentrations.
- Geostationary observations can track rapid changes over a region.

Do not identify an instrument from color alone. Use metadata, measurement type, units, and any supplied sensor/band information.

## 6. Atmospheric and sea-surface temperatures

| System | Relevant approach |
|---|---|
| MODIS on Aqua | Visible/IR observations, including thermal products |
| ECOSTRESS | Thermal infrared observations of land-surface temperature and plant water-stress-related conditions |
| ATMS | Microwave atmospheric sounding |
| GOES | Frequent multispectral observations, including infrared temperature-related products |
| CrIS on Suomi NPP | Infrared sounding of atmospheric temperature and composition |

**Surface temperature versus air temperature:** Land-surface temperature is the radiometric temperature of the surface skin/target under a retrieval model. Near-surface air temperature is measured in the air. They are related but not interchangeable.

## 7. Radiative energy flux

### CERES on Suomi NPP
CERES (Clouds and the Earth's Radiant Energy System) measures broadband radiation reflected and emitted by Earth. These data help quantify Earth's radiation budget.

### PACE
PACE is also included in the event list for radiative-energy-flux context. Follow the particular dataset's metadata and explanation.

**Interpretation:** Radiative flux is energy per unit area per unit time, commonly W/m². Distinguish incoming solar, reflected solar, outgoing longwave, and net flux.

## 8. Identification drill

| If the prompt emphasizes… | Consider… |
|---|---|
| Atmospheric CO₂ | OCO-2 |
| Cloud vertical layers / aerosol profiles | CALIPSO |
| Cloud-profiling radar | CloudSat |
| Global precipitation | GPM |
| Frequent same-region weather monitoring | GOES |
| Sea-surface height by radar altimetry | JASON |
| Gravity-field / mass redistribution | GRACE |
| Thermal ecosystem / land-surface observations | ECOSTRESS |
| Atmospheric temperature sounding | ATMS or CrIS |
| Earth's radiation budget | CERES |
| Multiple broad optical/IR Earth-observation products | MODIS on Aqua |

Use this as a memory aid, not as a substitute for reading the data caption. Several platforms appear in more than one event topic.
