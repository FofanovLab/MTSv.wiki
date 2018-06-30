# Activate the environment that was setup in [Installation](https://github.com/FofanovLab/MTSv/wiki/Installation)
```
conda activate [ENV_NAME]
```

# Quick Start
The oneclick option will run the download, sequence decompression/parsing, sequence partitioning and fm-index building using default options. If the '--path' is not specified a folder with current date will be created in the working directory. The '--thread' option can be used to specific the total cores available 
```
mtsv_setup oneclick
```

# Processing Steps
1. database 
   * download NCBI GenBank FlatFiles 
   * FASTA datastore creation
2. custom_db
   * Partition FASTA by TaxID
   * Chunk FASTA into 2GB files
   * Build FM-Indices
* Oneclick performs the above steps with default settings. User definable options explained below.

The default files downloaded are the latest [GenBank Release](https://www.ncbi.nlm.nih.gov/genbank/release/) and genome assemblies from GenBank/RefSeq given the assembly_level of Complete Genome, Chromosome and Scaffold. Future development will allow for selective download of these databases. The files needed to build the NCBI Taxonomy are also downloaded.
# Commands
## database 
The database command performs the download and building of a FASTA datastore. The available optional commands are:
   * --path &nbsp;&nbsp;&nbsp;&nbsp; specify the location of directory to be built [default: Creates a folder of current date in working directory]
   * --includedb &nbsp;&nbsp;&nbsp;&nbsp; list of sequence sources to download [default contains "genbank", "Complete Genome", "Chromosome", "Scaffold"]
       - The respective FASTA datastores will be roughly 250GB, 90GB, 500GB, 2TB
   * --download_only &nbsp;&nbsp;&nbsp;&nbsp; Only performs the downloading on required files
   * --build_only &nbsp;&nbsp;&nbsp;&nbsp; Requires a path created using download_only. Build FASTA datastores
