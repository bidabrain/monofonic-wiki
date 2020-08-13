# The configuration file
The MUSIC configuration file is organized into sections, whose names appear in square brackets and options, which are assigned a value with the equal '=' operator. Currently, the following sections exist:

| section tag  |  description |
|------|--------------|
|  [setup]  |  General setup for the simulation box and the refinement hierarchy as well as code behavior control. |
|  [cosmology]  | Cosmological parameters and the transfer function are defined here. |
|  [random]  |  The random seeds and the behavior of the random number generator.  |
|  [output]  |  The ouput plug-in is selected and parameters for output  |
|  [poisson]  |  Behavior of the multi-grid Poisson solver is controlled  |


## The [setup] Section
General setup for the simulation box and the refinement hierarchy as well as code behavior control is defined using the options available in this section. There is support for various region specifications via plug-ins that can be selected via the region parameter. Currently, MUSIC implements two region generator plugins that will be described below. 

| key  |  description | type |
| ---------- | ------------ | ---- |
| boxlength | The size of the full simulation box in comoving Mpc/h | real |
| zstart | The starting redshift for the simulation | real |
| region | The method used to generate the refinement hierarchy. Currently the methods box and ellipsoid are supported. If this parameter is not specified, it defaults to box. | string |
| levelmin | The level of the coarse grid which covers the full simulation box. The number specified is the 2-log of the number of grid cells per dimension, e.g. a level of 7 corresponds to 27=128 cells/dimension. | int |
| levelmax | The maximum refinement level in the simulation. This value has to be larger or equal to levelmin. This sets the effective resolution in the refinement region to 2levelmax cells/dimension | int |
| levelmin_TF | The level of the coarse grid when the density grid is computed (the convolution with the transfer function is performed). This can be set to a number larger than levelmin, the density field will be averaged down after the convolution has been performed and the Poisson solver is invoked. Essentially, this improves the accuracy of the coarser density modes when a low resolution in the coarsest level is desired in the final simulation. | int |
| force_equal_extent | Forces the refinement region to be a cube with edge length equal to the largest length determined from the region parameters. | bool |
| padding | Number of grid cells in intermediate levels (when using levelmax>levelmin+1) surrounding the nested grids. The extent of an intermediate level is N/2+2*padding if N is the number of cells in the next finer level. | int |
| overlap | Number of extra padding cells for subgrids when computing the transfer function convolutions. These are discarded when computing the displacements but greatly reduce errors due to boundary effects	int
| blocking_factor | This parameter can be used to require the dimensions of initial grids to be multiples of blocking_factor. Not used if parameter is not present. This is mainly necessary to optimize for block based AMR. | int |
| align_top | Require subgrids to be always aligned with the coarsest grid? This is necessary for some codes (ENZO) but not for others (Gadget). | bool |
| periodic_TF | This controls whether the transfer function kernel is periodic or not. The convolution is always periodic. Should be set to yes. | bool |
| baryons | Set to yes if also initial conditions for baryons shall be generated | bool |
| use_2LPT | Set to yes if 2nd order Lagrangian perturbation theory shall be used to compute particle displacements and velocities | bool |
| use_LLA | Set to yes if the baryonic density field shall be computed using a second order expansion of the local Lagrangian approximation (LLA). See Section 5.3 in Hahn & Abel (2011). | bool |


### Region 'box' (default)
The default region generator is the cuboid ‘box’ region, specified by giving the coordinates of the bounding box of the high-resolution region.

| key  |  description | type |
| ---------- | ------------ | ---- |
| ref_offset | Offset of the refinement region. Given as three comma-separated real values in units of the box length, e.g. '0.3, 0.4, 0.14'. You can only specify ref_offset or ref_center, not both. | 3*real |
| ref_center | Center of the refinement region. Given as three comma-separated real values in units of the box length, e.g. '0.3, 0.4, 0.14'. You can only specify ref_offset or ref_center, not both. | 3*real |
| ref_extent | Extent of the refinement region. Given as three comma-separated real values in units of the box length, e.g. '0.3, 0.4, 0.14'. You can only specify ref_extent or ref_dims, not both. | 3*real |
| ref_dims | Instead of ref_extent, also the resolution of the high resolution region in grid cells can be specified directly. You can only specify ref_extent or ref_dims, not both. | 3*int |


### Region 'ellipsoid' (recommended)

Instead of the default cuboid regions, a set of points can be specified that define the high-resolution region. When using ‘ellipsoid’, a minimum volume bounding ellipsoid will be fit to these points. For particle codes, only high-resolution particles in this region will be written out, for grid codes, masks will be written out that reflect the shape of the ellipsoid.

