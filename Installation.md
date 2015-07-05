# Requirements:
* [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page): for vector/matrix manipulation
* Python: numpy, scipy, [h5py](http://www.h5py.org/), [mpi4py](http://mpi4py.scipy.org/) (for parallel k-integral), [matplotlib](http://matplotlib.org/) (for post-process)
* [HDF5](http://www.hdfgroup.org/HDF5/)
* LAPACK
* [ALPS](http://alps.comp-phys.org/mediawiki/index.php/Main_Page): if using the ALPS CT-HYB segment solver
* [TRIQS](http://ipht.cea.fr/triqs/): if using the TRIQS CT-HYB matrix solver (the interface works for for the latest version of TRIQS - v1.2)

# Configurations:
* Edit file "Make.inc" to provide the paths for Python, numpy, Eigen and LAPACK
* Edit "user_config.py" to provide 
  - the command for "mpirun"
  - the path for "pytriqs" for TRIQS impurity solver
  - the path for "alpspython" for ALPS impurity solver

# Build:
Run "make" to compile all C++ modules

# Note:
To integrate the Green's function (k-integral) parallelly with MPI when submitting job to a resource manager system, depending on the system, line 97 of "average_green.py" needs to change
* For LSF system: `job_hostfile = 'LSB_DJOB_HOSTFILE'`
* For PBS system: `job_hostfile = 'PBS_NODEFILE'`