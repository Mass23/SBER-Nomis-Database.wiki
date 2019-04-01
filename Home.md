Welcome to the SBER-Nomis-Database wiki!

# 1. Input files format

## 1.1 File specification

- File extension: .tsv
- Column separation: \t

## 1.2 Values specifications

- Glacier: glacier unique identifier
- Location: UP or DN
- Patch: 1,2 or 3

|Glacier    |Location     |Patch        | metric[unit]|
|-----------|-------------|-------------|-------------|
|GL1        |UP           |1            |45.6         |
|GL1        |UP           |2            |35.6         |
|GL1        |UP           |3            |25.6         |
|GL1        |DN           |1            |40.6         |

## 1.3 Metrics and units
This section contains a list of all the samples-specific and glacier-specific metrics with the corresponding unit and replicate number.

**Samples metrics**

|Metric                                  |Metric ID    |Unit        |Replicates  |
|----------------------------------------|-------------|------------|------------|
|Date                                    |date         |            |*NA*        |
|Time                                    |time         |            |*NA*        |
|Longitude                               |long         |            |*NA*        |
|Latitude                                |lat          |            |*NA*        |
|Water temperature                       |water_temp   |°C          |*NA*        |
|pH                                      |ph           |pH          |*NA*        |
|Conductivity                            |cond         |μS/cm       |1           |
|Turbidity                               |turb         |NTU         |1           |
|Chlorophyll-A                           |CHLA         |μg/g        |3           |
|Extracelullar polymeric substances      |EPS          |μgC/g       |            |
|Enzyme 1: α-1,4-glucosidase             |e1_AG        |nmol/g/h    |3           |
|Enzyme 2: β-1,4-glucosidase             |e2_BG        |nmol/g/h    |3           |            
|Enzyme 3: leucine aminopeptidase        |e3_LAP       |nmol/g/h    |3           |            
|Enzyme 4: β-1,4-n-acetylglucosaminidase |e4_NAG       |nmol/g/h    |3           |            
|Enzyme 5: Acid (alkaline) phosphatase   |e5_AP        |nmol/g/h    |3           |            
|Bacterial-productivity                  |BP           |            |            |
|Dissolved organic carbon                |DOC          |μg/l        |            |
|Respiration                             |resp         |            |            |
|Mineral 1:                              |             |            |            |
|Mineral 2:                              |             |            |            |
|Mineral 3:                              |             |            |            |
|Mineral 4:                              |             |            |            |
|Mineral 5:                              |             |            |            |
|Ion 1:                                  |i1_          |μg/l        |            |
|Ion 2:                                  |i2_          |μg/l        |            |
|Ion 3:                                  |i3_          |μg/l        |            |
|Ion 4:                                  |i4_          |μg/l        |            |
|Water bacterial abundance               |wBA          |            |            |
|Nutrients 1:                            |n1_          |μg/l        |            |
|Nutrients 2:                            |n2_          |μg/l        |            |
|Nutrients 3:                            |n3_          |μg/l        |            |
|Nutrients 4:                            |n4_          |μg/l        |            |

**Glaciers metrics**

|Metric                                |Metric ID    |Unit        |
|--------------------------------------|-------------|------------|
|ID of the glacier                     |GlacierID    |*NA*        |
|ID of the glacier                     |GlacierID    |*NA*        |
|ID of the glacier                     |GlacierID    |*NA*        |
|ID of the glacier                     |GlacierID    |*NA*        |
|ID of the glacier                     |GlacierID    |*NA*        |
|ID of the glacier                     |GlacierID    |*NA*        |