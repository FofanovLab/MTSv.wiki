# Parameters
- [MTSv Prune](#mtsv-prune)
- [MTSv Chunk](#mtsv-chunk)
- [MTSv Build](#mtsv-build)
- [MTSv Tree Build](#mtsv-tree-build)
- [MTSv Readprep](#mtsv-readprep)
- [MTSv Binning](#mtsv-binning)
- [MTSv Collapse](#mtsv-collapse)
- [MTSv Signature](#mtsv-signature)
- [MTSv Summary](#mtsv-summary)
- [MTSv Extract](#mtsv-extract)

## MTSv Summary
**Required Positional Arguments**  
`project_name`: Provide a prefix that will be used to name all output files.  
`collapse_file`: Path to MTSv-collapse output file  
`signature_file`: Path to MTSv-inform output file  
**Optional Arguments**  
`--out_path`: Directory to write output (Default: ./)  
`--update`: Updates the ncbi taxonomy database by downloading and parsing the latest taxdump.tar.gz file from the NCBI FTP site (via HTTP).  
`--taxdump`: Path to alternative taxdump.tar.gz file.

## MTSv Extract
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
