## Changing the horizontal domain

You will need to add a new horizontal MC-KPP horizontal domain if you want to:

* Reduce or enlarge the horizontal domain over which the model runs, keeping the horizontal resolution the same.
* Run at a new horizontal resolution

Note that you do not necessarily need to change the horizontal domain if you are [[ changing the coupling region | change-coupling-region ]], because MC-KPP can run over a domain that is larger than the domain over which it is coupled to the atmosphere.  Changing the horizontal domain can be cumbersome, so it is not recommended unless you need to do it.

Until MC-KPP supports MPI-based parallelism, we cannot support near-global coupling at resolutions beyond N216 due to HPC memory limitations.  Thus, for resolutions beyond N216, reducing the MC-KPP horizontal domain to the minimum required for the desired coupling region is an effective way to reduce memory requirements and ensure the model can run efficiently.

