## Generating new heat and salt corrections

Typically, you need to generate new heat and salt corrections for MetUM-GOML because you want to do one of two things:  
1. Change the ocean mean state to which MetUM-GOML is constrained.  For instance, you want to constrain MetUM-GOML:
  * to the ocean mean state of a coupled model with a fully dynamic ocean, such as MetUM-GC3, either globally or regionally (i.e., a hybrid of an observed climatology in some parts of the ocean and a model climatology elsewhere)
  * to the ocean mean state of a different observed climatology (different dataset or different time period)
  * to some combination of an ocean climatology and inter-annual variability, for instance adding a repeating ENSO cycle, or simulating a particular year or sequence of years.
2. Change something about the MetUM atmospheric model (resolution, physics, aerosol or greenhouse gas concentrations) and limit the effect of that change on the ocean mean state, by "recalibrating" the heat and salt corrections for your new atmospheric configuration.  Note that you *should not* compute new heat and salt corrections if you want to see the full effect of your change on the MetUM-GOML mean state.  Computing new corrections essentially means that the model will maintain the given ocean climatology as best it can, reducing the effect of your changes on the mean state.  For instance, if you increase CO2 and then recompute your corrections, the new corrections will cool the ocean to balance your CO2 increase.  Limiting changes to the mean state does not necessarily limit changes to variability, however, due to the correction method.

To generate new corrections, follow this workflow:

### 1. Prepare your ocean climatologies
MC-KPP requires that the ocean temperature and salinity climatologies be on the same horizontal and vertical grid as MC-KPP.  The climatologies can be regional or global, but if they are regional then the region must be at least as large as the MC-KPP coupling domain.  Nearest-neighbour interpolation in the horizontal and linear interpolation in the vertical are normally sufficient.  

For vertical interpolation, ``kpp_utils`` contains a function ``interpolate_to_kppvgrid`` that will read the MC-KPP vertical grid ancillary file and linearly interpolate your temperature or salinity field to vertical grid.  The function requires temperature and salinity data in the form of an iris cube.

Typically, we use ocean climatologies that are either monthly means or temporally smoothed daily values (e.g., 31-day running means).  High-frequency variability in the ocean climatology can lead to high-frequency variability in the heat and salt corrections, which can make the corrections less effective.  If you use monthly means, then you can either interpolate these to daily values yourself, or provide the monthly means to KPP and enable the relevant options to interpolate in time (see below).  In either case, you *must* first adjust the monthly values so that the interpolation to daily values preserves the original monthly mean.  This is sometimes called the "AMIP correction"; see Taylor et al. (2000).

(``l_interp_ocnt`` and ``l_interp


