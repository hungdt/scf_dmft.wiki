# Requirements:
* [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page): for vector/matrix manipulation
* Python: numpy, scipy, [h5py](http://www.h5py.org/), [mpi4py](http://mpi4py.scipy.org/) (for parallel k-integral), [matplotlib](http://matplotlib.org/) (for post-process)
* [HDF5](http://www.hdfgroup.org/HDF5/)
* LAPACK
* [ALPS project](http://alps.comp-phys.org/mediawiki/index.php/Main_Page): if using the ALPS CT-HYB segment solver
* [TRIQS project](http://ipht.cea.fr/triqs/): if using the TRIQS CT-HYB matrix solver

# Configurations:
* Edit file "Make.inc" to provide the paths for Python, numpy, Eigen and LAPACK
* Edit "user_config.py" to provide 
  1. the command for "mpirun"
  2. the path for "pytriqs" for TRIQS impurity solver
  3. the path for "alpspython" for ALPS impurity solver

# Build:
Run "make" to compile all C++ modules