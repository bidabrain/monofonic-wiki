# Example configuration file

This sample config file for monofonIC - MUSIC2 generates 3LPT ICs for a 512^3 particle total matter N-body simulation of a 250 h-1 Mpc box.


```
[setup]
# number of grid cells per linear dimension for calculations = particles for sc initial load
GridRes         = 512
# length of the box in Mpc/h
BoxLength       = 250
# starting redshift
zstart          = 24
# order of the LPT to be used (1,2 or 3)
LPTorder        = 3
# also do baryon ICs?
DoBaryons       = no
# do mode fixing à la Angulo&Pontzen
DoFixing        = yes
# particle load, can be 'sc' (1x), 'bcc' (2x) or 'fcc' (4x) (increases number of particles by factor!)
ParticleLoad    = sc
# perturb masses instead of displacements in two-component simulations?
PerturbedMasses = yes
# Add a possible constraint field here:
#ConstraintFieldFile = initial_conditions.h5
#ConstraintFieldName = ic_white_noise

[cosmology]
transfer        = CLASS
ztarget         = 0.0
Omega_m         = 0.3111
Omega_b         = 0.04897
Omega_L         = 0.6889
H0              = 67.66
nspec           = 0.9665
A_s             = 2.032096e-09

[random]
generator       = NGENIC
seed            = 9001

[execution]
NumThreads      = 8

[output]
format          = gadget_hdf5
filename        = ics_gadget.hdf5

# uncomment for AREPO
# format          = AREPO
# filename        = ics_arepo.hdf5

# uncomment for RAMSES
# format	  = grafic2
# filename        = ics_ramses

```