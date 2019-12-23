# Sample Cluster Config

Generate by running: `mtsv cluster-init`

```
analysis:
  jobname: "analysis"

analysis_figure:
  jobname: "analysis_figure"

analysis_html:
  jobname: "analysis_html"

extract:
  jobname: "extract"

unaligned_queries:
  jobname: "unaligned_queries"
  mem: 8000

wgfast:
  jobname: "wgfast"
  time: "1:00:00"
  mem: 8000

wgfast_draw_tree:
  jobname: "wgfast_draw_tree"

wgfast_fasta_to_fastq:
  jobname: "wgfast_fasta_to_fastq"

wgfast_gzip:
  jobname: "wgfast_gzip"

megahit:
  jobname: "megahit"
  time: "1:00:00"
  mem: 8000

concoct_cut_up:
  jobname: "concoct_cut_up"

concoct_fasta2fastq:
  jobname: "concoct_fasta2fastq"

concoct_make_bam:
  jobname: "concoct_make_bam"

concoct_coverage_table:
  jobname: "concoct_coverage_table"

concoct:
  jobname: "concoct"

concoct_merge:
  jobname: "concoct_merge"

concoct_fasta_bins:
  jobname: "concoct_fasta_bins"
```