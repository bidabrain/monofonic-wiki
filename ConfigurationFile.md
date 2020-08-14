# The configuration file
The MUSIC configuration file is organized into sections, whose names appear in square brackets and options, which are assigned a value with the equal '=' operator. Currently, the following sections exist:

| section tag  |  description |
|------|--------------|
|  [setup]  |  General setup for the simulation box and the refinement hierarchy as well as code behavior control. |
|  [cosmology]  | Cosmological parameters and the transfer function are defined here. |
|  [random]  |  The random seeds and the behavior of the random number generator.  |
|  [output]  |  The output plug-in is selected and parameters for output  |
|  [execution] | All system and execution relevant options go here. |


## The [setup] Section
General setup for the simulation box as well as code behaviour control is defined using the options available in this section. 

| key  |  description | type |
| ---------- | ------------ | ---- |
| BoxLength | The size of the full simulation box in comoving Mpc/h | real |
| zstart | The starting redshift for the simulation | real |
| LPTorder | order of the LPT truncation (1,2, or 3) | int |
| DoBaryons | Set to yes if also initial conditions for baryons shall be generated | bool |
| DoFixing | Perform mode amplitude fixing à la Angulo&Pontzen to reduce cosmic variance | bool |
| DoInverted | Invert initial potential to run a 'paired' simulation | bool |
| ParticleLoad | Initial particle pre-IC load, can be 'sc' (1x), 'bcc' (2x), 'fcc' (4x) (increases number of particles by indicated factor) or 'glass'. When baryons are enabled, only 'sc' and 'fcc' are possible. | string |
| GlassFileName | if `ParticleLoad = glass` then this specifies the glass particle file (Gadget HDF5 file) | string |
| GlassTiles | if `ParticleLoad = glass` then this specifies how many times the glass load shall be replicated per linear dimension | int |
| ConstraintFieldFile | can specify an HDF5 file from which white noise will be read | string |
| ConstraintFieldName | HDF5 dataset name of the field containing the noise | string |

## The [cosmology] section
This section controls the cosmological paramters to be used as well as the transfer function used to initialise the perturbations.

| key  |  description | type |
| ---------- | ------------ | ---- |
| transfer | Transfer function module, can be `CLASS`, `CAMB_file`, `eisenstein` or custom module (see below)  | string |
| ztarget | target redshift of the simulation, back-scaling will be performed from there to `zstart` | real |
| Omega_m | The total matter density parameter (now) | real |
| Omega_L | The cosmological constant density parameter (now) | real |
| Omega_b | The baryon density parameter (now) | real |
| H0 | The Hubble constant (now), in km/s/Mpc | real |
| sigma_8 | Normalization of the power spectrum (alternatively `A_s` can be specified. | real |
| A_s | Normalization of the power spectrum (alternatively `sigma_8` can be specified. | real |
| nspec | Power law index of the density perturbation spectrum after inflation | real |
| w_0 | dark energy EOS parameter | real |
| w_a | dark energy time-dependent EOS parameter | real |
| Neff | effective number of relativistic species | real |
| Tcmb | CMB temperature today | real | 
| YHe |Helium abundance. This is used to compute the initial gas temperature if baryons are present. (Will only be used if the simulation code supports reading temperature fields). Optional. Default value: 0.248. | real |
| gamma | Adiabatic exponent. This is used to compute the initial gas temperature if baryons are present. (Will only be used if the simulation code supports reading temperature fields). Optional. Default value: 5/3 | real |
| ZeroRadiation | This will set Omega_r to zero instead of the value inferred from Neff and Tcmb, use if simulation code does not include Omega_r. | real |


For parameter 'transfer', which controls the transfer function to be used, there are various options, with different additional parameters that need to be set. MUSIC comes with the following default plug-ins:
* `CLASS` (recommended!) - this uses a direct interface to the CLASS code so that no transfer function file needs to be supplied. It requires that CLASS was cloned as a git submodule and is compiled in (see compilation documentation).
* `eisenstein` - for the Eisenstein & Hu (..) fit for the CDM transfer function with baryon features
* `CAMB_file` - for CAMB (...) output transfer functions (tabulated). The filename of the additional option 'transfer_file=...' has to indicate the file from which the tabulated transfer function shall be read.


Additional (non-standard, and by default disabled) options:

| key  |  description | type |
| ---------- | ------------ | ---- |
| LSS_aniso_lx,ly,lz | Option to generate ICs for anisotropic simulations (works up to 2LPT), as used in [Stucker et al. 2020](https://arxiv.org/abs/2003.06427) | real |


## The [random] Section


## The [output] Section
Output in MUSIC is performed using output plug-ins. The parameters that are given in this section will be parsed by each plugin itself. Therefore the specific parameters available depend on the output plug-in chosen. However, all output-plugins are required to work in a minimal setting, when no options are given besides a filename. Then:

| key  |  description | type |
| ---------- | ------------ | ---- |
| format  | "the string identifier that selects the plug-in. Standard plug-ins are
generic, gadget, grafic2 (for RAMSES e.g.) and enzo. | string |
| filename | name and path of the file (or directory - depending on the plug-in) where the output data will be stored | string |

## The [execution] Section 
| key  |  description | type |
| ---------- | ------------ | ---- |
| NumThreads | number of threads (per task) to use | int |