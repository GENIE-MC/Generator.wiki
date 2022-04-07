## Developer team

Costas Andreopoulos, Alfonso Garcia

## Target GENIE product releases

v3.4.0

## Scope of project

In GENIE v3.0.0 GENIE was interfaced to PYTHIA8 within AGKY only. This required a major refactoring of _hadronization_ and _decayer_ interfaces, to eliminate from there all PYTHIA6 specific classes (eg. TMCParticle). It was demonstrated that physics predictions using PYTHIA6 remained the same before/after the refactoring. It was also demonstrated that PYTHIA6 can be swapped with PYTHIA8 and predictions remain identical in a broad range of tests. The relevant PR is [here](https://github.com/GENIE-MC/Generator/pull/72).

The scope of this project is to interface GENIE with PYTHIA8, as a replacement to PYTHIA6, in all other locations in the code beyond the AGKY model.

## Deliverables

1.
2.
3.


## Milestones

1.
2.
3.

## Requirements

 - All GENIE codes relying on PYTHIA6 should be maintained, as the PYTHIA6 dependency and support will not be dropped till GENIE v4.0.0
 - GENIE codes relying on PYTHIA6 should get a PYTHIA8 equivalent.
 - GENIE codes relying on PYTHIA6 should not give compilation issues, if a user opt to use PYTHIA8 and doesn't provide PYTHIA6. This implies that all PYTHIA6-specific codes are placed within an an #ifdef \_\_GENIE_PYTHIA6_ENABLED\_\_ #endif block. Similarly for codes that rely on PYTHIA8.
 - It should be possible for a user to build GENIE enabling any of a) only PYTHIA6, b) only PYTHIA8, or c) both PYTHIA6 and PYTHIA8.
 - The use of PYTHIA6 or PYTHIA8 should be decided at the level of XML configuration.
 - Configurations that rely on PYTHIA8 on a built with only PYTHIA6 enabled, should lead to an informative error message on dependencies and should exit graciously. Similarly, for configurations that rely on PYTHIA6 on a built with only PYTHIA8 enabled.
 - Interchangeable codes that interface GENIE to either PYTHIA6 or PYTHIA8, must initialise PYTHIA with identical physics settings. Using equivalent PYTHIA6 and PYTHIA8 configurations, GENIE should generate identical (or nearly identical) predictions. Any visible difference will be considered as a showstopper, and its origin will have to be understood before further PYTHIA8 deployment.

## Schematic outline of program of work

The following GENIE codes have dependencies on PYTHIA6

 - Framework/Numerical/RandomGen.h/.cxx

 - Physics/Hadronization/Pythia6Hadro2019.h/.cxx: 
   **Ignore**. This was handled in the previous refactoring and PYTHIA8 ready, There is an equivalent Pythia8Hadro2019, and PYTHIA6-specific calls in this class are within an #ifdef \_\_GENIE_PYTHIA6_ENABLED\_\_ #endif block

 - Physics/Decay/PythiaDecayer.h/.cxx

 - Physics/HELepton/EventGen/GLRESGenerator.h/.cxx

 - Physics/HELepton/EventGen/PhotonCOHGenerator.h/.cxx

 - Physics/HELepton/EventGen/PhotonRESGenerator.h/.cxx

 - Physics/Hadronization/AGCharm2019.h./.cxx:

 - Physics/Hadronization/LeptoHadronization.h/.cxx:



## Details on validation plan

## Documentation and publications

N/A

## Anticipated review points

 - Initial review of deliverables, requirements and plan for code restructing
 - Code review and validation, after completion of restructuring of core ME simulation. 
 - Code review and validation, after completion of restructuring of HEDIS extension (if done on a different timescale). 

## Dependencies with other projects

N/A