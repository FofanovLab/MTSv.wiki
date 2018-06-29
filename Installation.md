
## Installation
MTSv is written in Python but calls compiled rust binaries for most of the core functionality. It is currently available as a conda package (on OSX and linux-64 platforms) and we recommend that it is installed into a Python 3.6 conda environment.

### Dependencies
1. [Anaconda or Miniconda](https://conda.io/docs/user-guide/install/index.html)
2. Greater than GCC/5.2.0 on the PATH for runtime compilation of the C++11 code required for initial setup of the sequence databases.


### Create Conda environment with Python3.6.
```
$ conda env create -n [ENV_NAME] python=3.6
```

#### Activate Conda Environment
```
$ source activate [ENV_NAME]
```
#### Install MTSv
```
$ conda install mtsv -c tara_furstenau -c bioconda -c etetoolkit -c conda-forge
```
#### Deactivate Conda Environment
```
$ source deactivate
```
