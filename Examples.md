All examples are in `scf_dmft/examples`. In the current version, I put in an example for DFT+DMFT with LaTiO3 distorted structure and some python examples for producing noninteracting DOS from the input parameter (`rham.py` or tight-binding parameter)

# Generate noninteracting DOS
There are 3 python files
* `calculate_dos_bethe_lattice.py`: using module `integrate_bethe_lattice` to produce the Bethe lattice DOS (just a semi-circular DOS)
* `calculate_dos_dft_mlwf.py`: using module `integrate_dft_mlwf` to produce the DOS for LaTiO3 distorted structure, which matches the DFT calculation
* `calculate_dos_tight_binding.py`: using module `integrate_tight_binding` to produce the DOS from nearest neighbor, next-nearest neighbor hoppings, ...

# DMFT: LaTiO3 distorted structure
* recompile module `integrate_dft_mlwf` to fit with this problem: edit file `integrate_dft_mlwf/integrand.h` with the following changed
 * `const int kNLayers = 4;` : 4 correlated Ti atoms
 * `const int kNCor = 3;`    : 3 t2g orbitals per Ti atom that we want to focus on
 * `const int kMSize = 12;`  : the size of the Hamiltonian matrix
(actually the size of the matrix = the total number of bands = 4 Ti atoms x 3 t2g bands per Ti)
 * `const int kDim = 3;`     : dimensions for the integral
* prepare the parameter files with `N_LAYERS`, `FLAVORS`, `NORB` declared to match the system. I include the sample `parms` file with self-contained descriptions for necessary parameters. Note that when DFT+DMFT is used: 
 * only `N_LAYERS` is declared
 * `FLAVORS` is obtained implicitly via `DTYPE` (eg, t2g, 3band, d) (see file `init.py`)
 * `NORB` is obtained from the size of the Hamiltonian matrix (from `lto_rham.py`)
* run the code