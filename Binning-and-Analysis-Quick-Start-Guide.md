# Overview
The main MTSv pipeline is run with the `mtsv` command. Which provides a list of the subcommands.
```
$ mtsv
Usage: mtsv [OPTIONS] COMMAND [ARGS]...

Options:
  --version  Show the version and exit.
  --help     Show this message and exit.

Commands:
  init               Initialize new config file with default parameters.
  cluster-init       Initialize new cluster config file.
  pipeline           Run MTSv pipeline from readprep to analyze.
  readprep           QC reads, generate and deduplicate query kmers.
  binning            Alignment-based metagenomic binning.
  summary            Summarize taxa hits.
  analyze            Perform statistical analysis on candidate taxa.
  report             Generate report.
  extract            Extract queries that hit a given taxid.
  extract-unaligned  Extract queries that did not align to any taxa.
  wgfast             SNP typing for strain-level resolution.
  concoct            Alignment-free binning of unaligned queries.
  datastore          Manage datastore of expected value calculations.
```
## Pipeline Commands
1. [Init](#init)
2. [Cluster-init](#cluster-init)
5. [Pipeline](#pipeline)
2. [Readprep](#readprep)
3. [Binning](#binning)
4. [Summary](#summary)
6. [Analyze](#analyze)
1. [Report](#report)
7. [Extract](#extract)
1. [Extract-unaligned](#extract-unaligned)
1. [WGFAST](#wgfast)
1. [Concoct](#concoct)
1. [Datastore](#datastore)


The main MTSv pipeline is running a Snakemake file and most of the commands accept Snakemake options that will be passed to Snakemake. Therefore, it is very helpful to be familiar with the [Snakemake](https://snakemake.readthedocs.io/en/stable/) options and documentation. Also see our [Snakemake Tips](https://github.com/FofanovLab/MTSv/wiki/Snakemake-Tips) for additional help. 


## Init
Typically, a new pipeline run should start with `mtsv init`. This command generates a new config file, pre-filled with default values. **A config file is required to run most of the other commands.**
```
$ mtsv init --help
Usage: mtsv init [OPTIONS] DB_PATH

  Initialize new config file with default parameters. Requires path to
  sequence database config file.

Options:
  -c, --configfile FILENAME  Specify path to write config file.  [default:
                             mtsv.cfg]
  --help                     Show this message and exit.
```

To run the main pipeline you should have already completed the [database download and setup](https://github.com/FofanovLab/MTSv/wiki/Sequence-Download-and-Setup-Quick-Start-Guide). In the download and setup directory, a database config file was generated in the `artifacts` subdirectory. The `init` command requires you to pass the path to the database config file (`DB_PATH`) that is located in the `artifacts` directory (e.g. `/path/to/database/artifacts/genbank.json`) so that it can pre-fill this value in the config.

By default the config will be written in the current working directory as `mtsv.cfg` but a different location can be provided using the `--configfile` option. 

See [sample config](https://github.com/FofanovLab/MTSv/wiki/Sample-Config).

## Cluster Init
Cluster init is only required if you want to run the pipeline using Snakemake's cluster mode. This is recommended if you want to add the jobs to a scheduler on a cluster.
```
$ mtsv cluster-init --help
Usage: mtsv cluster-init [OPTIONS]

  Initialize new cluster config file. Sections for each rule are provided
  with defaults but values should be modified depending on the size of the
  dataset.

Options:
  -c, --configfile FILENAME  Specify path to write cluster config file.
                             [default: cluster.cfg]
  --help                     Show this message and exit.
```

Cluster init creates a yaml config file (default: `cluster.cfg`) with sections for each of the pipeline rules. In this file, resources can be defined for each rule, otherwise the values under `__default__` will be used.

By default, the config will be written in the current working directory as `cluster.cfg` but a different location can be provided using the `--configfile` option.

```
$ head cluster.cfg

  __default__:
    cpus: '{threads}'
    mem: 5000
    log: '{log}.cluster'
    jobname: '{rule}'
    time: "30:00"

  fastp:
    jobname: "fastp"

  readprep:
    jobname: "readprep"

```
The values in curly braces `{}` are pulled from the rules in the Snakefile. So by default,
the maximum number of threads defined for each rule will be the number of cpus requested.

See sample [cluster config](https://github.com/FofanovLab/MTSv/wiki/Sample-Cluster-Config) for complete file.


To run the pipeline in cluster mode (SLURM Example):
```
$ mtsv pipeline --cluster-config cluster.cfg --cluster "sbatch --mem {cluster.mem} --output {cluster.log} --job-name {cluster.jobname} --time {cluster.time} --cpus-per-task {cluster.cpus}"
```
The VALUES in `{cluster.VALUES}` are pulled from the cluster config for each rule, using the default value if it is not provided for the rule.

The cluster config can be modified to include scheduler specific variables. For example, `log: '{log}.cluster_%A'` where the `%A` is the Slurm job id. 

See [Snakemake's Cluster Configuration Guide](https://snakemake.readthedocs.io/en/stable/snakefiles/configuration.html#cluster-configuration) for more information.


## Pipeline
The pipeline command runs the complete pipeline from the Readprep module to the Analyze module (see below for module details). 
Running any of the main pipeline modules on their own (e.g. `readprep`, `binning`, `summary`, or `analyze`) will simply stop the pipeline at that step (by passing `--until MODULE` to Snakemake).

```
$ mtsv pipeline --help
Usage: mtsv pipeline [OPTIONS] [SNAKEMAKE_ARGS]...

  Run MTSv pipeline from readprep to analyze.

  Additional Snakemake parameters should be passed at the command line.

  Runs:

  'snakemake --snakefile SNAKEPATH --configfile CONFIGFILE'

Options:
  -c, --configfile FILENAME  Specify path to write config file.  [required]
  --ignore-changes           Do not check for changes to config parameters.
  --help                     Show this message and exit.
```

**NOTE:** Like most of the main module commands, the pipeline command requires a config file.
Any changes to the config file will force any previously completed steps to be
rerun if they are affected by the parameter changes. This is because MTSv adds
the targets produced by running Snakemake's `--list-params-changes` to each run.
This is important because the analysis step must simulate data using the same
parameters as the binning step and, if these parameters are changed without 
rerunning the binning, the analysis would be incorrect. This can be overridden using the `--ignore-changes` option.

## Readprep
The Readprep module performs quality control on reads using
[fastp](https://github.com/OpenGene/fastp). After QC, it generates equal-sized, non-overlapping kmer queries from the reads.
These queries are deduplicated (while maintaining a record of the number of copies) to reduce the number of redundant alignments.
The final queries are written to a fasta file `queries/{sample}.fasta`.  
**Note: The pipeline does not currently accept gzipped fastq files.**

### Usage
```
$ mtsv readprep --help
Usage: mtsv readprep [OPTIONS] [SNAKEMAKE_ARGS]...

  QC reads, generate and deduplicate query kmers.

  Additional Snakemake parameters should be passed at the command line.

  Runs:

  'snakemake --snakefile SNAKEPATH --configfile CONFIGFILE --until readprep'

Options:
  -c, --configfile FILENAME  Specify path to write config file.  [required]
  --ignore-changes           Do not check for changes to config parameters.
  --help                     Show this message and exit.

```

### Parameters
-----------
- `fastp_params`: Additional parameters to be passed to fastp. `[default: ""]`

Default parameters are used but these are modified by passing
parameters as a string. Run `fastp --help` for options (avoid changing input/output and
 thread parameters as these are handled in the snakemake rule.)
 To bypass QC filtering, use
 `--disable_adapter_trimming --disable_trim_poly_g
 --disable_quality_filtering --disable_length_filtering`.

----------------

- `kmer_size`: Defines the size of the kmers for the queries. `[default: 50]`

-----------

- `fastq_pattern`: The fastq files for processing are found by matching this value. `[default: reads/{sample}_R{pair}_001.fastq]`

The fastq files for processing are found by matching the
the `fastq_pattern` provided in the config file (in Snakemake wildcard
format). The default is `reads/{sample}_R{pair}_001.fastq` and this should work for illumina formatted file names.
The `{sample}` keyword is **REQUIRED** and will be used to name the samples and all output files. The `{pair}` keyword can be used to combine
paired end reads, they will be concatenated after QC and analyzed together. Other keywords and regex can be added
to make sample names more specific.
See [Snakemake documentation](https://snakemake.readthedocs.io/en/stable/snakefiles/rules.html#wildcards)
for wildcard constraints.


#### Examples of Patterns

For file `myreads/HUMAN-Blank_S3_R1_001.fq` the pattern `myreads/HUMAN-{sample}_R{pair}.fq` will
name this sample `Blank_S3`. If an R2 file with the
same pattern exists in the same directory, they will be combined
into the same sample.

The pattern `myreads/{sample}.fq` will name this sample
`HUMAN-Blank_S3_R1_001` and any R2 file in the same directory will
be run separately as sample `HUMAN-Blank_S3_R2_001`.

#### Advanced Regex Example
For files `myreads/HUMAN-Blank-xx-xx-xxx-xxxx-xxx-xx_S1_R1_001.fastq` and
`myreads/HUMAN-Sample1-xx-xx-xxx-xxxx-xxx-xx_S2_R1_001.fastq`, where the
`x`'s represent values that are unique to each sample and you do not
want them included in the sample name, you can use regex and/or a
throwaway keyword.
The pattern
`myreads/{sample,\w+-\w+}-{remove}_R{pair}_001.fastq` would work
for this example, resulting in sample names `HUMAN-Blank` and
`HUMAN-Sample1`.
The throwaway keyword, `{remove}`, is ignored and not included in the sample
name. The regex following the comma in the `{sample}` wildcard helps
constrain the name used for sample.

----------

### Output
The QC'ed reads will be written to `qc_reads/{sample}_qc.fastq` and the fastp report will be written to `qc_reads/{sample}_qc.html`.

The query fastas will be written to `queries/{sample}.fasta`. These contain the query sequences with headers in the format `>R1_10` where `R1` is a unique identifier for the query and `10` is the number of times the query sequence appeared in the reads. 


## Binning
The binning module aligns the queries to each of the MG-index files in the sequence database created in [Sequence Download and Setup](https://github.com/FofanovLab/MTSv/wiki/Sequence-Download-and-Setup-Quick-Start-Guide). The binner uses an FM-index assisted q-gram filter followed by SIMD accelerated Smith-Waterman alignment with optimizations for metagenomic binning. Many sequence aligners like Bowtie2 were designed to find all high-quality alignments within a reference sequence but this can be slow when using a large sequence database as the reference. For metagenomic binning, it is enough to know that there is at least one alignment to a given taxid, without knowing where the alignment occurs or how many alignments there are. Therefore, the MTSv MG-index organizes FM-indices by taxid and the binning algorithm stops searching for alignments within the FM-index as soon as one sufficient alignment (one that passes the threshold for number of mismatches) is found for the taxid. This significantly speeds up the alignment-based binning.

### Usage
```
$ mtsv binning --help
Usage: mtsv binning [OPTIONS] [SNAKEMAKE_ARGS]...

  Alignment-based metagenomic binning.

  Additional Snakemake parameters should be passed at the command line.

  Runs:

  'snakemake --snakefile SNAKEPATH --configfile CONFIGFILE --until collapse'

Options:
  -c, --configfile FILENAME  Specify path to write config file.  [required]
  --ignore-changes           Do not check for changes to config parameters.
  --help                     Show this message and exit.
```


### Parameters
----------
- `database_config`: The binning module runs the queries agains each of the MG-index files indicated in the database config file (e.g. `artifacts/genbank.json`).

This value is added to the config file when running `mtsv init`.

-----------
- `edits`: Edit distance to tolerate in matched reference sites. `[Default: 3]`

Only full alignments with `edits` or fewer mismatches will be considered a valid alignment.

----------
- `binning_mode`: Sets seed-based alignment parameters to a recommended preset mode `[Default: efficient]`

For `fast` (more misses, fast runtime), `efficient` (med misses, med runtime),
or `sensitive` (few misses, slow) runs, these modes set values for `seed_size`, `min_seeds`, and `seed_gap` to the following values:

| Mode      | `seed_size` | `min_seeds` | `seed_gap` |
|-----------|-----------|----------|----------|
| Fast      | 17        | 5        | 2        |
| Efficient | 14        | 4        | 2        |
| Sensitive | 11        | 3        | 1        |

*These values were established from running simulations with 50bp queries.*

Adding values for `seed_size`, `min_seeds`, or `seed_gap` in the
config file will override these settings.

--------
- `seed_size`: Inital exact match query size. `[Default: 14]`

--------
- `min_seeds`: Minimum number of seeds to perform alignment of a candidate site. `[Default: 4]`

---------
- `seed_gap`: Gap between seeds used for initial exact match. `[Default: 2]`

----------------

### Output
A temporary binning file is produce for each sample and for each MG-Index in `binning/sample_{sample}_index_{index}.bn`. Once all of the binning is complete, the files are merged together into a single file for each sample: `binning/{sample}_merged.clp`.
In these files, each line is formatted as `R1_1:562,9062,100`, where `R1_1` is the unique query id and count and the values after the colon are the species-level taxids where this query aligned. 


## Summary
The Summary module provides a table of total hits for each taxid within a sample.

### Usage

```
$ mtsv summary --help
Usage: mtsv summary [OPTIONS] [SNAKEMAKE_ARGS]...

  Summarize taxa hits.

  Additional Snakemake parameters should be passed at the command line.

  Runs:

  'snakemake --snakefile SNAKEPATH --configfile CONFIGFILE --until summary'

Options:
  -c, --configfile FILENAME  Specify path to write config file.  [required]
  --ignore-changes           Do not check for changes to config parameters.
  --help                     Show this message and exit.
```

### Output
The summary table for each sample is written to: `results/{sample}_raw_summary.csv`.


The table includes raw counts for the number of query hits for taxa at taxonomic levels: species, genus, family, order, class, phylum, and superkingdom. All taxids with query hits are included in the table. Note: Some queries are filtered out if they have more than `max_taxa_per_query [Default:200]` hits. 

The headers are:

|taxid|scientific_name|level|total|unique|signature|unique_signature|weighted_support|unique_weighted_support|superkingdom|phylum|class|order|family|genus|species|
------|-------|-------|-----|----|-----|-----|----|----|-----|-----|----|-----|-----|-----|-----|


- **Total** is the total number of queries that aligned to a taxid multiplied by the number of times the query appeared in the reads.
- **Unique** is the number of *unique* queries that aligned to a taxid.
- **Signature** is the number of queries that aligned *only* to this taxid multiplied by the number of times the query appeared in the reads.
- **Unique_Signature** is the number of *unique* queries that aligned *only* to this taxid.
- **Weighted_Support** is the number of queries that aligned to a taxid, inversely weighted by the total number of taxids that the query aligned to. This is multiplied by the number of times the query appeared in the reads (∑1 ⁄ Ntaxa⋅Ncopies).
- **Unique_Weighted_Support** is the number of *unique* queries that aligned to a taxid, inversely weighted by the total number of taxids that query aligned to (∑1 ⁄ Ntaxa).

The remaining columns indicate the full lineage for the taxid. 

**Note:** For complex samples, this step can be memory intensive. This is because lineage information is stored for each taxid hit in the sample. The amount of memory required to process the complex samples can be mediated by modifying the `max_taxa_per_query` parameter. This parameter tells MTSv to ignore queries that have more than `max_taxa_per_query` hits. This prevents queries that align to a very high number of taxids from polluting the space with taxids that are unlikely to be informative, in terms of signature hits. The `max_taxa_per_query` parameter is not in the config file by default but can be added. The default value is 200.
 
## Analyze
The Analyze module runs a statistical analysis on candidate taxa. The analysis compares the difference between expected and observed values for the ratio of unique signature hits to total unique hits. The expected values are calculated by randomly sampling kmers from the sequence database for a candidate taxa. The queries are then run through the binning process (using the same parameters as the observed sample data) to calculate the ratio. *It is very important that the observed and expected values are calculated using the exact same parameters and sequence database because the number of signature hits can fluctuate a lot depending on these settings.* This is why MTSv ensures that changes to the config file will trigger a rerun of affected upstream steps.
The statistical analysis is only performed for species and genus level.

### Usage

```
$ mtsv analyze --help
Usage: mtsv analyze [OPTIONS] [SNAKEMAKE_ARGS]...

  Perform statistical analysis on candidate taxa.

  Additional Snakemake parameters should be passed at the command line.

  Runs:

  'snakemake --snakefile SNAKEPATH --configfile CONFIGFILE'

Options:
  -c, --configfile FILENAME  Specify path to write config file.  [required]
  --ignore-changes           Do not check for changes to config parameters.
  --help                     Show this message and exit.
```

### Parameters
-----
- `filter_rule`: A rule for filtering candidate taxa. `[Choices: top, min, quant, and in, Default: min]`

Because it is not practical to run the analysis on all of the taxa with query hits in the summary table, taxa with low support are filtered out before running the analysis step. This is usually based on the number of signature hits. A taxid with a large number of signature hits (queries that align only to this taxid) is a strong indicator that it is present in the sample and should be a candidate for analysis. Candidates are selected at the species level. There are four different ways that the candidates can be selected.

  - `top` returns the taxa with the `filter_value` highest values in the `filter_column` column of the summary table.
  - `min` returns taxa that have values higher than `filter_value` in the `filter_column` column of the summary table.
  - `quant` returns taxa in the `filter_value` quantile for values in the `filter_column` column of the summary table.
  - `in` returns only taxa in a list of taxa provided for `filter_value` (only species-level taxids should be provided).

----
- `filter_value`: The value used to filter candidates. `[Default: 200]`

For `top` this is the number of top candidates to select, for `min` this is the minimum cutoff for the `FILTER_VALUE`, for `quant` this is the quantile to select, and for `in` this should be a list of taxids to select.

----
- `filter_column`: The column of the summary table to use in the filter. `[Choices: unique_signature, signature, total,  
unique, weighted_support, unique_weighted_support, taxid, Default: unique_signature]`

-----
- `datastore`: The path to the datastore that should be used for retrieving and storing expected values. `[Default: ~/.mtsv/expected_datastore.hdf5]`

Because the whole binning process has to be run again for each candidate taxa, it can be very time consuming. Therefore, the expected value calculations are stored in an HDF5 datastore to be used in future runs (that use the same binning parameters and sequence database.) 
The same datastore should be used for every run to avoid having to recalculate the values. The same datastore can be shared among multiple users if they have write access to the file.

---
- `sample_n_kmers`: The number of kmers to sample from the sequence database for each candidate species. `[Default: 100,000]`

---
- `alpha`: The alpha cutoff for statistical analysis `[Default: 0.05]`

---
- `h`: Cohen's H effect size used to define the equivalence bounds for the equivalence hypothesis test. `[Default: 0.5]`

---
- `figure_kwargs`: A Seaborn clustermap is generated for the taxa that pass the analysis. Keyword arguments can be passed (as a dictionary) to adjust the figure parameters (e.g. `{'figsize': (10,10)}`). `[Default: {}]`

The heatmap shows the statistically significant taxids across all samples. Significant genus-level taxids are only shown if none of the species in the genus are significant. The abundance is an estimate of average coverage using the ratio of `Unique_Hits`/`Unique_Signature_Hits` (see Output section below for definition). User provided keyword arguments can change the clustering method and the standardization, otherwise Seaborn Clustermap defaults are used. A the raw heatmap data is also provided (`results/heatmap_data.csv`) so that it can easily be exported to external visualization tools. 

See [Seaborn Documentation](https://seaborn.pydata.org/generated/seaborn.clustermap.html) for more options.

---

### Output
The analysis table for each sample is written to: `results/{sample}_analysis.csv`.
The table includes data for any taxid that has at least one unique signature hit. For taxids that pass the user-defined filter-parameters (and for taxids that have expected values calculated from previous runs), there will be additional information showing the outcome of the statistical analysis. 

The analysis shows the results of an [equivalence hypothesis test](https://en.wikipedia.org/wiki/Equivalence_test) 
(TOST: two-one-sided t-tests) for each candidate taxid (at the species and genus level). The equivalence test compares the difference (Δ) between the **expected** and **observed** ratio of **unique signature hits** to **total unique hits**.
The **expected** values are calculated by simulating and running queries (N = `sample_n_kmers`) using sequences in the provided sequence database for each candidate taxid.
Approximately 10% of the queries for each species is used to update the expected value at the genus level (a simple bloom filter is used to avoid double counting the same query). 

The TOST procedure defines an upper (ΔU) and lower (–ΔL) equivalence bound that is based on the smallest effect size
of interest (using the user-provided Cohen's `h` parameter). Two composite **null hypotheses** are tested: 
H_01: Δ ≤ –ΔL and H_02: Δ ≥ ΔU. When both of these one-sided tests can be statistically rejected,
we can conclude that –ΔL < Δ < ΔU or that the difference between the expected and observed values are close enough (based on the provided effect size) to be practically equivalent.

ΔU = p_exp - Sin((h - (2 ArcSin(Sqrt(p_exp))))/ -2)^2  
ΔL = p_exp - Sin((h + (2 ArcSin(Sqrt(p_exp))))/ 2)^2

#### Analysis Column Definitions
- **Total_Hits** is the total number of queries that aligned to a taxid multiplied by the number of times the query appeared in the reads.
- **Unique_Hits** is the number of *unique* queries that aligned to a taxid.
- **Signature_Hits** is the number of queries that aligned *only* to this taxid multiplied by the number of times the query appeared in the reads.
- **Unique_Signature_Hits** is the number of *unique* queries that aligned *only* to this taxid.
- **Weighted_Support** is the number of queries that aligned to a taxid, inversely weighted by the total number of taxids that the query aligned to. This is multiplied by the number of times the query appeared in the reads (∑1 ⁄ Ntaxa⋅Ncopies).
- **Unique_Weighted_Support** is the number of *unique* queries that aligned to a taxid, inversely weighted by the total number of taxids that query aligned to (∑1 ⁄ Ntaxa).
- **Exp_Unique_Hits** is the number of *unique simulated* queries that aligned to the taxid.
- **Exp_Unique_Signature_Hits** is the number of *unique simulated* queries that aligned to *only* this taxid.
- **Exp_Prop(USH/UH)** is the ratio of Exp_Unique_Signature_Hits/Exp_Unique_Hits.
- **Obs_Prop(USH/UH)** is the observed Unique_Signature_Hits/Unique_Hits from the sample.
- **P_value** is the p-value calculated in the equivalence TOST.
- **Significance** indicates whether the p-value is statistically significant based on user specified `alpha`.
- **User_Filter** shows whether the taxid passed the user specified filter parameters.


## Report
The report module generates a Snakemake report that compiles the output of MTSv modules in an html page. By default, the report is written to `results/report.html` but the output file can be overwritten using the `--report` option. 

**NOTE:** If a large number of samples were run together, you may have difficulty loading the report. If this occurs you can run the report individually for different samples by adding a `samples` value in the config file and providing a smaller list of sample names, `samples: ['sample1', 'sample2']`.

### Usage
```
mtsv report --help
Usage: mtsv report [OPTIONS] [SNAKEMAKE_ARGS]...

  Generate report.

  Additional Snakemake parameters should be passed at the command line.

  Runs:

  'snakemake --snakefile SNAKEPATH --configfile CONFIGFILE --report
  results/report.html'

Options:
  -c, --configfile FILENAME  Specify path to write config file.  [required]
  --report FILE              Path to write report
  --help                     Show this message and exit.
```


## Extract
The extract module extracts all queries that aligned to a given taxid. 

### Usage

```
$ mtsv extract --help
Usage: mtsv extract [OPTIONS] [SNAKEMAKE_ARGS]...

  Extract queries that hit a given taxid.

  Additional Snakemake parameters should be passed at the command line.

  Runs:

  'snakemake --snakefile SNAKEPATH --configfile CONFIGFILE -R extract
  --config run_extract=True CONFIG'

Options:
  -c, --configfile FILENAME  Specify path to write config file.  [required]
  --ignore-changes           Do not check for changes to config parameters.
  --help                     Show this message and exit.

```
### Parameters

----------------
- `extract_taxids`: A list of taxids to extract can be provided in the config file. `[Default: []]`

----------------

### Output

The fasta files are written to `extracted_queries/{sample}_taxid_{taxa}.fasta`


## Extract Unaligned
The extract-unaligned module extracts queries that did not align to any taxids in the database.

### Usage
```
$ mtsv extract-unaligned --help
Usage: mtsv extract-unaligned [OPTIONS] [SNAKEMAKE_ARGS]...

  Extract queries that did not align to any taxa.

  Additional Snakemake parameters should be passed at the command line.

  Runs:

  'snakemake --snakefile SNAKEPATH --configfile CONFIGFILE -R
  unaligned_queries --config run_extract_unaligned=True CONFIG'

Options:
  -c, --configfile FILENAME  Specify path to write config file.  [required]
  --ignore-changes           Do not check for changes to config parameters.
  --help                     Show this message and exit.
```

### Output
The fasta files are written to `unaligned_queries/{sample}_unaligned.fasta`.

## WGFAST
The WGFAST extension is used to place a species found in the sample in the context of known strains for that species. It is generally used to provide strain-level placement of well-studied pathogen species. WGFAST preforms SNP typing on queries that aligned to the target species and places them in an established SNP matrix with known strains. RAxML is used to provide evolutionary placement of the unknown strain.

A WGFAST Reference directory must be created for each taxid. The WGFAST Reference directory includes SNP information for known strains for the species. These can be generated using the `wgfastdb` command. Run `wgfastdb --help` or see the [README](https://github.com/FofanovLab/wgfast) for more information. 

### Usage
```
$ mtsv wgfast --help
Usage: mtsv wgfast [OPTIONS] [SNAKEMAKE_ARGS]...

  SNP typing for strain-level resolution.

  Additional Snakemake parameters should be passed at the command line.

  Runs:

  'snakemake --snakefile SNAKEPATH --configfile CONFIGFILE -R wgfast
  --config run_wgfast=True CONFIG'

Options:
  -c, --configfile FILENAME  Specify path to write config file.  [required]
  --ignore-changes           Do not check for changes to config parameters.
  --help                     Show this message and exit.
```
### Parameters

---
- `wgfast_taxids`: List of species-level taxids to run. `[Default: []]`

---
- `wgfast_reference_dirs`: List of WGFAST Reference directories that correspond to each taxid in `wgfast_taxids`. `[Default: []]`

Use `wgfastdb` to setup reference directories for taxids. Run `wgfastdb --help` or see the [README](https://github.com/FofanovLab/wgfast) for more information.

---

- `wgfast_params`: Additional parameters to pass to WGFAST. `[Default: ""]`

Default [WGFAST](https://github.com/jasonsahl/wgfast) parameters are used but they can be modified
by passing options as a string. Run `wgfast --help` for options (avoid changing input/output and thread parameters as these are handled in the Snakemake rule.

---

### Output
The output files produced by WGFAST include:
- A nexus tree file (`wgfast/{sample}_taxid_{taxa}_transformed.tree`) of the strains (part of the WGFAST reference directory) with the unknowns in the sample placed.
- A newick tree file (`wgfast/{sample}_taxid_{taxa}_transformed.newick`).
- A basic tree figure (`wgfast/{sample}_taxid_{taxa}_transformed.png`).
- A [NASP](https://github.com/TGenNorth/NASP) SNP matrix (`wgfast/{sample}_taxid_{taxa_nasp_matrix.with_unknowns.txt`) with SNPS from the sample added.
- The patristic distances (`wgfast/{sample}_taxid_{taxa}_all_patristic_distances.txt`)
 

## Concoct
The concoct extension module performs alignment-free binning on queries that did not align to any of the taxids in the database. This module is important when trying to identify if species are present that are not included in the database. This module extracts the unaligned queries and assembles then into contigs using [MEGAHIT](https://github.com/voutcn/megahit). The [Concoct pipeline](https://github.com/BinPro/CONCOCT) is then used to bin the contigs.

### Usage
```
$ mtsv concoct --help
Usage: mtsv concoct [OPTIONS] [SNAKEMAKE_ARGS]...

  Alignment-free binning of unaligned queries.

  Additional Snakemake parameters should be passed at the command line.

  Runs:

  'snakemake --snakefile SNAKEPATH --configfile CONFIGFILE -R fasta_bins
  --config run_concoct=True CONFIG'

Options:
  -c, --configfile FILENAME  Specify path to write config file.  [required]
  --ignore-changes           Do not check for changes to config parameters.
  --help                     Show this message and exit.
```

### Parameters

---
- `megahit_params`: Additional parameters to send to megahit `[Default: ""]`

The queries are assembled using [MEGAHIT](https://github.com/voutcn/megahit). Default parameters are
used but parameters can be modified by passing them as a string.
Run `megahit --help` for options (avoid changing input/output and thread
parameters as these are handled in the Snakemake rule.)

----
- `cutup_params`: Additional parameters to send to Concoct's `cut_up_fasta.py` `[Default: ""]`

[Concoct](https://github.com/BinPro/CONCOCT) cuts up contigs that are over a certain length. Default parameters are used but parameters can be modified by passing them as a string.
Run `cut_up_fasta.py --help` for options (avoid changing input/output and thread parameters as these are handled in the Snakemake rule.)

----
- `bwa_params`: Additional parameters to send to BWA. `[Default: ""]`

Queries are mapped to the contigs using [BWA](https://github.com/lh3/bwa). Default parameters are used but parameters can be modified by passing them as a string. Run `bwa mem` for options (avoid changing input/output and thread parameters as these are handled in the Snakemake rule.)

----
- `concoct_params`: Additional parameters to send to Concoct binner. `[Default: ""]`

[Concoct](https://github.com/BinPro/CONCOCT) clusters contigs using nucleotide composition and coverage data across multiple samples (NOTE: currently our pipeline runs samples separately). Default parameters are used but parameters can be modified by passing them as a string. Run `concoct --help` for options (avoid changing input/output and thread parameters as these are handled in the Snakemake rule.) 

---

### Output
The final output of the concoct module is a series of fasta files located at `alignment_free_binning/concoct_{sample}/fasta_bins`. Each fasta file contains the contig sequences that clustered together and the number of files is the number of different clusters. The intermediate files for each sample are retained under `alignment_free_binning/concoct_{sample}`.

## Datastore

The datastore stores the expected values calculated in each analysis run. 
Because the binning process has to be run again for each candidate taxa during the analysis step, it can be very time consuming. Therefore, the expected value calculations are stored in an HDF5 datastore to be used in future runs.  
To save processing time, expected values from previous runs (that had the same binning parameters and sequence database as the current run) are used instead of running a new simulation. 

The values are stored in a table located along a path that indicates the sequence database and the binning parameters that were used to generate the data. For example, `01ac91784773550cb3dbcdda3c15f96f-50-4-14-2-4` (`HASH-Kmer_size-Edits-Seed_Size-Seed_Gap-Min_Seeds`). `HASH` is a hash of the sequence database json file and helps ensure that the same sequence database is used. 

Expected values for each species-level taxid are added directly to the appropriate table when they are calculated. A subset of the simulated queries (~10%) are used to update the expected value for the genus level. A simple bloom filter (size of 500,000, with one hash function) is used at the genus level to ensure that queries are not double counted. Once the bloom filter is full for a particular genus, the expected value for the genus will be finalized and no longer updated and the bloom filter will be deleted from the datastore. This approach helps ensure that over time, a number of different species within a genus will contribute to the expected value estimate. However, this does mean that the expected value estimate at the genus level can vary run to run before it is finalized. If you only want the species in the current run to contribute to the genus estimate, you should provide a path to a new datastore in the config file instead of using any existing datastore. 

The datastore module helps manage the datastore. The command requires the path to the datastore to be provided. The `--listing` option outputs a table that shows the path to all of the current data tables along with the sequence database config file used to generate the data, the creation date, the last accessed date, and the approximate size (the uncompressed size is provided, but the HDF5 store is compressed when saved). The `--remove` option allows a provided data table to be deleted from the datastore. The key in the first column of the `--listing` table should be provided for the `--remove` option (e.g. `01ac91784773550cb3dbcdda3c15f96f-50-4-14-2-4`).
Data tables should only be deleted if (1) you do wish to recalculate all expected values for a certain combination of binning settings or (2) you have downloaded and updated the sequence database and don't want to keep data tables from the old database (the `--listing` command can be used to identify which sequence database was used to create each data table).

### Usage
```
mtsv datastore --help
Usage: mtsv datastore [OPTIONS] DATASTORE

  Manage datastore of expected value calculations.

Options:
  -ls, --listing      List the datasets in the datastore and approximate size
  -rm, --remove TEXT  Remove dataset from datastore (pass ID shown using
                      --listing option)
  --help              Show this message and exit.
```

### Output
```
$ mtsv datastore -ls /path/to/datastore/.mtsv/expected_datastore.hdf5 
                                                                   Artifact File                         Creation Date               Last Accessed         Size (bytes)
HASH-Kmer_size-Edits-Seed_Size-Seed_Gap-Min_Seeds                                                                                                                      
01ac91784773550cb3dbcdda3c15f96f-50-4-14-2-4       /path/to/sequence/database/complete_genome.json  2019-12-04 10:43:26.718835  2019-12-05 16:19:07.027905     5000120 
```