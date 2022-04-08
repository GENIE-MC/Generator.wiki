## Developer team

Komninos-John Plows

## Target GENIE product releases

v3.4.0?

## Scope of project

Develop a complete simulation of long-lived Heavy Neutral Leptons (HNL) in GENIE.

## Deliverables

1. Codes for calculating HNL fluxes, based on a standardised output for neutrino beamline simulations (dk2nu)
2. Codes for simulating the propagation and decay of HNL to configurable final states
3. A specialised HNL event generation app with hooks for detector geometry and flux descriptions
   1. User-input flux description
   2. User-input ROOT geometry (other formates? gdml, for instance?) 
4. A new section for the Non-Neutrino Event Generation Modes of the GENIE Physics and User Manual


## Milestones

1. Implementation and validation of HNL flux generation routines
2. Validation of ROOT geometry routines with custom transformation between "beam" and "detector" frames
3. 


## Requirements
1. HNL generation package should be standalone - just enable it in `configure` and go.
2. As much physics input as possible should be accessible through user config
3. Accordingly, the code/logs should be transparent enough for user to understand exactly how their physics input impacts the simulation output.

## Schematic outline of program of work
1. Framework consolidation - pass as many physics variables (such as HNL parameter space & Dirac vs Majorana nature) to user, allow user-input detector geometry, user input fluxes
2. POT counting: maps N(HNL events to channel) |--> N'(exp. POT delivered)
3. Flux generation - implementation of dk2nu ==> flux (should this be separate app?)
4. HNL polarisation effects
5. Majorana HNL implementation
...
6. Heavy HNL - this is going to need a custom flux calculation for heavy particles such as Ds that can decay into HNL with M > m_K+. These are important for probing channels that contain tau in final state



## Details on validation plan
1. Test POT map with wide selection of couplings / ROOT geometry files / volumes 
   1. Ensure output matches analytical calculation for "particle-gun"-like HNL (user-input energy + momentum direction)
   2. Ensure match for specific flux inputs (i.e. sampled energy + momentum)
2. Flux prediction should be understood / (match literature if using same dk2nu flux files?) - do we want to ask theorists for input? 
3. Validate HNL decay rates match literature, & that polarisation effects are taken into account correctly
4. Make sure HNL final state kinematics are sensible for different channels


## Documentation and publications

 - Contribution to the GENIE User and Physics manual
 -

## Anticipated review points


## Dependencies with other projects

N/A

## References

Code repository:
https://github.com/kjplows/Generator

Documents from first review:
https://genie-docdb.pp.rl.ac.uk/cgi-bin/private/ShowDocument?docid=295

Description of HNL decay channels & rates:
https://arxiv.org/abs/2007.03701

Description of HNL fluxes & production branching ratios:
https://arxiv.org/abs/1905.00284

Other relevant documents:
- HNL search at T2K, https://arxiv.org/abs/1902.07598
- HNL polarisation effects, https://arxiv.org/abs/1805.06419
