# NAU Monsoon Quickstart Guide

# Sequence Database

Prebuilt sequence files are available on Monsoon that are updated regularly (~ every 6 months) at `/common/contrib/tbd`.

To customize the sequence database, run the following script from the MTSv directory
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