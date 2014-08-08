I tried to write the code to be as general as possible. Actually nearly all my projects related to DMFT can be run again with this code. I believe it can works for: 
* simple tight binding model
* DFT+DMFT
 * all bands are correlated
 * some bands are correlated, others are uncorrelated. The double counting correction (`DELTA`) is needed 
* heterostructures: e.g. superlattices with M layers so that the solver is run M times for each iteration


# To treat with a specific system:
* Design the k-integral module for that system
* Choose the appropriate parameters to describe the system:
 * N_LAYERS: the number of times the solver is run for one iteration. So it can be the number of layers in a heterostructure (the original reason for the name), the number of correlated atoms (e.g. in a GdFeO3-distorted structure, there are 4 ABO3 in a unit cell, N_LAYERS=4)
 * FLAVORS: the number of correlated bands per each atom
 * NORB: total number of bands (including correlated and uncorrelated bands)
* Give the input data for the tight binding Hamiltonian
 * for DFT+DMFT: this is the Hamiltonian matrix produced by Maximally-localized Wannier functions (MLWF).
 * for a tight binding model: the nearest neighbor, next-nearest neighbor hoppings ...

# The k-integral module:
When using DFT+DMFT, the k-integral for the Green's function can be costly because of manipulation with large tight binding matrix obtained from DFT+MLWF, parallelization is needed. I treat it by the hybrid OpenMP+MPI: distribute jobs each with N frequencies to each node, in each node the integral is done with OpenMP (the code for integration is located at "include/integrate.h")

Gaussian integral is used, the `bp` and `wf` input variables used whenever these k-integrals are called stand for the Gaussian based points and the corresponding weights. This Gaussian integral is efficient for high frequency integral (converges fast), but at the lowest frequency, especially at low temperature, the singularity is more important, the integral becomes unstable and needs larger number of k-points (`NUMK`), just like other types of integral method.

# Cluster DMFT
This code is mainly for single-site DMFT. Cluster DMFT cannot be run in a straightforward way, but with slight change in the code, it can work. (I did in practice for DCA calculations)