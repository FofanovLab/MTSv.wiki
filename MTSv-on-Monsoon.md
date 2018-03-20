# NAU Monsoon Quickstart Guide
MTSv is installed as a module on Monsoon 
To load the module run
```
$ module load MTSv [TODO:check name when module is installed]
```
on the command line or in a SLURM batch script

# Sequence Database

Prebuilt sequence files are available on Monsoon that are updated regularly (~ every 6 months) at `/common/contrib/tbd`.

[TODO: Describe what each of the files are]

To customize the sequence database, run the following script. [TODO: update when module is installed]
```
$ module load MTSv 
$ python scripts/MTSv_prune.py -c -cp <Config JSON path> -txi <list of taxids to include> \
-txe <list of taxids to exclude> -o <output name with extension>
```
passing one of the provided JSON configuration paths for the `-cp` argument:
[TODO: update with /common/contrib/paths]
```
/scratch/tes87/database/assembly_levels/nt_2016_seqs.json
/scratch/tes87/database/assembly_levels/Complete_Genome_assembly.json
/scratch/tes87/database/assembly_levels/Chromosome_assembly.json
/scratch/tes87/database/assembly_levels/Scaffolds_assembly.json
```


# Analysis
## MTSv Summary
### Example Slurm Script
  
Change nauid to your nauid and modify `out_path` to test and run script  

```
#!/bin/bash
#SBATCH --job-name=MTSv-summary
#SBATCH --output=/scratch/nauid/output.txt 

module load anaconda/3.latest
source activate biopy3

python -u scripts/MTSv_summary.py test \
/scratch/tf362/vedro/merge/merged_results.txt \
/scratch/tf362/vedro/inform/informative.txt \
--out_path /scratch/nauid/path/to/output/ \
```

## MTSv Extract
### Example Slurm Script
Change nauid to your nauid and modify `out_path` to test and run script
```
#!/bin/bash
#SBATCH --job-name=MTSv-extract
#SBATCH --output=/scratch/nauid/output.txt      
module load anaconda/3.latest
source activate biopy3

python -u scripts/MTSv_extract.py test \
/scratch/tf362/vedro/merge/merged_results.txt \
/scratch/tf362/vedro/inform/informative.txt \
/scratch/tf362/vedro/readprep/seg50_minqual15-qualthresh-3.fasta \
--out_path /scratch/nauid/path/to/output/ \
--taxid 9606 # human
```
