# Important Run Arguments
All of the following arguments are important for any ViReflow run and must be specified by the user.

## Run ID
Using the `-id/--run_id` argument, the user must specify a unique identifier for this run of the workflow. The run ID must only contain symbols from the alphabet `A-Z`, `a-z`, `0-9`, `.`, `-`, and `_`.

## Destination
Using the `-d/--destination` argument, the user must specify the destination folder for the results of the workflow run on this sample. The destination must be an `s3` path (e.g. `s3://my_s3_bucket/my_output_folder/`).

## Reference Genome Sequence (FASTA)
Using the `-rf/--reference_fasta` argument, the user must specify the viral reference genome sequence (FASTA format) to use in this analysis. The user can specify an `s3`/`http`/`https`/`ftp` path (e.g. `s3://my_s3_bucket/reference.fas`), or alternatively, the user can specify a GenBank accession number (e.g. `NC_045512.2`), and ViReflow will download the reference genome automatically.

## Reference Genome Annotation (GFF)
Using the `-rg/--reference_gff` argument, the user must specify the viral genome annotation (GFF3 format) to use in this analysis. The user must specify an `s3`/`http`/`https`/`ftp` path (e.g. `s3://my_s3_bucket/reference.gff`).

## Primer Coordinates (BED)
Using the `-p/--primer_bed` argument, the user must specify the primer coordinates file (BED format) to use in this analysis. The user must specify an `s3`/`http`/`https`/`ftp` path (e.g. `s3://my_s3_bucket/reference.bed`).

## Output Reflow Run File (RF)
Using the `-o/--output` argument, the user can optionally specify the local file path to which ViReflow should write the output ReFlow workflow file for this analysis. If an output file path is not provided (i.e., the `-o/--output` argument is not used), ViReflow will print the contents of the output ReFlow workflow file to standard output.

# Optional Run Arguments
All of the following arguments are important for any ViReflow run, but default values are used automatically unless specified by the user.

## Number of Threads
Using the `-t/--threads` argument, the user can optionally specify the maximum number of threads to be used by any tool in the run. Because some tools only support single-threaded execution, and because ViReflow can execute thousands of runs simultaneously, we recommend using the default value of 1 thread (per sample), and instead use ViReflow to parallelize *across* samples (e.g. thousands of samples running simultaneously, each with 1 thread).

## Compression Level
Using the `-cl/--compression_level` argument, the user can optionally specify the compression level of the `gzip` command that will compress the output archive: as you increase from 1 to 9, compression gets better (i.e., compressed file size decreases), but runtime increases. Because this final compression step is quite fast in comparison to the rest of the pipeline, we generally recommend using the default value of 9 to get the best output compression without a noticeable increase in runtime.

## Mapped Read Cap
Using the `--mapped_read_cap` argument, the user can optionally specify the maximum number of successfully-mapped reads. The moment this number is hit, read mapping will abruptly terminate, and the remaining reads will not be mapped (nor passed on to the later steps of the pipeline). If this maximum number of successfully-mapped reads is lower than this cap, all reads will be used (i.e., this argument will do nothing). By default, no mapped read cap is used (i.e., all input reads are processed), but if a sequencing experiment yielded significantly higher depth than needed, providing a reasonable mapped read (e.g. 2 million) can *dramatically* lower runtime without significant differences in the resulting consensus sequence or variants.

## Minimum Alternate Allele Frequency
Using the `--min_alt_freq` argument, the user can optionally specify the minimum alternate allele frequency for consensus sequence calling. The default value is 0.5 (i.e., 50%).

## Minimum Base Quality
Using the `--min_base_qual` argument, the user can optionally specify the minimum read base quality for consensus sequence calling. The default value is 30.

## Minimum Depth
Using the `--min_depth` argument, the user can optionally specify the minimum depth for calling a base in the consensus sequence. Any sites with lower than this depth will have an `N` to represent an ambiguous base in the consensus sequence. The default value is 10.

## Read Mapper
Using the `--read_mapper` argument, the user can optionally specify the read mapper to use. We recommend the default choice of Minimap2 for the best balance of speed and accuracy.

## Read Trimmer
Using the `--read_trimmer` argument, the user can optionally specify the read trimmer to use. We recommend the default choice of iVar for accuracy.

## Variant Caller
Using the `--variant_caller` argument, the user can optionally specify the variant caller to use. We recommend the default choice of LoFreq for the best balance of speed and accuracy.

# Optional Analyses
All of the following arguments are allow the user to run optional analyses (at the expense of increased runtime, of course).

## Lineage Assignment
The user can optionally perform viral lineage assignment.

### Pangolin
Using the `--optional_pangolin` argument, the user can optionally run Pangolin to perform lineage assignment. This is only useful for SARS-CoV-2.

### VirStrain
Using the `--optional_virstrain` argument, the user can optionally run VirStrain to perform lineage assignment. The user must specify the viral database to use: `H1N1` (for H1N1), `HIV` (for HIV), and `SCOV2` (for SARS-CoV-2).

## Within-Sample Diversity
The user can optionally measure the viral diversity of the sample.

### π Diversity Metric
Using the `--optional_pi_metric` argument, the user can optionally compute the π statistic, which can be used as an unbiased metric (with respect to sequencing depth) of intra-host viral diversity ([Zhao & Illingworth, 2019](https://doi.org/10.1093/ve/vey041)).

## *De Novo* Assembly
While ViReflow is intended for reference-guided consensus sequence calling, the user can optionally perform *de novo* genome assembly.

### SPAdes
Using the `--optional_coronaspades`, `--optional_metaviralspades`, and/or `--optional_rnaviralspades` arguments, the user can optionally run SPAdes in coronaSPAdes ([Meleshko *et al*., 2021](https://doi.org/10.1093/bioinformatics/btab597)), metaviralSPAdes ([Antipov *et al*., 2020](https://doi.org/10.1093/bioinformatics/btaa490), and/or rnaviralSPAdes ([Meleshko *et al*., 2021](https://doi.org/10.1093/bioinformatics/btab597)) modes, respectively, to perform *de novo* genome assembly.

### Unicycler
Using the `--optional_unicycler` argument, the user can optionally run Unicycler to perform *de novo* genome assembly.

### MEGAHIT
Using the `--optional_megahit` argument, the user can optionally run MEGAHIT to perform *de novo* genome assembly.

### minia
Using the `--optional_minia` argument, the user can optionally run minia to perform *de novo* genome assembly.

# Update ViReflow
Using the `-u/--update` argument, the user can update ViReflow to the newest release version. If the user chooses to do this, the user does not need to provide any of the other arguments, e.g. the following:

```bash
ViReflow.py -u
```

If the user has installed ViReflow globally by placing `ViReflow.py` in a global directory (e.g. `/usr/local/bin`), updating ViReflow may require superuser access, e.g. the following:

```bash
sudo ViReflow.py -u
```