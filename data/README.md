# Data

The data is not included in this repository because of its size (about 5 GB).

1. **GC-MS tissue data:** download study [MTBLS552](https://www.ebi.ac.uk/metabolights/MTBLS552) from MetaboLights. Export each sample as a CSV with retention time in seconds as the index (`rt_seconds`) and one column per integer m/z from 50 to 550. Name the files `NT_1.csv` … `NT_24.csv`, `BT_1.csv` … `BT_24.csv`, `MT_1.csv` … `MT_24.csv`, and place them in `data/raw/`.
2. **Spectral library:** download the GC-MS spectra export from [MoNA](https://mona.fiehnlab.ucdavis.edu/downloads) and save it as `data/MoNA-export-GC-MS_Spectra.msp`.

Expected layout:

```
data/
├── raw/
│   ├── BT_1.csv
│   ├── ...
│   └── NT_24.csv
└── MoNA-export-GC-MS_Spectra.msp
```
