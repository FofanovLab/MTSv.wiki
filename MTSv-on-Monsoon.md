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