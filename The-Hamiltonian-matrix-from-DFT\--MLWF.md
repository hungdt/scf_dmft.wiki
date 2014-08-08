I use maximally-localized Wannier function (MLWF) method to project into the correlated subspace. The result is the Hamiltonian matrix which can be embedded directly into the k-integral for the Green's function.

The idea is from [Chris Marianetti](http://chrismarianetti.org) (Columbia University)
 - a DFT program (VASP, Quantum Espresso) is run to obtain the whole band structure
 - [`wannier90`](http://wannier.org/) is used to capture all bands in a specified energy window
 - a small piece of code put into `wannier90` (`wannier90_dir/src/plot.F90`) to generate the matrix
 - the result is an `rham.py` containing informations of the matrix, which is ready to use

File `examples/LaTiO3_tilted_t2g_only/lto_rham.py` is an example of such a matrix for LaTiO3 distorted structure with the energy window focus on only the antibonding t2g bands near the Fermi level. The file is a python file containing a dictionary:
* the keys are the lattice vectors in the unit of primitive vectors
* the values are the Hamiltonian matrix in real space representation
* to produce the matrix in k-space, simply do the discrete Fourier transform