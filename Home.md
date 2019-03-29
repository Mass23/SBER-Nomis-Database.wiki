Welcome to the SBER-Nomis-Database wiki!

# 1. Input files format

## 1.1 File specification

- File extension: .tsv
- Column separation: \t

## 1.2 Values specifications

- Patch ID: GlacierID_Location_SampleNumber
- Replicates: metric_1[unit] , metric_2[unit] , etc.
- no value: NA

e.g.

|patch_id   | metric[unit]|
|-----------|-------------|
|GL1_up_1   | 45.6        |
|GL1_up_2   | 35.6        |
|GL1_up_3   | 25.6        |
|GL1_dw_1   | 40.6        |

## 1.3 Metrics and units
This section contains a list of all the samples-specific and glacier-specific metrics with the corresponding unit and replicate number.

**Samples metrics**

|Metric                                |Metric ID    |Unit        |Replicates  |
|--------------------------------------|-------------|------------|------------|
|Date                                  | date        |            |<span style="color:grey">some*NA*        |
|Time                                  | time        |            |*NA*        |
|Longitude                             | DOC         |            |*NA*        |
|Latitude                              | DOC         |            |*NA*        |
|Water temperature                     | water_temp  |°C          |*NA*        |
|pH                                    | ph          |pH          |*NA*        |
|Conductivity                          |             |            |            |
|Turbidity                             |             |            |            |
|Chlorophyll-A                         | CHLA        |μg/g        |3           |
|Extracelullar polymeric substances    | EPS         |μgC/g       |            |
|Enzyme 1: α -glucosidase              | e1_AP       |            |            |
|Enzyme 2:                             | e2_         |            |            |            
|Enzyme 3:                             | e3_         |            |            |            
|Enzyme 4:                             | e4_         |            |            |            
|Enzyme 5:                             | e5_         |            |            |            
|                                      | BP          |            |            |
|Dissolved organic carbon              | DOC         |            |            |
|Respiration                           | RESP        |            |            |
|Mineral 1:                            |             |            |            |
|Mineral 2:                            |             |            |            |
|Mineral 3:                            |             |            |            |
|Mineral 4:                            |             |            |            |
|Mineral 5:                            |             |            |            |
|Dissolved organic carbon              | DOC         |            |            |

**Glaciers metrics**

|Metric                                |Metric ID    |Unit        |Replicates  |
|-----------------------------         |-------------|------------|------------|