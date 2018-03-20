# MTSv Prune
The MTSv Prune script requires the `mtsv_env` Conda environment to be activated
```
conda activate mtsv_env
```
See [Installation](https://github.com/FofanovLab/MTSv/wiki/Installation) for instructions on setting up environment.  
It also requires greater than GCC/5.2.0 on the PATH for runtime compilation of the C++11 code. 

'scripts/MTSv_prune.py' is a ***work in progress*** module. The first step is to acquire the necessary GenBank flat files from NCBI along with NCBI taxonomy information ( taxdump.tar.gz, *.accession2taxid.gz)

### GenBank Flat file Download
This command will download and store needed files in a "scripts/raw/" folder
```
$ python scripts/MTSv_prune.py -p -t <threads:default 1>
```
From these precursors two files are needed to partition sequence data by NCBI taxonomy  

### Fasta Database
```
$ python scripts/MTSv_prune.py -bdb -fl <file-list> \ 
-o <output name without extension> -t <threads:default 1>  
```
### Index Building
```
$ python scripts/MTSv_prune.py -biacc -a2t <list of *accession2taxi.seq.gz> \
-tp <path to taxdump.tar.gz> -fp <fasta database path> \ 
-o <name of serialization without extension>```
```
### Clipping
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