# Running MTSv on Monsoon

## Installation
### Load Anaconda Module
```
$ module load anaconda
```
### Create Conda virtual environment
```
$ conda create -n [ENV_NAME] python=3.6
```
### Activate Conda environment
```
$ source activate [ENV_NAME]
```
### Use Conda install to install MTSv
```
$ conda install mtsv -c fofanov -c bioconda -c etetoolkit -c conda-forge
```
### Modify config file to point to prebuilt sequence databases on monsoon
The latest sequence databases are already build and available on Monsoon. The most recent version is at 
`/o-scratch/databases/MTSv_databases/Jun-15-2018/`. Modify the `database_config` parameter in your config file to point to the appropriate json file.
```
# generate config file in current directory
$ mtsv init
```
Modify line with `database_config` by setting it to `/o-scratch/databases/MTSv_databases/Jun-15-2018/artifacts/genbank.json` to use the genbank database.

## Run
To schedule jobs using Slurm use a cluster config file like the one shown under [Snakemake Tips](https://github.com/FofanovLab/MTSv/wiki/Snakemake-Tips).
The following is an example of an sbatch command where the cluster config file is named `cluster.cfg`. Additional Slurm parameters can be added explicitly or they can be added to the cluster config for each job and referred to using the `cluster.[parameter]` format.
```
mtsv [command] -c mtsv.cfg --threads 8 --cluster-config cluster.cfg 
--cluster "sbatch --mem {cluster.mem} --time {cluster.time}
--job-name {cluster.job-name} --output ./Logs/{cluster.job-name}_%A.log
--cpus {threads}" --cores 24
```
