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
Most of the commands in the pipeline will run a snakemake file and therefore accept most snakemake commands (except for `--config` or `-c` and `--configfile`) in addition to the commands listed. See our [Snakemake Tips](https://github.com/FofanovLab/MTSv/wiki/Snakemake-Tips) or the [Snakemake Documentation](https://snakemake.readthedocs.io/en/stable/executable.html) for more details.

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
New read datasets should first be passed to `mtsv readprep`. This step generates query sequences that are all the same length from the reads. Readprep also combines queries from multiple FASTQ files into a single FASTA formatted file of deduplicated query sequences (Read quality control is coming soon, but for now, ensure that the reads have been run through any necessary quality control steps before submitting to `mtsv readprep`). 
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
The paths to the FASTQ files are required and can contain wildcards at the command line and in the config file. The output FASTA file will be placed, by default, into `QueryFasta/queries.fasta` in the provided working directory. There are currently 2 different trim modes: (1) `--lcd` which takes the first N bases of each read where N is determined by the smallest read in all of the read sets provided and (2) `--segment` which chops each read into as many `--kmer` sized segments as are available given the read's length. The output will contain query reads with headers in the format `R_COUNT1_COUNT2_COUNT3`, where each count corresponds to the number of times that query read was found in each FASTQ file, in the order they were passed as arguments.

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

## Pipeline
Each of the previous commands (`readprep`, `binning`, `summary`) represent good checkpoints in the pipeline where the output can be fed into the next step, using different parameters, with out having to start at the beginning. Alternatively, the `mtsv pipeline` allows all three of these steps to be run with one command. 

## Analyze
`mtsv analyze` runs statistical analysis on the summary output. This analysis first finds the expected proportion of [unique signature hits]/[total unique hits] for each of the candidate taxa. First, candidate taxa are identified from the `summary.csv` file and include any taxa that had greater than `signature_cutoff` unique signature hits. The sequence data for each candidate taxa is pulled from the sequence database and `n_kmers` kmers are randomly drawn to represent a query set. The size of the kmer is determined by the size of the query sequences used to generate the `summary.csv` file. These queries are then passed through the pipeline again > `binning` > `summary`, using the same parameters as the original run. From the summary output, the expected ratio is calculated for each candidate taxa and compared to the ratio in the actual dataset. The difference between the expected and observed values are reported as a p-value and Cohen's h in the `analysis.csv` file.
```
$ mtsv analyze --help
usage: mtsv analyze [-h] [--analysis_file ANALYSIS_FILE]
                    [--summary_file SUMMARY_FILE] [--n_kmers N_KMERS]
                    [--signature_cutoff SIGNATURE_CUTOFF]
                    [--can_taxa_list CAN_TAXA_LIST]
                    [--use_database USE_DATABASE] [-wd WORKING_DIR]
                    [-c CONFIG] [-lf LOG_FILE] [-t THREADS]

Additional Snakemake commands may also be provided

optional arguments:
  -h, --help            show this help message and exit
  --analysis_file ANALYSIS_FILE
                        File to write output. (default:
                        ./Analysis/analysis.csv)
  --summary_file SUMMARY_FILE
                        Path to summary output (default:
                        ./Summary/summary.csv)
  --n_kmers N_KMERS     Up to N_KMERS random kmers will be generated for each
                        of the candidate taxa. These will be used to estimate
                        expected values. (default: 100000)
  --signature_cutoff SIGNATURE_CUTOFF
                        Run analysis only for taxa with unique signature hits
                        that are greater than SIGNATURE_CUTOFF. (default: 20)
  --can_taxa_list CAN_TAXA_LIST
                        Provide a custom list of candidate taxa instead of
                        calculating candidates based SIGNATURE_CUTOFF of
                        unique signature hits. Should be a file with taxids
                        listed in a single column.
  --use_database USE_DATABASE
                        If (T)rue, use previously calculated expected values
                        where available. If (F)alse, all expected values will
                        be recalculated and used to update the database.
                        (default: T)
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
An expected value flat database is built up from each analysis run (per user) to save previously calculated expected values so that they do not have to be calculated again. This database includes all of the parameters that were used to generate the expected value and they will only be used when the parameters match those of the current run. By default, values from this database will be inserted for candidate taxa when they are available, if you wish to avoid using these stored values or want to recalculate them, pass `--use_database F`.  

Passing a file to `--can_taxa_list` allows you to customize the taxa that are used in the analysis. These taxa will be used instead of the taxa retrieved from the `summary.csv` file that meet the `--signature_cutoff`. Currently, `analyze` will only run for species level taxa. 
## Extract
`mtsv extract` extracts all queries that aligned to a given taxa for use in other downstream analyses. `extract` takes in a `merged.clp` file and for each taxid in `taxids` produces an FASTA file with all the queries that aligned to that taxid. By default, the FASTA will contain queries from all of the samples but the samples can be split up by passing `--by_sample T`. By default, any descendants of the provided taxid will be included in the search but if you want only exact matches to the taxid, pass `--descendants F`. 
```
mtsv extract --help
usage: mtsv extract [-h] [--extract_path EXTRACT_PATH] --taxids TAXIDS
                    [TAXIDS ...] [--merge_file MERGE_FILE]
                    [--by_sample BY_SAMPLE] [--descendants DESCENDANTS]
                    [-wd WORKING_DIR] [-c CONFIG] [-lf LOG_FILE] [-t THREADS]

Additional Snakemake commands may also be provided

optional arguments:
  -h, --help            show this help message and exit
  --extract_path EXTRACT_PATH
                        Directory to place extracted reads. (default:
                        ./Extracted_Reads/)
  --taxids TAXIDS [TAXIDS ...]
                        List of species to extract. (Space separated).
                        [REQUIRED]
  --merge_file MERGE_FILE
                        Merged binning output file. (default:
                        ./Binning/merged.clp)
  --by_sample BY_SAMPLE
                        Further breakdown extracted queries by sample.
                        (default: F)
  --descendants DESCENDANTS
                        Include all descendant taxa in extracted queries.
                        Queries are extracted before roll up, so by default,
                        descendant taxa will be included in search if a higher
                        level taxid is provided. If False, only exact matches
                        to taxid will be returned and likely no matches to
                        higher level taxids will be found. (default: T)
  -wd WORKING_DIR, --working_dir WORKING_DIR
                        Specify working directory to place output. (default:
                        /scratch/tf362/mtsv_test/bact_test/Binning/Ratios)
  -c CONFIG, --config CONFIG
                        Specify path to config file path, relative to working
                        directory, not required if using default config.
  -lf LOG_FILE, --log_file LOG_FILE
                        Set log file path, absolute or relative to working
                        dir. (default: ./Logs/mtsv_{COMMAND}_{TIMESTAMP}.log)
  -t THREADS, --threads THREADS
                        Number of worker threads to spawn. (default: 4)

```

