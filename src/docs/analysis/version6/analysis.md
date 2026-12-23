---
title: Analysis pipeline v6
author:
  - name: MGnify
    url: https://www.ebi.ac.uk/metagenomics
    affiliation: EMBL-EBI
    affiliation-url: https://www.ebi.ac.uk
date: last-modified
citation: true
description: Description of the latest MGnify analysis pipeline and the tools it uses.
order: 3
aliases:
  - ../../analysis.html
---

## Overview

The latest MGnify analysis service (version 6) offers pipelines for three different data types: [amplicon](../../glossary.md#amplicon), raw [metagenomic](../../glossary.md#metagenomic)/[metatranscriptomic](../../glossary.md#metatranscriptomic) reads, and [assemblies](../../glossary.md#assembly).

Analysed assembled datasets are complemented by [VIRify](virify.md) for viral sequence detection and the [Mobilome annotation pipeline](mobilome.md), both accessible in the same web view.

“MGnify analysis service v6” is the name of this collection of analysis pipelines. Each pipeline and associated service has its own version number.

## Analysis pipelines documentation

MGnify provides three analyses, selected according to the type of sequence data being analysed.

- [Amplicon analysis pipeline](amplicon.md): analyses amplicon sequencing reads and provides taxonomic profiles, including ASV analysis for supported 16S and 18S datasets.
- [Raw reads analysis pipeline](raw-reads.md): analyses short or long metagenomic and metatranscriptomic reads to provide taxonomic and functional profiles.
- [Assembly analysis](assembly.md): analyses assembled metagenomic and metatranscriptomic contigs with the assembly annotation pipeline, VIRify, and the Mobilome Annotation Pipeline, providing taxonomic, functional, pathway, systems, viral, and mobile genetic element annotations.

See [Submitting data to be assembled](assembly.md#submitting-data-to-be-assembled) for how to request an assembly.

## Current MGnify Analysis versions

- Amplicon analysis - [v6.2](amplicon.md)
- Raw-reads analysis - [v6.0](raw-reads.md)
- Assembly annotation - [v6.1](assembly-annotation.md)

## Pipeline repositories

Each of the pipelines that constitute the service is versioned independently. Their repositories provide software releases and pipeline documentation; the latest software release may differ from the version deployed on MGnify.

- [Amplicon analysis pipeline](https://github.com/EBI-Metagenomics/amplicon-analysis-pipeline)
- [Raw reads analysis pipeline](https://github.com/EBI-Metagenomics/raw-reads-analysis-pipeline)
- [Assembly annotation pipeline (assembly-analysis-pipeline)](https://github.com/EBI-Metagenomics/assembly-analysis-pipeline)
- [VIRify](https://github.com/EBI-Metagenomics/emg-viral-pipeline)
- [Mobilome Annotation Pipeline](https://github.com/EBI-Metagenomics/mobilome-annotation-pipeline)

### Comparability between pipeline versions

When comparing results, use the first two numbers of the pipeline version. For example, analyses produced by releases `v6.1.4` and `v6.1.5` both belong to analysis version `v6.1` and can be compared.

- The first two numbers identify the analysis version, such as `v6.1`.
- The final number identifies the exact software release. Patch releases within the same analysis version produce comparable results.
- Results from different analysis versions, such as `v6.0` and `v6.1`, should not be assumed to be directly comparable due to potential differences in pipeline outputs.

For example, MGnify describes the amplicon pipeline as analysis version `v6.2`, and records the full three-part software version for reproducibility.

Pipeline-specific changelogs provide details about software releases: [amplicon analysis](https://github.com/EBI-Metagenomics/amplicon-analysis-pipeline/blob/main/CHANGELOG.md), [assembly annotation](https://github.com/EBI-Metagenomics/assembly-analysis-pipeline/blob/main/CHANGELOG.md), [VIRify](https://github.com/EBI-Metagenomics/emg-viral-pipeline/blob/master/CHANGELOG.md), and [mobilome annotation](https://github.com/EBI-Metagenomics/mobilome-annotation-pipeline/blob/dev/CHANGELOG.md). Raw reads release information is available in its [repository](https://github.com/EBI-Metagenomics/raw-reads-analysis-pipeline).

## Changes through pipeline versions

### Amplicon Analysis Pipeline

#### Version 6.2 [September 2026]

Version 6.2 improved annotation support for ITS, LSU, and 5.8S-containing sequences. The ITS workflow now recognises and masks 5.8S regions, enabling the analysis of 5.8S+ITS datasets, while a bug preventing LSU annotation has been fixed. Reference databases now use a `target` field so that SSU and LSU databases are applied only to matching sequence types, reducing unnecessary searches; ITS databases continue to run across sequence types because ITS amplicons may contain adjacent ribosomal regions.

#### Version 6.1 [April 2026]

Version 6.1 improved completeness, reporting, and configurability. All ASVs are now published, including those without taxonomic assignments, so no detected sequence diversity is excluded. DADA2 reporting now includes selected truncation points and read counts from intermediate filtering stages, improving transparency and troubleshooting. MAPseq database selection and DADA2 execution are also more configurable, allowing the pipeline to support a wider range of datasets and analysis requirements.

### Assembly Annotation Pipeline

#### Version 6.1 [November 2026]

Version 6.1 fixes errors in KOfam KO assignments and KO summaries, InterPro and Pfam summary counts, SanntiS biosynthetic gene cluster boundaries, and DRAM-distill results. Because of these errors, the affected data products from version 6.0 are not comparable with version 6.1. See [Data errors in v6.0](assembly-annotation.md#data-errors-in-v6.0).

Version 6.1 also upgrades Genome Properties to v2.1.0, run_dbCAN to 5.2.9 with the `v5-2_9-13-2025` database, and SanntiS to 0.9.6. These upgrades can change the Genome Properties, CAZy, and biosynthetic gene cluster results. The pipeline now publishes the KOfam HMMER hits that pass the gathering thresholds, and it publishes the extracted rRNA sequences in the `rnas` directory instead of the `taxonomy` directory. The predicted CDS GFF is now sorted by contig and start position. Release `v6.1.1` restores the missing descriptions of hybrid MIBiG classes in the SanntiS summary. 

For more details, see the release notes of [`v6.1.0`](https://github.com/EBI-Metagenomics/assembly-analysis-pipeline/releases/tag/v6.1.0) and [`v6.1.1`](https://github.com/EBI-Metagenomics/assembly-analysis-pipeline/releases/tag/v6.1.1).
