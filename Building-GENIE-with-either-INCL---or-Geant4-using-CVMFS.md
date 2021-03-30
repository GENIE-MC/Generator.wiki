If you can access CVMFS you should be able to get a full stack (genie w/ incl++, and all its dependencies) via:

Currently one can only build GENIE with either INCL++ or Geant4 (i.e. G4Bertini) enabled due to potential conflicts.  INC++ requires a modified version of the INCL++ code. 
Possible approach: 
From a fresh terminal session (i.e. no previous ups setups)
```
source /cvmfs/fermilab.opensciencegrid.org/products/genie/bootstrap_genie_ups.sh
```

# Set up INCL or GEANT4: 
```
setup genie v3_00_integrate_inclxx -q e17:prof
setup genie v3_00_integrate_geant4 -q e17:prof
```

These will setup all the necessary dependencies
```
$ ups_depend genie v3_00_integrate_inclxx -q e17:prof
genie v3_00_integrate_inclxx -q e17:prof
|__gcc v7_3_0
|__root v6_12_06a -q e17:prof
|  |__clhep v2_3_4_6 -q e17:prof
|  |__fftw v3_3_6_pl2 -q prof
|  |__gsl v2_4 -q prof
|  |__pythia v6_4_28k -q gcc730:prof
|  |__postgresql v9_6_6a -q p2714b
|  |  |__python v2_7_14b
|  |     |__sqlite v3_20_01_00
|  |__mysql_client v5_5_58a -q e17
|  |__libxml2 v2_9_5 -q prof
|  |__xrootd v4_8_0b -q e17:prof
|  |__tbb v2018_2a -q e17:prof
|__lhapdf v5_9_1k -q e17:prof
|  |__pdfsets v5_9_1b
|__log4cpp v1_1_3a -q e17:prof
|__boost v1_66_0a -q e17:prof
$ ups_depend genie v3_00_integrate_inclxx -q e17:prof
genie v3_00_integrate_inclxx -q e17:prof
|__gcc v7_3_0
|__root v6_12_06a -q e17:prof
|  |__clhep v2_3_4_6 -q e17:prof
|  |__fftw v3_3_6_pl2 -q prof
|  |__gsl v2_4 -q prof
|  |__pythia v6_4_28k -q gcc730:prof
|  |__postgresql v9_6_6a -q p2714b
|  |  |__python v2_7_14b
|  |     |__sqlite v3_20_01_00
|  |__mysql_client v5_5_58a -q e17
|  |__libxml2 v2_9_5 -q prof
|  |__xrootd v4_8_0b -q e17:prof
|  |__tbb v2018_2a -q e17:prof
|__lhapdf v5_9_1k -q e17:prof
|  |__pdfsets v5_9_1b
|__log4cpp v1_1_3a -q e17:prof
|__boost v1_66_0a -q e17:prof