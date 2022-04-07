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

## Schematic outline of program of work

The following GENIE codes have dependencies on PYTHIA6

 - Framework/Numerical/RandomGen.h/.cxx

 - Physics/Decay/PythiaDecayer.h/.cxx

 - Physics/HELepton/EventGen/GLRESGenerator.h/.cxx

 - Physics/HELepton/EventGen/PhotonCOHGenerator.h/.cxx

 - Physics/HELepton/EventGen/PhotonRESGenerator.h/.cxx

 - Physics/Hadronization/AGCharm2019.h./.cxx:

 - Physics/Hadronization/Pythia6Hadro2019.h/.cxx:

 - Physics/Hadronization/LeptoHadronization.h/.cxx:



## Details on validation plan

## Documentation and publications

## Anticipated review points

## Dependencies with other projects