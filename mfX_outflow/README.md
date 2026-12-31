# MF3 Outflow Sensitivity Study

These input files are for running a sensitivity study on
"defacto"-type outflow (e.g., *Welling and Liemohn 2014*).
It uses the N-fluid approach:  The inner boundary conditions and upstream
solar conditions are varied to investigate the sensitivity to
these factors of outflow fluence and magnetospheric composition.

There are 2 sets of input files in total:

- A basic single fluid run with BATS-R-US and the Ridley_serial ionosphere solver. 
  Suffix of sf. 
- A multifluid simulation with BATS-R-US and Ridley designed for 3 fluid run. 

Each run comes in two stages: a steady state portion which starts the run with 
the specified initial conditions and the time-accurate portion, which is the 
main section of the run.

There is also a module file 'MultiIonoSWHO.f90' that needs to be implemented 
in the installation phase to run in a three-fluid configuration.

## Multi-Ion Approaches

This directory comes with files to handle different multifluid configurations.
Note that each requires updating IMF files to include `#NAMEVAR` columns
to include the extra fluids. For example, the five-fluid runs will require
the following `#VAR` definition with additional low-density values 
(typically 0.01/cc) for each non-solar wind population:

```
#VAR
bx by bz ux uy uz n rho HpPsRho HpRho OpRho HeRho t
```

...whereas for 3 fluid it would be,

```
#VAR
bx by bz ux uy uz n rho HpRho OpRho t
```

#### 3-Fluid (`ModEquationMultiSwIonoHO.f90`)
MF3 uses $H^{+}_{sw}$, $H^{+}_{iono}$, and $O^{+}_{iono}$. By separating out
the solar and polar hydrogen species, it is possible track the source of 
this species (upstream solar wind or ionospheric outflow).

#### 3-Fluid (`ModEquationFiveIonFluidPe.f90`)
Similar to MF3, MF5 uses $H^{+}_{sw}$, $H^{+}_{iono}$, and $O^{+}_{iono}$. 
However, it also includes two He species: $He^{+}_{ps}$ (referred to as 
`HpPs` in the equation module) and $He$. This allows for separation of 
polar wind outflow and recirculating plasmasphere populations through helium
ions.

## Code Configuration

Pre-installation, copy or soft-link the requisite Equation file if multi-ion
is being used. From within the SWMF install directory...

```
cp [location of this repository]/ModEquationFiveIonFluidPe.f90 GM/BATS-R-US/srcEquation/
```

Then, install as usual:

```
./Config.pl -install= -compiler=[your compiler]
./Config.pl -v=GM/BATSRUS,IE/Ridley_serial
./Config.pl -o=IE:g=181,361
./Config.pl -o=GM:e=[MHD or equation module from this repo]
make SWMF PIDL
```

For example, to run the five fluid on a machine using Gfortran:
```
cp ~/swmf_runfiles/mfX_outflow/ModEquationFiveIonFluidPe.f90 GM/BATS-R-US/ srcEquation/
./Config.pl -install= -compiler=gfortran
./Config.pl -v=GM/BATSRUS,IE/Ridley_serial
./Config.pl -o=IE:g=181,361
./Config.pl -o=GM:e=FiveIonFluidPe
make SWMF PIDL
```

## Default Simulation
Requires:
Solar wind input file with: bx, by, bz, ux, uy, uz, n, Rho (SW H+), HpRho (Iono H+), OpRho (Iono O+), t

Recommended Settings:
-#MULTIION
	- [Will add in recommended setting values here once run works]
-#COLLISION
	- [Will add in recommended setting values here once run works]

