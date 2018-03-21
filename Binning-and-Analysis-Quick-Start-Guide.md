# Overview
The binning process begins with `MTSv-readprep` which runs quality-control on sequencing reads, ensures that queries are the same length, and combines multiple FASTQ files into a FASTA formatted file. Next, `MTSv-binner` runs on each index chunk (created in [Sequence Download and Setup](https://github.com/FofanovLab/MTSv/wiki/Sequence-Download-and-Setup-Quick-Start-Guide) ) and identifies all the taxa (within the chunk) that are associated with each read. The binning data from each chunk is combined in `MTSv-collapse` and then the signature reads (those that are unique to a single taxa --up to a certain taxonomic level) are identified in `MTSv-inform`.

The results of the binning process are analyzed using two python scripts: `MTSv-summary` and `MTSv-extract`. `MTSv-summary` outputs, for each taxa, the number of signature reads that aligned. `MTSv-extract` allows all the reads that aligned to a given taxa to be extracted and saved to a file.

## Binning
1. [Readprep](#readprep)
2. [Binning Taxa](#binning-taxa)
3. [Collapse](#collapsing-chunks)
4. [Find Signature Reads](#finding-signature-reads)
## Analysis
1. [Summary](#mtsv-summary)
2. [Extract](#mtsv-extract)

# Binning
## Readprep

MTSv assumes that unidentified read fragments/sequences (referred to as "query reads") come in FASTA format and are of uniform length within a given query file. Often one needs to run some quality-control processes and combine several files. If you have a variety of FASTQ files to combine and QC, run `MTSv-readprep`. **We recommend cutting up query reads into 50mers by passing** `--segment 50`. For the full list of configurations, see the help message:

~~~
$ target/release/MTSv-readprep --help
~~~

This will write query reads with headers in the format `R_COUNT1_COUNT2_COUNT3` and so on, where each count corresponds to the number of times that query read was found in each FASTQ file, in the order they were passed as arguments.

## Binning Taxa
`MTSv-binner` is run on each index chunk (created in [Sequence Download and Setup](https://github.com/FofanovLab/MTSv/wiki/Sequence-Download-and-Setup-Quick-Start-Guide) ). Query reads are aligned to each taxa sequence in the chunk and once an alignment is found, the taxon ID is appended to the query sequence's taxon list. In this example, 3 SNPs are tolerated in matches, and 8 threads are used for processing:

~~~
$ target/release/MTSv-binner --edits 3 --threads 8 \
    --index /path/to/chunkN.index \
    --fasta /path/to/prepared_reads.fasta \
    --results /path/to/write/chunkN_results.txt
~~~

See the help message for other options.

### Output

`MTSv-binner` writes results for a single query per line. For example, if a query with the header `R1_0_1` maps to taxon IDs `562`, `9062`, and `100`:

~~~
R1_0_1:562,9062,100
~~~

## Collapsing Chunks

Since each results file from the binner will only represent some of the taxa matches for a given query read, the results from all of the chunked indices are combined, using `MTSv-collapse`, into a single file for further analysis:

~~~
$ target/release/MTSv-collapse /path/to/chunk1_results.txt /path/to/chunk2_results.txt ... \
    --output /path/to/collapsed_results.txt
~~~

Make sure to include all of the chunk files. While the collapser could be run in multiple phases, it's generally much faster to do them all at once.

See the help message for other options.

## Finding Signature Reads

At this point, you should have a single file which records all of the taxonomic IDs (species, usually) which your query reads have mapped to (within the specified number of edits, that is).

To determine which reads are "signature" for which taxonomic nodes, you'll run the `MTSv-inform` tool. The simplest way to do so (spawning 8 threads):

~~~
$ target/release/MTSv-inform \
    --index /path/to/tree.index \
    --input /path/to/collapsed_results.txt \
    --threads 8
    --lca 0
    --output /path/to/write/informatives.txt
~~~

The sensitivity of the analysis can be adjusted either by changing the `--lca` flag, or by specifying one of the `[--genus|--family]` flags. Changing the LCA (least common ancestor) value will affect how many jumps "up" the taxonomic tree to consider. Specifying a "logical" LCA flag will search for a common genus or family (depending on the flag) which covers all of the results found earlier.

# Analysis
To run the analysis scripts you must have the `mtsv_env` Conda environment activated.
```
conda activate mtsv_env
```
See [Installation](https://github.com/FofanovLab/MTSv/wiki/Installation) for instructions on creating this environment. 
## MTSv Summary
The `MTSv_summary.py` script summarizes the number of hits per taxon per sample (sample columns are in the same order as the FASTQ files that were passed to `MTSv-readprep`). The total number of query reads mapped, the number of unique mapped reads, the number of signature hits, and the number of unique signature hits per taxon.  

### Input
**Required Positional Arguments**  
`project_name`: Provide a prefix that will be used to name all output files.  
`collapse_file`: Path to MTSv-collapse output file  
`signature_file`: Path to MTSv-inform output file  
**Optional Arguments**  
`--out_path`: Directory to write output (Default: ./)  
`--update`: Updates the ncbi taxonomy database by downloading and parsing the latest taxdump.tar.gz file from the NCBI FTP site (via HTTP).  
`--taxdump`: Path to alternative taxdump.tar.gz file.

### Output

A csv file <`out_path`/`program_name`_summary.csv> in the following format:  


| TaxID | Division | Sci. Name          | Total Hits (S1) | Unique Hits (S1) | Signature Hits (S1) | Unique Signature Hits (S1) | Total Hits (S2) | Unique Hits (S2) | Signature Hits (S2) | Unique Signature Hits (S2) |
|-------|----------|--------------------|-----------------|------------------|---------------------|----------------------------|-----------------|------------------|---------------------|----------------------------|
| 1392  | Bacteria | Bacillus anthracis | 12              | 2                | 2                   | 1                          | 13              | 1                | 0                   | 0                          |
| 1396  | Bacteria | Bacillus cereus    | 10              | 1                | 0                   | 0                          | 13              | 1                | 0                   | 0                          |

These results correspond to the following input files:

`sample_collapse.txt`
```
R1_10_13:1392,1396
R2_2_0:1392
```
`sample_signature.txt`
```
R2_2_0:1392
```


### Usage
```
$ python scripts/MTSv_summary.py --help
usage: MTSv Summary [-h] [-o OUT_PATH] [--update] [--taxdump TAXDUMP]
                    PROJECT_NAME COLLAPSE_FILE SIGNATURE_FILE

Summarize number of hits for each taxa, including signature hits.

positional arguments:
  PROJECT_NAME          Project name and output file prefix
  COLLAPSE_FILE         Path to MTSv-collapse output file
  SIGNATURE_FILE        Path to MTSv-inform output file

optional arguments:
  -h, --help            show this help message and exit
  -o OUT_PATH, --out_path OUT_PATH
                        Output directory (default: ./)
  --update              Update taxdump (default: False)
  --taxdump TAXDUMP     Alternative path to taxdump. Default is home directory
                        where ete3 automatically downloads the file. (default:
                        None)
```

## MTSv Extract
The `MTSv_extract.py` script extracts all unique read sequences that aligned to a provided taxid or species name.

### Input
**Required Positional Arguments**  
`project_name`: provide prefix that will be used to name all output files  
`collapse_file`: Path to MTSv-collapse output file  
`signature_file`: Path to MTSv-inform output file  
`reads_fasta`: Path to FASTA file produced from MTSv-readprep  

**Required Mutually Exclusive Arguments**  
`taxid`: the taxid to extract  
`species`: the species name to extract

**Optional Arguments**  
`--out_path`: Directory to write output (Default: ./)  
`--update`: Updates the ncbi taxonomy database by downloading and parsing the latest taxdump.tar.gz file from the NCBI FTP site (via HTTP).  
`--taxdump`: Path to alternative taxdump.tar.gz file.

### Output
`PROJECT_NAME_TAXID_all.fasta`: Contains all sequence reads that aligned to taxid.  
`PROJECT_NAME_TAXID_signature.fasta`: Contains sequence reads that only aligned to this taxid and no other taxids.

### Usage
```
$ python scripts/MTSv_extract.py --help
usage: MTSv Extract [-h] [-o OUT_PATH] [--update] [--taxdump TAXDUMP]
                    (-t TAXID | -s SPECIES)
                    PROJECT_NAME COLLAPSE_FILE SIGNATURE_FILE READS_FASTA

Extracts all sequences, including signature hits, that aligned to a given
taxid or species name.

positional arguments:
  PROJECT_NAME          Project name and output file prefix
  COLLAPSE_FILE         Path to MTSv-collapse output file
  SIGNATURE_FILE        Path to MTSv-inform output file
  READS_FASTA           Path to FASTA file from MTSv-readprep

optional arguments:
  -h, --help            show this help message and exit
  -o OUT_PATH, --out_path OUT_PATH
                        Output directory (default: ./)
  --update              Update taxdump (default: False)
  --taxdump TAXDUMP     Alternative path to taxdump. Default is home directory
                        where ete3 automatically downloads the file. (default:
                        None)
  -t TAXID, --taxid TAXID
                        Extract sequences by taxid (default: None)
  -s SPECIES, --species SPECIES
                        Extract sequences by species name (default: None)
```



