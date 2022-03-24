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

# Update ViReflow
Using the `-u/--update` argument, the user can update ViReflow to the newest release version. If the user chooses to do this, the user does not need to provide any of the other arguments, e.g. the following:

```bash
ViReflow.py -u
```

If the user has installed ViReflow globally by placing `ViReflow.py` in a global directory (e.g. `/usr/local/bin`), updating ViReflow may require superuser access, e.g. the following:

```bash
sudo ViReflow.py -u
```