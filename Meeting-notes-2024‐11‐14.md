# Prerequisites

FreeSurfer recon-all


## First Gear Inputs

* FreeSurfer (optional)

* T1w

* T2w

* CHARM args


## SimNIBS 3.2.6

- Uses CAT12 (Matlab) - requires Flywheel to design containers as well as gear

Better segmentation for ECT



## SimNIBS compatibility

Not backwards compatible, need to use either 3 or 4. 



## Separate ECT and TMS gears

SimNIBS 3.2.6 for ECT

SimNIBS 4 (all Python) for TMS



## TMS charm gear (SimNIBS 4)

Outputs:

* gear mesh

* transforms? Other stuff to save as zip


## TMS Solver gear (SimNIBS 4)

Inputs: Mesh (from charm gear)

Needs separate inputs as well as charm output.



## ECT gear (SimNIBS 3.2.6)

* T1w

* T2w

* CHARM args

Can do charm and solver step in one gear. Segmentation done internally via SPM

Can possibly use Matlab runtime - avoids needing full Matlab + license

Zhi will check if Matlab runtime can be used for 


Use SimNIBS example data - T1w + T2w for Flywheel


