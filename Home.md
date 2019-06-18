Welcome to the SBER-Nomis-Database wiki!

# 1. Input files format

## 1.1 File specification

- File extension: .tsv
- Column separation: \t

## 1.2 Values specifications

- Glacier: glacier unique identifier
- Location: UP or DN
- Patch: 1,2 or 3

|glacier    |location     |patch        | metric[unit]|
|-----------|-------------|-------------|-------------|
|GL1        |UP           |1            |45.6         |
|GL1        |UP           |2            |35.6         |
|GL1        |UP           |3            |25.6         |
|GL1        |DN           |1            |40.6         |

## 1.3 Metrics and units
This section contains a list of all the samples-specific and glacier-specific metrics with the corresponding unit and replicate number.

### 1.3.1 Field metrics

|Metric                                  |Metric ID    |Unit             |Replicates  |
|----------------------------------------|-------------|-----------------|------------|
|Sampling date                           |date         |YYYY/MM/DD       |            |
|Sampling time                           |time         |HH:MM            |            |
|Longitude                               |long         |decimal degrees  |            |
|Latitude                                |lat          |decimal degrees  |            |
|Altitude                                |alt          |m.a.s.l.         |            |
|Water temperature                       |water_temp   |℃               |            |
|pH                                      |ph           |pH               |            |
|Conductivity                            |Eh           |μS/cm            |1           |
|Turbidity                               |turb         |NTU              |1           |
|Dissolved oxygen                        |             |                 |            |
|Air CO2                                 |air_CO2      |ppm              |            |
|Water CO2                               |w_CO2        |                 |            |
|Rock DNA present                        |rock_DNA     |boolean          |            |


### 1.3.2 Microbial metrics


|Metric                                  |Metric ID    |Unit             |Replicates  |
|----------------------------------------|-------------|-----------------|------------|
|Chlorophyll-A                           |CHLA         |μg/g             |3           |
|Extracelullar polymeric substances      |EPS          |μgC/g            |            |
|Enzyme 1: α-1,4-glucosidase             |e1_AG        |nmol/g/h         |3           |
|Enzyme 2: β-1,4-glucosidase             |e2_BG        |nmol/g/h         |3           |            
|Enzyme 3: leucine aminopeptidase        |e3_LAP       |nmol/g/h         |3           |            
|Enzyme 4: β-1,4-n-acetylglucosaminidase |e4_NAG       |nmol/g/h         |3           |            
|Enzyme 5: Acid (alkaline) phosphatase   |e5_AP        |nmol/g/h         |3           |            
|Bacterial-production                    |BP           |                 |            |


### 1.3.3 Biogeochemical metrics

|Metric                                  |Metric ID    |Unit             |Replicates  |
|----------------------------------------|-------------|-----------------|------------|
|Dissolved organic carbon                |DOC          |μg/l             |            |
|Respiration                             |resp         |                 |            |
|Absorbance at 254 nm	                 |Abs254       |m-1              |            |
|Absorbance at 300 nm	                 |Abs300       |m-1              |            |
|Specific UV Absorbance	                 |SUVA	       |mg C l-1 m-1     |            |
|E2:E3 (Abs 250:365 nm)	                 |E2:E3	       |unitless         |            |
|E4:E6 (Abs 465:665 nm)	                 |E4:E6	       |unitless         |            |
|Slope  Absorbance range 275-295 nm	 |S275-295     |nm-1             |            |
|Slope  Absorbance range 350-400 nm	 |S350-400     |nm-1             |            |
|Slope  Absorbance range 300-700 nm	 |S300-700     |nm-1             |            |
|Slope ratio (275-295:350-400nm)	 |SR	       |unitless         |            |
|biological index	                 |BIX	       |unitless         |            |
|fluorescence index	                 |FI	       |unitless         |            |
|humification index	                 |HIX	       |unitless         |            |
|Coble peak b	                         |coble_b      |RU               |            |
|Coble peak t	                         |coble_t      |RU               |            |
|Coble peak a                            |coble_a      |RU               |            |
|Coble peak m	                         |coble_m      |RU               |            |
|Coble peak c	                         |coble_c      |RU               |            |
|Coble peak r	                         |coble_r      |RU               |            |
|Total Suspended Solids Mineral Quartz   |TSS_1        |percent %        |            |
|Total Suspended Solids Mineral Feldspar |TSS_2        |percent %        |            |
|Total Suspended Solids Mineral Micas	 |TSS_3        |percent %        |            |
|Total Suspended Solids Mineral Calcite  |TSS_4	       |percent %        |            |
|Total Suspended Solids Mineral Clay     |TSS_5        |percent %        |            |
|Total Suspended Solids Mineral Chlorite |TSS_5a       |percent %        |            |
|Total Suspended Solids Mineral Illite   |TSS_5b       |percent %        |            |
|Total Suspended Solids Mineral Kaolinite|TSS_5c       |percent %        |            |
|Total Suspended Solids Mineral Smectite |TSS_5d       |percent %        |            |
|Bedload geochemistry 10 Major elements  |             |weight percent % |            |
|Bedload geochemistry 40 Trace elements  |             |ppm              |            |
|Ion 1:                                  |i1_          |μg/l             |            |
|Ion 2:                                  |i2_          |μg/l             |            |
|Ion 3:                                  |i3_          |μg/l             |            |
|Ion 4:                                  |i4_          |μg/l             |            |
|Water bacterial abundance               |wBA          |cell/ml          |            |
|Sediment bacterial abundance            |sBA          |cell/g           |            |
|Nutrients 1:                            |n1_          |μg/l             |            |
|Nutrients 2:                            |n2_          |μg/l             |            |
|Nutrients 3:                            |n3_          |μg/l             |            |
|Nutrients 4:                            |n4_          |μg/l             |            |
|Hydrogen stable isotope                 |             |                 |            |
|Oxygen stable isotope                   |             |                 |            |

### 1.3.5 Glaciological metrics

|metric                                |metric ID        |unit            |
|--------------------------------------|-----------------|----------------|
|ID of the glacier                     |glacier          |                |
|Name of the glacier                   |name             |                |
|GLIMS ID                              |GLIMSID          |                |
|Catchment area                        |A                |km2             |
|Glacier surface area                  |SA               |km2             |
|Glacier minimal elevation             |gl_min_el        |m               |
|Glacier maximal elevation             |gl_max_el        |m               |
|Mass balance information              |MB               |boolean         |
|Upper sampling point distance to snout|snout_dist       |km              |
|Upper to lower sampling point distance|up_dn_dist       |km              |
|Ice volume loss between upper/lower   |ΔV               |km3             |
|Debris coverage                       |DC               |1/0             |
|Waterfall before sampling point       |waterfall        |1/0             |
|Surrounding vegetation                |veg              |1/0             |
