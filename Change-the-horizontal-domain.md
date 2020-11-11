## Changing the horizontal domain

You will need to add a new horizontal MC-KPP horizontal domain if you want to:

* Reduce or enlarge the horizontal domain over which the model runs, keeping the horizontal resolution the same.
* Run at a new horizontal resolution

Note that you do not necessarily need to change the horizontal domain if you are [[ changing the coupling region | change-coupling-region ]], because MC-KPP can run over a domain that is larger than the domain over which it is coupled to the atmosphere.  Changing the horizontal domain can be cumbersome, so it is not recommended unless you need to do it.

Until MC-KPP supports MPI-based parallelism, we cannot support near-global coupling at resolutions beyond N216 due to HPC memory limitations.  Thus, for resolutions beyond N216, reducing the MC-KPP horizontal domain to the minimum required for the desired coupling region is an effective way to reduce memory requirements and ensure the model can run efficiently.

### Changing the MC-KPP `parameter.inc` file

The MC-KPP horizontal domain is defined at compile time.  Thus, modifying it requires modifying the source code, particularly the `parameter.inc` file.  You will need to:

* Check out the MC-KPP source code from puma (see [[ documentation | https://puma.nerc.ac.uk/trac/KPP_ocean/wiki/CompileFromSvn ]]).  Checking out the code from GitHub will not work unless your Rose suite can pull the MC-KPP source code from GitHub or from your local working copy.
* Copy one of the existing `parameter.inc.*` files to a new file that describes your domain.  The typical pattern is `parameter.inc.[resolution]_[domain]`, for example `parameter.inc.n512e_tropics`.
* Edit this new file to modify the following parameters:
  * `NX` is the number of gridpoints in the MC-KPP domain in the x direction
  * `NY` is the number of gridpoints in the MC-KPP domain in the y direction
  * `NX_GLOBE` is the number of gridpoints globally in the x direction (i.e., the MetUM global longitude grid)
  * `NY_GLOBE` is the number of gridpoints globally in the y direction (i.e., the MetUM global latitude grid)
* Add your new file to the repository with `svn add [file]` and commit your changes to the puma repository.

### Modifying the MetUM-GOML Rose suite

The [[ standard MetUM-GOML Rose suites | Standard-MetUM-GOML-rose-suites ]]