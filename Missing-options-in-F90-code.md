Missing MC-KPP namelist options in the F90 branch of the code

### Essential

* _Options_: ``L_DIST_RUNOFF``  
_Description_: Enables distribution of river runoff to coupled gridpoints. River runoff passed from the atmosphere is accumulated over the coupled domain, then returned to all coupled ocean gridpoints equally as an increment to the freshwater flux.
_Status_: Essential for global simulations to minimise drift in ocean salinity

### Likely to be useful

* _Options_: ``L_EKMAN_PUMP``, ``max_ekman_depth``, ``max_ekadv_depth``   
_Description_: Enables vertical Ekman advection (pumping) by the curl of the surface wind stress. Advection can be tuned by adjusting max_ekman_depth and max_ekadv_depth in NAME_PARAS.   
_Status_: Likely to be useful for modelling of tropical cyclones, for which Ekman pumping is a key component of the cyclone-related ocean cooling.

* _Options_: ``L_SLAB``, ``slab_depth``  
_Description_: Run as a slab ocean (single layer)
_Status_: Likely to be useful to anyone who does not need a vertically resolved ocean (e.g., aquaplanet simulations).

### Unlikely to be useful

* _Options_: ``L_FCORR_NSOL``, ``L_FCORR_NSOL_FILE``, ``fcorr_nsol_file``, ``fcorr_nsol_coeff``  
_Description_: Relax the model SST toward the target SST climatology (specified by sstin_file in NAME_COUPLE) by adjusting the non-solar heat flux into the ocean, using a relaxation coefficient specified either as a global constant through a namelist option (fcorr_nsol_coeff below) or as a spatially varying field using a netCDF file (fcorr_nsol_file). Implemented for DCPP simulations.  
_Status_: Unlikely to be useful beyond the already-completed DCPP simulations referenced above.
