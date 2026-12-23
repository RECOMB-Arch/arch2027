---
layout: page
title: Call for Papers
---

## Overview

The {{ site.iteration }} RECOMB Satellite Conference on Hardware Acceleration of Bioinformatics Workloads ({{ site.title }} {{ site.year }}) will take place in {{ site.location }} ({{ site.dates }}), just before the main RECOMB conference. {{ site.title }} brings together researchers in the bioinformatics, computational biology, and computer architecture communities to accelerate bioinformatics analysis (e.g., genome, transcriptome, and proteome analyses) through efficient system designs that include hardware acceleration and software systems tailored to new hardware technologies.

## Topics

Topics of interest include, but are not limited to:

#### Hardware Acceleration Techniques and Architectures
- GPU, FPGA, ASIC, Processing-In-Memory (PIM), and Neural Processing Unit (NPU) accelerators for core bioinformatics algorithms
- Hardware/software co-design for computational biology
- Domain-Specific Architectures (DSAs) for bioinformatics workloads (e.g., aligners, variant callers)
- Novel memory architectures and I/O optimization for large genomic datasets
- Hardware support for privacy-preserving and secure analysis of genomic and medical data (e.g., accelerated homomorphic encryption, trusted execution environments)

#### Accelerating Downstream Bioinformatics Analysis
- Hardware-aware algorithms for metagenomics, pangenomics, and genome graph traversal
- High-speed solutions for single-cell and spatial transcriptomics data processing (e.g., unique molecular identifier (UMI) counting, clustering, dimensionality reduction)
- Structural biology and drug design
- Optimization of AI/ML models used in omics for specialized hardware

#### Tools, Languages, and Infrastructure
- Domain-specific languages (DSLs) and high-level synthesis tools for programming bioinformatics hardware accelerators
- Static and dynamic optimization passes for bioinformatics workloads
- Optimized application programming interfaces (APIs) for heterogeneous computing platforms for bioinformatics pipelines
- Benchmarking, performance modeling, and energy efficiency analysis of bioinformatics accelerators
- Cloud and edge computing architectures for accelerated bioinformatics

#### Specific Accelerated Bioinformatics Workloads
- Accelerating dynamic programming algorithms (e.g., Smith-Waterman, Needleman-Wunsch) and their approximations
- Efficient hardware implementations of compression algorithms for genomic data
- Accelerated methods for genome-wide association studies (GWAS) and population genetics
- Hardware-optimized data structures (e.g., k-mer indices, Bloom filters, FM-index, learned indexes)
- Hardware acceleration of agent-based biological simulations (e.g., cell and tissue models)

## Key Dates

All deadlines are at 23:59 Anywhere on Earth (AoE).

Papers

- **Abstract submission deadline**: {{ site.deadlines.abstract_submission }}
- **Full paper submission deadline**: {{ site.deadlines.paper_submission }}
- **Author notification**: {{ site.deadlines.author_notification }}

Short talks and posters

- **Submission deadline**: {{ site.deadlines.poster_and_short_talk_submission }}
- **Author notification**: {{ site.deadlines.poster_and_short_talk_notification }}

## Tracks

We solicit contributions in three categories ("tracks") as follows.

### Proceedings Track

Manuscripts describing original work on the topics above. At the time of submission, and for the entire review period, the work should not be under review by any other conference or scientific journal. Accepted manuscripts are presented as talks at {{ site.title }} and may be invited for journal publication as described below.

### Overlay Track

This track welcomes both manuscripts that are under review elsewhere and manuscripts that were recently accepted at a peer reviewed conference or journal. Recently accepted manuscripts must have been accepted no earlier than March 1, 2026. Manuscripts submitted to this track will be reviewed by the program committee, and selected submissions will be invited for oral presentation.

Overlay track manuscripts can be submitted as a PDF in their current format (e.g., the preprint or the accepted version). At the end of the abstract in the submission form, please include a link to the preprint or publication, if any.

### Abstracts for Short Talks or Posters

Abstracts describing original work, including software applications. These will be considered for short oral presentations or posters. Please see the [Call for Abstracts]({{ '/call_for_abstracts' | relative_url }}).

## Journal Publication

The authors of selected accepted proceedings track manuscripts will be invited to submit their manuscripts to the journal Bioinformatics, together with the {{ site.title }} reviews, where they will be considered through the journal's editorial review process.

Accepted manuscripts will be listed on the {{ site.title }} {{ site.year }} website with links to their final versions on bioRxiv or arXiv. Any additional publication opportunities for accepted manuscripts will be announced on this page.

## Submission Guidelines

Manuscripts must be submitted electronically in PDF format via the [EasyChair system]({{ site.links.easychair }}). Click "New Submission" in the "author" portal, select the "{{ site.title }} {{ site.year }}" track, and choose "Proceedings" or "Overlay" under "Submission Track" in the submission form.

Authors of accepted manuscripts that are not yet published **must post the final version on a preprint server like bioRxiv or arXiv before the conference**. Reviewing is single-blind; authors are not required to anonymize their submissions.

### Formatting instructions for paper submission

- **Main paper format (proceedings track)**: Submissions to the proceedings track must be in PDF format. The maximum length is **10 pages (Letter or A4 format)**, including all figures/tables and their captions, using **a minimum font size of 10pt and 1-inch margins**. An additional title page containing the paper title, author list, the corresponding author's email address, and abstract is permitted. The bibliography does not count toward the page limit. Submissions that violate the formatting requirement (e.g., by decreasing margins or font sizes) or exceed the page limit may be rejected without review. There is no specific template requirement beyond these guidelines. Authors may choose to use the Springer Lecture Notes in Computer Science (LNCS) LaTeX template available [here](https://www.overleaf.com/latex/templates/springer-lecture-notes-in-computer-science/kzwwpvhwnvfj#.WtR5Hy5ua71), as long as the above-mentioned page limit and margin requirements are respected.

- **Optional Appendix**: If necessary, an Appendix can be submitted as Supplementary Material in a single PDF file. The Appendix should contain materials directly supporting the paper's content. There is no page limit for the Appendix, but please note that reviewing the Appendix is at the discretion of the reviewers.

- **Source code availability**: If the paper involves the development of new software or analysis methods, the source code must be made publicly accessible, e.g., via a GitHub repository, with a README file sufficiently documented by the submission deadline for reviewers to examine. A minimal test dataset must be provided so that the software can be tested on a small example. The link to the public repository must be clearly indicated in the paper.

### Abstract registration

There is a mandatory abstract submission deadline on **{{ site.deadlines.abstract_submission }}**, four days prior to the full paper submission deadline. This deadline allows the Program Committee to begin planning review assignments ahead of full paper submissions. After the abstract submission deadline has passed, new submissions will not be accepted, but authors can update the full paper submission before the paper submission deadline on **{{ site.deadlines.paper_submission }}**. Please ensure the abstract registration closely aligns with the full paper submission in terms of title, author list, and abstract content. "Placeholder" abstract registrations without meaningful descriptions will not be accepted. While minor updates to the abstract are allowed before the full paper submission deadline, any substantial changes to the title or abstract content risk being removed without consideration.

### Contact

All questions about submissions should be emailed to the Program Committee Chair, [{{ site.pc_chair1 }}]({{ site.links.pc_chair1 }}).
