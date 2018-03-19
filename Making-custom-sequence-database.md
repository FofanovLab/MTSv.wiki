# Custom Sequence databases
To obtain sequences associated with an NCBI taxonomic subtree use command
```
$ python scripts/MTSv_prune.py -c -txi <list of taxids to include> \
-txe <list of taxids to exclude> -fp <fasta database path> \
-sp <path to index> -rur <taxonomic rank to assign sequence in output> \
-o <output name with extension>
```
### Configuration JSON
Many of the parameters in pruning will not change often so to save time a configuration file can be created
```
$ python scripts/MTSv_prune.py -gc -fp <fasta database path> -sp <path to index> \
-rur <taxonomic rank to assign sequence in output> -o <configuration path w/out ext>
```
This saved configuration file can then be accessed during clipping with the command
```
$ python scripts/MTSv_prune.py -c -cp <Config JSON path> -txi <list of taxids to include> \
-txe <list of taxids to exclude> -o <output name with extension>
```