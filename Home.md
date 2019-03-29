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
|-----------------------------         |-------------|------------|------------|
|Chlorophyll-A                         | CHLA        |μg/g        |3           |
|Extracelullar polymeric substances    | EPS         |μgC/g       |            |
|Enzyme 1: α -glucosidase              | AP          |            |            |
|Enzyme 2:               | EEA2        |             |            |            |
|Enzyme 3:               | EEA3        |             |            |            |
|Enzyme 4:               | EEA4        |             |            |            |
|Enzyme 5:               | DOC         |             |            |            |
|Dissolved organic carbon              | BP          |            |            |
|Dissolved organic carbon              | DOC         |            |            |
|Dissolved organic carbon              | RESP        |            |            |
|Mineral 1:                            |             |            |            |
|Mineral 2:                            |             |            |            |
|Mineral 3:                            |             |            |            |
|Mineral 4:                            |             |            |            |
|Mineral 5:                            |             |            |            |
|Dissolved organic carbon              | DOC         |            |            |

**Glaciers metrics**

|Metric                                |Metric ID    |Unit        |Replicates  |
|-----------------------------         |-------------|------------|------------|