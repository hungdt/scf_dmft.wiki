I tried to write the code to be as general as possible. Actually nearly all my projects related to DMFT can be run again with this code.

To treat with a specific system:
* Design the k-integral module for that system
* Choose the appropriate parameters to describe the system:
 * N_LAYERS: the number of times the solver is run for one iteration. So it can be the number of layers in a heterostructure (the original reason for the name), the number of correlated atoms (e.g. in a GdFeO3-distorted structure, there are 4 ABO3 in a unit cell, N_LAYERS=4)
 * FLAVORS: the number of correlated bands per each atom
 * NORB: total number of bands (including correlated and uncorrelated bands)
* Give the input data for the tight binding Hamiltonian
 * for DFT+DMFT: this is the Hamiltonian matrix produced by Maximally-localized Wannier functions (MLWF).
 * for a tight binding model: the nearest neighbor, next-nearest neighbor hoppings ...
