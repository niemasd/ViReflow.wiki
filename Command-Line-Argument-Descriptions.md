# Required Arguments
## Run ID: `-id/--run_id`
Using the `-id/--run_id` argument, the user must specify a unique identifier for this run of the workflow. The run ID must only contain symbols from the alphabet `A-Z`, `a-z`, `0-9`, `.`, `-`, and `_`.

## Destination: `-d/--destination`
Using the `-d/--destination` argument, the user must specify the destination folder for the results of the workflow run on this sample. The destination must be an `s3` path (e.g. `s3://my_s3_bucket/my_output_folder/`).

## Reference Genome Sequence (FASTA): `-rf/--reference_fasta`
Using the `-rf/--reference_fasta` argument, the user must specify the viral reference genome sequence (FASTA format) to use in this analysis. The user can specify an `s3`/`http`/`https`/`ftp` path (e.g. `s3://my_s3_bucket/reference.fas`), or alternatively, the user can specify a GenBank accession number (e.g. `NC_045512.2`), and ViReflow will download the reference genome automatically.

## Reference Genome Annotation (GFF): `-rg/--reference_gff`
Using the `-rg/--reference_gff` argument, the user must specify the viral genome annotation (GFF3 format) to use in this analysis. The user must specify an `s3`/`http`/`https`/`ftp` path (e.g. `s3://my_s3_bucket/reference.gff`).

## Primer Coordinates (BED): `-p/--primer_bed`
Using the `-p/--primer_bed` argument, the user must specify the primer coordinates file (BED format) to use in this analysis. The user must specify an `s3`/`http`/`https`/`ftp` path (e.g. `s3://my_s3_bucket/reference.bed`).

# Optional Arguments
## Update ViReflow: `-u/--update`
Using the `-u/--update` argument, the user can update ViReflow to the newest release version. If the user chooses to do this, the user does not need to provide any of the other arguments, e.g. the following:

```bash
ViReflow.py -u
```

If the user has installed ViReflow globally by placing [`ViReflow.py`](ViReflow.py) in a global directory (e.g. `/usr/local/bin`), updating ViReflow may require superuser access, e.g. the following:

```bash
sudo ViReflow.py -u
```

## Output Reflow Run File (RF): `-o/--output`
Using the `-o/--output` argument, the user can optionally specify the local file path to which ViReflow should write the output ReFlow workflow file for this analysis. If an output file path is not provided (i.e., the `-o/--output` argument is not used), ViReflow will print the contents of the output ReFlow workflow file to standard output.