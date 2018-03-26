# Sequence Download and Setup
The sequence download and setup script requires the `mtsv_env` Conda environment to be activated
```
conda activate mtsv_env
```
See [Installation](https://github.com/FofanovLab/MTSv/wiki/Installation) for instructions on setting up environment.  
It also requires greater than GCC/5.2.0 on the PATH for runtime compilation of the C++11 code. 

# Pre-Processing
`scripts/MTSv_prune.py` is a *work-in-progress* module. The first step is to acquire the necessary GenBank flat files from NCBI along with NCBI taxonomy information ( taxdump.tar.gz, *.accession2taxid.gz)

### GenBank Flat file Download
The default files downloaded are the latest [GenBank Release](https://www.ncbi.nlm.nih.gov/genbank/release/) and genome assemblies from GenBank/RefSeq given the assembly_level of chromosome and scaffold. Future development will allow for selective download of these databases. The files needed to build the NCBI Taxonomy are also downloaded.
 
The `-p` or `--pull` flag will download and store files from the NCBI database in a `scripts/raw/` directory.
```
$ python scripts/MTSv_prune.py -p -t <threads:default 1>
```
The next steps decompress the sequence data into a Fasta format file and serializes the data structures: NCBI taxonomic tree and a map of sequences to taxon. Using the files downloaded create two files: Fasta Database and Fasta Index

### Fasta Database
The `-bdb` or `--build-database` flag builds a sequence database from a file list of downloaded NCBI flat files. The extension of ".fasta" will be added to the output file.

```
$ python scripts/MTSv_prune.py -bdb -fl <file-list> \ 
-o <output name without extension> -t <threads:default 1>  
```
### Fasta Index Building
The `-biacc` or `--build-index-acc` flag builds a serialization of the NCBI Taxonomic tree and indexes the above Fasta using accession2taxid information. The required NCBI Taxonomy files will be located in the path 'scripts/raw/' (created in the download step). The output of this command will be a pickled file with the extension '.p'.

```
$ python scripts/MTSv_prune.py -biacc -a2t <list of *accession2taxi.seq.gz paths> \
-tp <path to taxdump.tar.gz> -fp <fasta database path> \ 
-o <name of serialization without extension>
```
### Clipping and Final Formatting [Required]
To produce properly formatted FASTA files for MTSv-build and include/exclude sequences associated with an NCBI taxonomic subtree use the `-c` or `--clip` flag. 
```
$ python scripts/MTSv_prune.py -c -txi <list of taxids to include> \
-txe <list of taxids to exclude> -fp <fasta database path> \
-sp <path to index> -rur <taxonomic rank to assign sequence in output> \
-o <output name with extension>
```
### Configuration JSON
Many of the parameters in pruning will not change often so to save time a configuration file can be created using the `-gc` or `--generate-config` flag.
```
$ python scripts/MTSv_prune.py -gc -fp <fasta database path> -sp <path to index> \
-rur <rollup rank: taxonomic rank to assign sequence in output> -o <configuration path w/out ext>
```
This saved configuration file can then be accessed during clipping with the command
```
$ python scripts/MTSv_prune.py -c -cp <Config JSON path> -txi <list of taxids to include> \
-txe <list of taxids to exclude> -o <output name with extension>
```

**You should now have the files you need to build the FM index used by MTSv**

1. A FASTA file of all reference sequences, with headers in the format `Integer-TAXONOMICID`. So if a sequence has an integer 12345, and belongs to the NCBI taxonomic ID 987, the header for that sequence should read `12345-987`.
2. The `taxdump.tar.gz` file from NCBI which corresponds to the sequences in your FASTA file.

## Chunking reference database
MTSv uses A LOT of memory for its FM indices. About 20x the space compared to the FASTA file it's given. As a result, it's generally preferable to split the database into small chunks that can be processed iteratively. These chunks should, as much as possible, have all or most of a taxonomic ID in each of them, as MTSv achieves speedups by skipping queries once it's found a successful match in a taxonomic node. MTSv includes a utility for doing so. 
**We recommend splitting your reference database into 2GB chunks (resulting ~30-40GB for running queries) because this requires most jobs to use under 48GB of RAM per chunk when processing read queries from a full MiSeq lane.**

~~~
$ target/release/mtsv-chunk -i PATH_TO_FASTA -o PATH_TO_CHUNK_FOLDER -g NUM_GBS_PER_CHUNK
~~~

This will write a series of chunk files into the directory specified. See the help message for further information.

## Metagenomic index

Now that you have *N* chunks of your FASTA database, they need to be processed into indices which MTSv can use for querying.

~~~
$ target/release/mtsv-build --fasta /path/to/chunkN.fasta --index /path/to/write/chunkN.index
~~~

Using default settings, indices will use ~15-20x as much RAM as the reference file used for their creation (at a sampling interval of 512 bytes). This can be overridden by passing the `--sample-interval <FM_SAMPLE_INTERVAL>` flag. Lower than 512 will increase the size of the index and can provide a reduction in query time. Increasing the flag will decrease the size of the index up to a point (the size of the suffix array can't be reduced, this setting only changes the FM index size) while accepting a slower query time.

See the help message for other options.

## Taxonomic tree index

To determine which reads are informative for particular taxonomic IDs, you'll need to construct an index from the NCBI `taxdump.tar.gz` which corresponds to your FASTA database.

~~~
$ target/release/mtsv-tree-build --dump /path/to/taxdump.tar.gz --index /path/to/write/tree.index
~~~

See the help message for other options.
[TODO: the term index pops up a lot in this document so it may be helpful to clearly differentiate them by name and purpose to avoid confusion]