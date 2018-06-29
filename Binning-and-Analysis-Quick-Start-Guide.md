# Overview
The main MTSv pipeline is run with the `mtsv` command. Which provides a list of subcommands.
```
$ mtsv
usage: mtsv [-h] COMMAND ...

Metagenomic analysis pipeline

optional arguments:
  -h, --help  show this help message and exit

commands:
  COMMAND     Pipeline Commands
    init      initializes a directory with a pre-filled parameters file
    analyze   Run statisical analysis
    binning   Metagenomics binning
    readprep  Read fragment deduplication (FASTQ -> FASTA), quality control
              comming soon.
    summary   Find signature hits and summarize findings
    extract   Get query sequences associated with a given taxid
    pipeline  Run complete pipeline from readprep to summary
```
## Pipeline Commands
1. [Init](#init)
2. [Readprep](#readprep)
3. [Binning](#binning)
4. [Summary](#summary)
5. [Pipeline](#pipeline)
6. [Analyze](#analyze)
7. [Extract](#extract)

## Init
Typically, a new pipeline run should start with `mtsv init`. This command generates a new config file, pre-filled with default values and with required values indicated. A config file is not required to run the pipeline commands but it is recommended if you need to make a lot of changes to the default values. 
```
$ mtsv init --help
usage: mtsv init [-h] [-c CONFIG] [-wd WORKING_DIR]

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG, --config CONFIG
                        Specify path to write config file, not required if
                        using default config (Default: ./mtsv.cfg)
  -wd WORKING_DIR, --working_dir WORKING_DIR
                        Specify working directory to place output. (default:
                        ./)
```

## Readprep
New read datasets should first be passed to `mtsv readprep`. This step generates query sequences from the reads that are all the same length, and combines queries from multiple FASTQ files into a single FASTA formatted file of deduplicated query sequences (Read quality control is coming soon, but for now, ensure that the reads have been run through any necessary quality control steps before submitting to `mtsv readprep`). 
```
$ mtsv readprep --help
usage: mtsv readprep [-h] --fastq FASTQ [FASTQ ...] [--fasta FASTA]
                     [--trim_mode {lcd,segment}] [--kmer KMER]
                     [-wd WORKING_DIR] [-c CONFIG] [-lf LOG_FILE] [-t THREADS]

Additional Snakemake commands may also be provided

optional arguments:
  -h, --help            show this help message and exit
  --fastq FASTQ [FASTQ ...]
                        Path(s) to FASTQ files to deduplicate, absolute path
                        or relative to working dir. [REQUIRED]
  --fasta FASTA         Path to FASTA query file produced by readprep.
                        (default: ./QueryFastas/queries.fasta)
  --trim_mode {lcd,segment}
                        --lcd takes first N bases of each read, where N =
                        shortest read length in FASTQ --segment takes
                        subsequent N length sequences of each read (set N with
                        --kmer) Choices are ['lcd', 'segment'] (default:
                        segment)
  --kmer KMER           Set size of each read segment for segment trim mode.
                        (default: 50)
  -wd WORKING_DIR, --working_dir WORKING_DIR
                        Specify working directory to place output. (default:
                        ./)
  -c CONFIG, --config CONFIG
                        Specify path to config file path, relative to working
                        directory, not required if using default config.
  -lf LOG_FILE, --log_file LOG_FILE
                        Set log file path, absolute or relative to working
                        dir. (default: ./Logs/mtsv_{COMMAND}_{TIMESTAMP}.log)
  -t THREADS, --threads THREADS
                        Number of worker threads to spawn. (default: 4)
```
The paths to the FASTQ files are required and can contain wildcards at the command line and in the config file. The output FASTA file will be placed, by default, into `QueryFasta/queries.fasta` in the provided working directory. There are currently 2 different trim modes (1) `--lcd` which takes the first N bases of each read where N is determined by the smallest read in all of the read sets provided (2) `--segment` chops each read into as many `--kmer` sized segments that are available given the read's length. The output will contain query reads with headers in the format `R_COUNT1_COUNT2_COUNT3`, where each count corresponds to the number of times that query read was found in each FASTQ file, in the order they were passed as arguments.

## Binning
Running the `mtsv binning` command will start the binning process on each fm-index file (created in [Sequence Download and Setup](https://github.com/FofanovLab/MTSv/wiki/Sequence-Download-and-Setup-Quick-Start-Guide) ) and will identify all of the taxa (within the index) that are associated with each query sequence. The binning data from each index will then be combined into a single file (`/Binning/merged.clp` by default). 
```
$ mtsv binning --help
usage: mtsv binning [-h] [--binning_mode {fast,efficient,sensitive}]
                    [--fasta FASTA] [--database_config DATABASE_CONFIG]
                    [--binning_outpath BINNING_OUTPATH]
                    [--merge_file MERGE_FILE] [--edits EDITS]
                    [--seed_size SEED_SIZE] [--min_seeds MIN_SEEDS]
                    [--seed_gap SEED_GAP] [-wd WORKING_DIR] [-c CONFIG]
                    [-lf LOG_FILE] [-t THREADS]

Additional Snakemake commands may also be provided

optional arguments:
  -h, --help            show this help message and exit
  --binning_mode {fast,efficient,sensitive}
                        Set recommended parameters for SEED_SIZE, MIN_SEEDS,
                        SEED_GAP for fast (more misses, fast runtime),
                        efficient (med misses, med runtime) or sensitive (few
                        misses, slow) runs. fast=17,5,2, efficient=14,4,2,
                        sensitive=11,3,1. Passing values for the SEED_SIZE,
                        MIN_SEEDS or SEED_GAP parameters will override these
                        settings. Choices are ['fast', 'efficient',
                        'sensitive'] (default: efficient)
  --fasta FASTA         Path to FASTA query file produced by readprep.
                        (default: ./QueryFastas/queries.fasta)
  --database_config DATABASE_CONFIG
                        Path to sequence database configuration json. [REQUIRED]
  --binning_outpath BINNING_OUTPATH
                        Path to write binning files to. (default: ./Binning/)
  --merge_file MERGE_FILE
                        Merged binning output file. (WARNING avoid moving
                        output files from their original directory, downstream
                        processes rely on meta data (.params file) in
                        directory) (default: ./Binning/merged.clp)
  --edits EDITS         Edit distance to tolerate in matched reference sites
                        (default: 3)
  --seed_size SEED_SIZE
                        Exact match query size. Overrides binning mode
                        setting.
  --min_seeds MIN_SEEDS
                        Minimum number of seeds to perform alignment of a
                        candidate site. Overrides binning mode setting.
  --seed_gap SEED_GAP   Gap between seeds used for initial exact match.
                        Overrides binning mode setting.
  -wd WORKING_DIR, --working_dir WORKING_DIR
                        Specify working directory to place output. (default:
                        /home/tf362/MTSv)
  -c CONFIG, --config CONFIG
                        Specify path to config file path, relative to working
                        directory, not required if using default config.
  -lf LOG_FILE, --log_file LOG_FILE
                        Set log file path, absolute or relative to working
                        dir. (default: ./Logs/mtsv_{COMMAND}_{TIMESTAMP}.log)
  -t THREADS, --threads THREADS
                        Number of worker threads to spawn. (default: 4)

```
To run `mtsv binning` you must provide the query sequence FASTA (which by default looks for `./QueryFastas/queries.fasta` and raises an exception if the file is not present) and the paths to the fm-indexes which can be found in the database_config. When a new sequence database is build, the database configuration file will be updated so that the default points to the most recent `database_config` json file. However, if you are using previously built sequence databases you must provide the path to the configuration json file. The output will be a number of .bn files and a merged.clp file with all of the .bn files combined. **NOTE: Avoid moving or renaming any output files.** A `.params` metadata file is included in the directory and is used in downstream processing to provide required metadata.

**From running simulations with 50bp query reads, we established 3 different parameter preset configurations for running in fast, efficient/moderate, and sensitive modes.**

| Mode      | `--seed_size` | `--min_seeds` | `--seed_gap` |
|-----------|-----------|----------|----------|
| Fast      | 17        | 5        | 2        |
| Efficient | 14        | 4        | 2        |
| Sensitive | 11        | 3        | 1        |

The values for any of the preset modes can be overridden by the optional parameters: `--seed_size`, `--min_seeds`, or `--seed_gap`. 
The `merged.clp` output contains results for a single query per line. For example, if a query with the header `R1_0_1` maps to taxon IDs `562`, `9062`, and `100`:

~~~
R1_0_1:562,9062,100
~~~
In the same output file that is specified for the binning output, `mtsv binning` will also output an `unaligned_queries.fasta` file that contains all query sequences that did not align to any taxa in the database. 

## Summary
`mtsv summary` identifies signature hits that only align to a single taxid. It then produces a taxa-centric summary file that provides the number of hits for each taxid for each of the original read sets. 
```
$ mtsv summary --help
usage: mtsv summary [-h] [--merge_file MERGE_FILE]
                    [--signature_file SIGNATURE_FILE]
                    [--summary_file SUMMARY_FILE]
                    [--tax_level {family,genus,species}] [-wd WORKING_DIR]
                    [-c CONFIG] [-lf LOG_FILE] [-t THREADS]

Additional Snakemake commands may also be provided

optional arguments:
  -h, --help            show this help message and exit
  --merge_file MERGE_FILE
                        Merged binning output file. (default:
                        ./Binning/merged.clp)
  --signature_file SIGNATURE_FILE
                        File to place signature hits output. (default:
                        ./Summary/signature.txt)
  --summary_file SUMMARY_FILE
                        File to place summary table. WARNING avoid moving
                        output files from original directory, downstream
                        processes rely on metadata (.params file) stored in
                        directory. (default: ./Summary/summary.csv)
  --tax_level {family,genus,species}
                        Roll up read hits to a common genus or family level
                        when searching for signature hits. (Takes priority
                        over LCA search when family or genus exist for a
                        taxonomic ID.) More roll up options comming soon.
                        Choices are ['family', 'genus', 'species'] (default:
                        species)
  -wd WORKING_DIR, --working_dir WORKING_DIR
                        Specify working directory to place output. (default:
                        /home/tf362/MTSv)
  -c CONFIG, --config CONFIG
                        Specify path to config file path, relative to working
                        directory, not required if using default config.
                        (default: mtsv.cfg)
  -lf LOG_FILE, --log_file LOG_FILE
                        Set log file path, absolute or relative to working
                        dir. (default: ./Logs/mtsv_{COMMAND}_{TIMESTAMP}.log)
  -t THREADS, --threads THREADS
                        Number of worker threads to spawn. (default: 4)
```
Provided the `merged.clp` from binning, `mtsv summary` will produce a `signature.txt` and `summary.csv` ouput. 
The `signature.txt` file is in the same format as the `merged.clp` but it only includes queries with signature hits (meaning they aligned to only a single taxid). When `--tax_level` is higher than species, query hits that are specific to specific genus or family are also included (More roll up options are coming soon). `summary.csv` is a
 taxa-centric csv file in the following format (where S1, S2 etc represent the different original input samples or read sets):  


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




# Binning
## Readprep

MTSv assumes that unidentified read fragments/sequences (referred to as "query reads") come in FASTA format and are of uniform length within a given query file. Often one needs to run some quality-control processes and combine several files. If you have a variety of FASTQ files to combine and QC, run `mtsv-readprep`. **We recommend cutting up query reads into 50mers by passing** `--segment 50`.  
For the full list of configurations, see the help message or [Parameters](https://github.com/FofanovLab/MTSv/wiki/Parameters) :

~~~
$ target/release/mtsv-readprep --help
~~~

This will write query reads with headers in the format `R_COUNT1_COUNT2_COUNT3` and so on, where each count corresponds to the number of times that query read was found in each FASTQ file, in the order they were passed as arguments.

## Binning Taxa
`mtsv-binner` is run on each index chunk (created in [Sequence Download and Setup](https://github.com/FofanovLab/MTSv/wiki/Sequence-Download-and-Setup-Quick-Start-Guide) ). Query reads are aligned to each taxa sequence in the chunk and once an alignment is found, the taxon ID is appended to the query sequence's taxon list. In this example, 3 SNPs are tolerated in matches, and 8 threads are used for processing:

~~~
$ target/release/mtsv-binner --edits 3 --threads 8 \
    --index /path/to/chunkN.index \
    --fasta /path/to/prepared_reads.fasta \
    --results /path/to/write/chunkN_results.txt
~~~
**Assuming 50bp query reads, we recommend 3 different parameter configurations for running in fast, efficient/moderate, and sensitive modes.**

| Mode      | `--seed-size` | `--min-seeds` | `--seed-gap` |
|-----------|-----------|----------|----------|
| Fast      | 17        | 5        | 2        |
| Efficient | 14        | 4        | 2        |
| Sensitive | 11        | 3        | 1        |


See the help message or [Parameters](https://github.com/FofanovLab/MTSv/wiki/Parameters) for other options.

### Output

`mtsv-binner` writes results for a single query per line. For example, if a query with the header `R1_0_1` maps to taxon IDs `562`, `9062`, and `100`:

~~~
R1_0_1:562,9062,100
~~~

## Collapsing Chunks

Since each results file from the binner will only represent some of the taxa matches for a given query read, the results from all of the chunked indices are combined, using `mtsv-collapse`, into a single file for further analysis:

~~~
$ target/release/mtsv-collapse /path/to/chunk1_results.txt /path/to/chunk2_results.txt ... \
    --output /path/to/collapsed_results.txt
~~~

Make sure to include all of the chunk files. While the collapser could be run in multiple phases, it's generally much faster to do them all at once.

See the help message or [Parameters](https://github.com/FofanovLab/MTSv/wiki/Parameters) for other options.

## Finding Signature Reads

At this point, you should have a single file which records all of the taxonomic IDs (species, usually) which your query reads have mapped to (within the specified number of edits, that is).

To determine which reads are "signature" for which taxonomic nodes, you'll run the `mtsv-signature` tool. The simplest way to do so (spawning 8 threads):

~~~
$ target/release/mtsv-signature \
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
`collapse_file`: Path to MTSv-collapse output file  
`signature_file`: Path to MTSv-inform output file  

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
`collapse_file`: Path to MTSv-collapse output file  
`signature_file`: Path to MTSv-inform output file  
`reads_fasta`: Path to FASTA file produced from MTSv-readprep  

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



