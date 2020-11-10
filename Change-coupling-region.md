## Changing the coupling region

You will need to change the coupling region if you want to add or remove ocean coupling at one or more ocean gridpoints.  This may be because:

* You want to test the sensitivity of Your Favorite Thing to atmosphere-ocean interactions in a particular region.
* You want to prescribe sea-surface temperatures to the atmosphere in a region, and therefore need to remove coupling.
* You change the prescribed sea-ice climatology, which requires changing the coupling region (more on this below).
* You want to run at a different resolution and need to generate a new coupling ancillary file.

### Background

To determine where to couple the ocean and atmosphere, MC-KPP uses two ancillary files:

1. A land-fraction ancillary file, which determines which points are ocean and which are land.  Typically, we treat all points with non-zero ocean fraction as ocean points.  This file is not discussed further here.
2. A coupling-weight ancillary file, which determines which ocean points are coupled and which are not.  Note that MC-KPP ignores the value of the coupling-weight over land points, because land points cannot be coupled.

MC-KPP returns an SST to the atmospheric model at all ocean gridpoints, _regardless of whether they are coupled_.  The value of the coupling weight determines which SST MC-KPP returns to the atmosphere:

* At gridpoints at which the coupling weight is exactly 0.0, MC-KPP returns the prescribed climatological SST, which the user provides via an ancillary file, or the SST from the initial condition, if the corresponding namelist options are enabled.
* At gridpoints at which the coupling weight is exactly 1.0, MC-KPP returns its predicted SST.
* At gridpoints at which the coupling weight is between 0.0 and 1.0, MC-KPP returns a linearly weighted combination of the predicted and climatological SST.  The value of the coupling weight determines the weight given to the predicted (coupled) SST (hence the name).

