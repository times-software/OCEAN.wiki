# Pre-requisites

## ONCVPSP
It is highly recommended that you install oncvpsp.x, using the version that was modified for OCEAN available [here](https://github.com/jtv3/oncvpsp/releases). This should be build with [libxc support](https://www.tddft.org/programs/libxc/download/previous/) using version 3.0.1. 

## Pseudo-dojo database


## Quantum Espresso
The Quantum Espresso code can be found at their website [quantum-espresso.org](https://www.quantum-espresso.org). QE versions 6.0 through 7.0 should be supported, with several caveats
1. Prior to version 6.3, not all diagonalization options are available in QE (see [Issue 306](https://github.com/times-software/OCEAN/issues/306))
2. Starting in 7.1 the format for Hubbard parameters has been changed completely, and OCEAN is not yet updated (see [Issue 293](https://github.com/times-software/OCEAN/issues/293))
3. Starting at some time, QE defaults to HDF5 support if it can find it. This is a problem because HDF5 is then mandatory (but why though) and it is not yet supported in OCEAN. You must compile with hdf5 disabled.
4. It is recommended that you include [libxc support](https://www.tddft.org/programs/libxc/). Version 5 works well with recent version of QE

