# Custom Partitioning of Selected Databases
### Step 1:
Download database (GenBank, RefSeq Chromosome):
```
 mtsv_setup database --path today --thread 8 --download_only --includedb chromosome "Complete Genome" genbank
```

The following command would build a FASTA datastore using the only RefSeq sequence with the assembly level of "Complete 
Genome" download in the previous command using 4 cores.
```
 mtsv_setup database --path today --thread 4 --build_only --includedb Chromosome genbank
```

### Step 2:
The formatting convention used can be thought of as a list of set operations between comma separated TaxIDs to include
and exclude. For example, a Partition of Bacilli(91061) without B. anthracis(1392) or B. cereus(1396) could be specified
with the string "91061-1396,1392". The "-" denotes the difference set operation and can be left out if no exclusion is
desired.

The following command would build 3 sets of fm-indices using B. cereus, B. anthracis and a combination of them. Using the
complete genome assemblies with 2 cores
```
mtsv_setup custom_db --path today --thread 2 --partition 1396 1392 1396,1392 --customdb Chromosome
```
Alternatively, the following command would build one fm-index using B. cereus and B. anthracis with a custom database
built from a file list of flat files.
```
mtsv_setup custom_db --path today --thread 2 --partition 1396,1392 --customdb chromosome
```
