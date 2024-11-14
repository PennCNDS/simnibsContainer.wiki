# Prerequisites

T1w, T2w NIFTI images - already produced on Flywheel after upload.

Optional: FreeSurfer recon-all


## First Gear Inputs

* FreeSurfer (optional)

* T1w

* T2w

* CHARM args


## SimNIBS compatibility

Not backwards compatible, need to use either 3 or 4. Cannot mix workflows.


## Separate ECT and TMS gears

SimNIBS 3.2.6 for ECT. Uses CAT12 (Matlab) - requires Flywheel to design containers as well as gear

SimNIBS 4 (all Python) for TMS



## TMS gear (SimNIBS 4)

Called twice

Inputs for first call: T1w, T2w, config options

Outputs: gear mesh, transforms? Other stuff to save as zip

Second call: Mesh, other config options, other parameters



## ECT gear (SimNIBS 3.2.6)

Inputs: T1w, T2w, config file

Can do charm and solver step in one gear. Segmentation done internally via SPM

Can possibly use Matlab runtime - avoids needing full Matlab + license

Zhi will check if Matlab runtime can be used for 


## Example data for flywheel

Use SimNIBS example data - T1w + T2w