| key  |  description | type |
| ---------- | ------------ | ---- |
| region_point_file | ASCII file containing point coordinates of the particles in the Lagrangian patch of the region of interest. These need to be given in box coordinates, i.e. [0..1], one point per line. | 3*real |
| region_point_shift | [optional] If the simulation from which the coordinates in region_point_file have been determined was already a zoom simulation, the coordinates in the IC file need to be shifted back to their original position (the zoom region had been centered). Specify here the shift that was applied in the centering of the zoom region, as has been output by MUSIC in the line, e.g. " - Domain will be shifted by (-12, -12, -12) ". If you specify the shift, also the levelmin of that simulation needs to be specified as below: | 3*int |
| region_point_levelmin	| [optional, but req. if region_point_shift is specified] The levelmin of the zoom-in simulation that has been run to determine the points that determine the region. | 3*real |

## The [cosmology] section
This section controls the cosmological paramters to be used as well as the transfer function used to initialise the perturbations.

| key  |  description | type |
| ---------- | ------------ | ---- |
| Omega_m | The total matter density parameter (now) | real |
| Omega_L | The cosmological constant density parameter (now) | real |
| Omega_b | The baryon density parameter (now) | real |
| H0 | The Hubble constant (now), in km/s/Mpc | real |
| sigma_8 | Normalization of the power spectrum | real |
| nspec | Power law index of the density perturbation spectrum after inflation | real |
| transfer | Name of the transfer function plug-in to be used.  | string |
| YHe |Helium abundance. This is used to compute the initial gas temperature if baryons are present. (Will only be used if the simulation code supports reading temperature fields). Optional. Default value: 0.248. | real |
| gamma | Adiabatic exponent. This is used to compute the initial gas temperature if baryons are present. (Will only be used if the simulation code supports reading temperature fields). Optional. Default value: 5/3 | real |


For parameter 'transfer', which controls the transfer function to be used, there are various options, with different additional parameters that need to be set. MUSIC comes with the following default plug-ins:
* 'BBKS' - for the Bardeen... fit to the transfer function without baryon features.
* 'eisenstein' - for the Eisenstein & Hu (..) fit for the CDM transfer function with baryon features
* 'CAMB' - for CAMB (...) output transfer functions (tabulated). The filename of the additional option 'transfer_file=...' has to indicate the file from which the tabulated transfer function shall be read.


## The [random] Section
In this section, the random seeds for the various levels should be given in the form 'seed[level] = seedval', i.e. e.g.
```
seed[7]=152521
seed[8]=532211
```
In this example, the random values generated for level 7 (i.e. a grid with 128^3 cells) are used as constraints for the next finer values, i.e. the large scale modes are determined by it. This is always true, for the lowest seed given. It is also possible to provide only a seed for level 8, in which case the random values will be averaged down outside the refinement region. Note that in the current implementation, seed values are intimately tied to the level, i.e. the same seed number given for two levels does not generate the same phases. The seed for the lowest level specified (which does not have to coincide with levelmin) determines the phases. Higher level seeds are just used to refine the noise. **Thus, if you want to keep phases identical between simulations, do not change any of the seeds for any of the levels that the two simulations have in common!!!**


### How does the parallel random number generator work?
The implementation of the parallel random number generator is as follows: In order to be able to draw reproducible random numbers without the need to always draw all numbers at the highest resolution, the grids are broken down into subcubes with independent random seeds. These seeds are computed from the level seed and the position of the subcube and are thus unique. Only random numbers for those subcubes which intersect regions of interest need to be drawn those effectively allowing for efficient and parallelizable random number generation on large grids. The size of the subcubes can be chosen via the parameter cubesize, not that changing cubesize for two simulations with the same seeds specified leads to different random numbers.
Random numbers from file
Instead of a seed number (integer), also a string can be given which gives the path and location of a file containing the white noise for the level. The file needs to contain 2^(3*level) numbers and should be in GRAFIC format, i.e. a FORTRAN unformatted file written by the following FORTRAN in the GRAFIC2 source code file ic4.f:
```
print*,'Writing random numbers used in ic4 to ',filename
open(11,file=filename,form='unformatted')
rewind 11
write(11) np1,np2,np3,iseed
do i3=1,np3
write(11) ((f(i1,i2,i3),i1=1,np1),i2=1,np2)
end do
close(11)
```
where np1, np2, np3 have to be equal to 2level and iseed is an integer containing the seed (not used further), f is an array of double or single precision real numbers with the random values. NOTE THAT FOR HISTORICAL REASONS, THERE IS A FACTOR OF -1 CURRENTLY WITH WHICH GRAFIC2 NOISE HAS TO BE MULTIPLIED IN ORDER TO GET COMPATIBLE ICS. This can be achieved inside MUSIC by specifying grafic_sign=yes in section [random].

## The [output] Section
Output in MUSIC is performed using output plug-ins. The parameters that are given in this section will be parsed by each plugin itself. Therefore the specific parameters available depend on the output plug-in chosen. However, all output-plugins are required to work in a minimal setting, when no options are given besides a filename. Then:

| key  |  description | type |
| ---------- | ------------ | ---- |
| format  | "the string identifier that selects the plug-in. Standard plug-ins are
generic, gadget, grafic2 (for RAMSES e.g.) and enzo. | string |
| filename | name and path of the file (or directory - depending on the plug-in) where the output data will be stored | string |