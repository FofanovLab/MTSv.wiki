# Default Partitions from a Custom list of flat files

### Step 1:
Acquire a set of Genbank Flatfiles to be process. 

### Step 2:
Mirror the GenBank [Taxonomy FTP](ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/). Only the accession2taxid/ folder and taxdump.tar.gz are required.

### Step 3:
The following command will build a FASTA datastore from a file list of GenBank flat files. The filename of the `ff_list`
will be used to identify the datastore and can used with `--customdb` argument in the `custom_db` command. The arguments
`--build_only`, `--path`, `--taxonomy_path`, and `--ff_list` are required to create the database from a file list. 

```
mtsv_setup database --path today --thread 4 --build_only --taxonomy_path pub/taxonomy/ --ff_list files.txt
```
`Example of Flatfile file list`
- [filelist.txt](filelist.txt) example. The file should contain absolute paths to the desired GenBank Flat files (The flat files maybe ipped
or unzipped).

### Step 4:
Create FM-indexes consisting of default taxonomic partitions described [[ here | MTSv.wiki/Sequence-Download-and-Setup-Quick-Start-Guide#partitions]].
```
mtsv_setup custom_db --path today --thread 4 --customdb files                   
```
### More Examples:

The following command would build 3 fm-indices using B. cereus, B. anthracis and a combination of them. Using the complete genome assemblies with 2 cores. No .txt extension for `--customdb files`
```
mtsv_setup custom_db --path today --thread 2 --partition 1396 1392 1396,1392 --customdb files                   
```
Alternatively, the following command would build all of the partitions listed above with a custom database built from the flat files listed in `files.txt`.
```
mtsv_setup custom_db --path today --thread 2 --customdb files
```