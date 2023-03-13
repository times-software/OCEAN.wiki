# Required and Recommended Pre-requisites

## Fortran compiler and MPI
A reasonably recent fortran compiler and MPI installation are required. 

## BLAS
The Basic Linear Algebra Subroutines are required for OCEAN. The reference code is available from [netlib](https://netlib.org/blas/), but several open-source and vendor-specific packages are available as well. 

## FFTW
While not required, FFTW3 is highly recommended and quite easy to install. If you can't find a precompiled version in your package manager of choice look to [their website](http://www.fftw.org). The OCEAN Makefile.arch will need paths to both the library and include files. 

## ONCVPSP
It is highly recommended that you install oncvpsp.x, using the version that was modified for OCEAN available [here](https://github.com/jtv3/oncvpsp/releases). This should be build with [libxc support](https://www.tddft.org/programs/libxc/download/previous/) using version 3.0.1. This allows you to create oncvpsp pseduopotentials or use existing databases such as the [SG15 set](http://www.quantum-simulation.org/potentials/sg15_oncv/) or [Pseudo-Dojo](http://www.pseudo-dojo.org). Both are available using the [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/legalcode), and their respective publications should be cited in any work making use of the potentials. 

## Pseudo-dojo database
If oncvpsp.x has been built then the pseudo-dojo database can be built within OCEAN for easy access to LDA, PBE, and PBE-sol potentials. After running 'make' and 'make install' for the OCEAN code go into the PSP directory and run 'make database' followed by 'make install'. The database creation may take around 10 minutes. 

## Quantum Espresso
The Quantum Espresso code can be found at their website [quantum-espresso.org](https://www.quantum-espresso.org). QE versions 6.0 through 7.0 should be supported, with several caveats
1. Prior to version 6.3, not all diagonalization options are available in QE (see [Issue 306](https://github.com/times-software/OCEAN/issues/306))
2. Starting in 7.1 the format for Hubbard parameters has been changed completely, and OCEAN is not yet updated (see [Issue 293](https://github.com/times-software/OCEAN/issues/293))
3. Starting at some time, QE defaults to HDF5 support if it can find it. This is a problem because HDF5 is then mandatory (but why though), and it is not yet supported in OCEAN. You must compile with hdf5 disabled.
4. It is recommended that you include [libxc support](https://www.tddft.org/programs/libxc/). Version 5 works well with recent version of QE

## ABINIT
The ABINIT code can be found at their website [abinit.org](https://www.abinit.org).
