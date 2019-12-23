
## Installation
MTSv is written in Python but calls compiled rust binaries for most of the core functionality. It is currently available as a conda package (linux-64 platforms) and we recommend that it is installed into a Python 3.6 conda environment.

### Dependencies
- [Anaconda or Miniconda](https://conda.io/docs/user-guide/install/index.html)



### Create Conda environment with Python3.6.
```
$ conda create -n [ENV_NAME] python=3.6
```

#### Activate Conda Environment
```
$ source activate [ENV_NAME]
```
#### Install MTSv
```
$ conda install mtsv -c bioconda -c conda-forge
```
#### Deactivate Conda Environment
```
$ source deactivate
```
