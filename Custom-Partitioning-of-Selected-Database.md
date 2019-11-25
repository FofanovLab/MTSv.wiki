# Custom Partitioning of Selected Databases
<TODO: Needs an explanation of what this gets you or why you would want to do this>  
<TODO: The values provided for --includedb in step 1 are confusing, can you explain better what each value is doing? does it matter that Chromosome is capitalized in one and not the other? I get that "Complete Genome" needs quotes because it is two words but it looks weird on the command line, can we fix this?>  
<TODO: What is the expected output from running this? Explain what the directory tree should look like for a custom partition and which files they need to provide to use it in main pipeline.>  

### Steps 1a and 1b:
Download database (GenBank, RefSeq Chromosome):
```
 mtsv_setup database --path today --thread 8 --download_only --includedb chromosome "Complete Genome" genbank
```

The following command would build a FASTA datastore using the only RefSeq sequence data with the assembly level of "Complete Genome" downloaded in the previous command using 4 cores.
```
 mtsv_setup database --path today --thread 4 --build_only --includedb Chromosome genbank
```

### Step 2:
The formatting convention used can be thought of as a list of set operations between comma separated TaxIDs to include
and exclude. For example, a Partition of Bacilli (91061) without *B. anthracis* (1392) or *B. cereus* (1396) could be specified
with the string "91061-1396,1392". The "-" denotes the difference set operation and can be left out if no exclusion is
desired.

The following command would build 3 sets of FM-indices using *B. cereus*, *B. anthracis* and a combination of them. Using the
complete genome assemblies with 2 cores.
```
mtsv_setup custom_db --path today --thread 2 --partition 1396 1392 1396,1392 --customdb Chromosome
```

