I tried to write the code to be as general as possible. Actually nearly all my projects related to DMFT can be run again with this code.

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

Gaussian integral is used, the `bp` and `wf` input variables whenever calling these k-integrals stand for the Gaussian based points and the corresponding weights.

