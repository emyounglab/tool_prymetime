# Prymetime

Prymetime is a de novo genome assembly pipeline for engineered yeast and bacteria strains. It combines Oxford Nanopore or PacBio long reads with Illumina short reads (Flye for linear contigs, Unicycler for circular ones), and can also run on long reads or short reads alone. This is a finished pipeline, kept as an archive and maintained only as such.

## For whom
- Final assembly (`<name>_final.fasta`) and the engineering-signature PDF: researchers running the pipeline, from a Docker or Singularity image, usually on a server or HPC.
- Feeds paper_prymetime_genomes (the assemblies the paper published).

## Where
- Runs on: a server or HPC, as a Docker image or a Singularity image wrapped from it; a desktop works only for small read sets. Data: none is kept in this repo.
- Ground truth: the code in `PRYMETIME/` and the `Dockerfile`; the published paper (https://www.nature.com/articles/s41467-021-21656-9).

riker: light
