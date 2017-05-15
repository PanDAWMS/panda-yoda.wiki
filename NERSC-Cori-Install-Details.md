# NERSC/Cori Installation

* create install directory:
    mkdir /path/to/yoda_install
    cd /path/to/yoda_install
* create a virtual environment to house everything (or install in your already constructed panda one):
    conda create -n yoda_cori python=2.7 anaconda
* setup environment
    source activate yoda_cori
* install mpi4py in environment
    conda install -n yoda_cori mpi4py