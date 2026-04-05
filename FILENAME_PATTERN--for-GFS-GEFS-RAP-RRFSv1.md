## GFS
```
export IC_EXTRN_MDL_FILENAME_PATTERN="gfs.@Y@m@d/@H/gfs.t@Hz.pgrb2.0p25.f^HHH^"
export IC_EXTRN_MDL_FILENAME_PATTERN_B="gfs.@Y@m@d/@H/gfs.t@Hz.pgrb2b.0p25.f^HHH^"
```
## GEFS
```
export IC_EXTRN_MDL_NAME_PATTERN="gefs.@Y@m@d/@H/atmos/pgrb2ap5/gep#gmem#.t@Hz.pgrb2a.0p50.f^HHH^"
export IC_EXTRN_MDL_NAME_PATTERN_B="gefs.@Y@m@d/@H/atmos/pgrb2bp5/gep#gmem#.t@Hz.pgrb2b.0p50.f^HHH^"
```
## RAP
```
export IC_EXTRN_MDL_FILENAME_PATTERN="rap.@Y@m@d/rap.t@Hz.wrfnatf^HH^.grib2"
# export IC_EXTRN_MDL_FILENAME_PATTERN_B=""  # or remove PATTERN_B
```
## RRFS
```
export IC_EXTRN_MDL_FILENAME_PATTERN="rrfs.@Y@m@d/@H/rrfs.t@Hz.natlev.3km.f^HHH^.na.grib2"
# export IC_EXTRN_MDL_FILENAME_PATTERN_B=""  # or remove PATTERN_B
```
#### RRFS RETRO_PERIOD="2025111900-2025111900" and change `IC_EXTRN_MDL_BASEDIR` to Nov2025