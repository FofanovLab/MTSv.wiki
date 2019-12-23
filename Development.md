# Development
## Clone Github repository
```
git clone https://github.com/FofanovLab/MTSv
```

## Create development environment
```
conda create -n mtsv_dev python=3.6
```

## Activate development environment
```
conda activate mtsv_dev
```

## Install Dependancies
```
conda install mtsv -c bioconda -c conda-forge --only-deps
```

## Dev install
```
pip install -e MTSv
```

## Build
```
conda build MTSv -c bioconda -c conda-forge

```
## Install local version
```
conda install mtsv --use-local
```

