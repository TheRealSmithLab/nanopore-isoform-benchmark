# Benchmarking RNA isoform reconstruction from nanopore reads

How accurately can transcript reconstruction tools recover a known RNA isoform
from Oxford Nanopore sequencing data? This benchmark compares annotation-guided,
genome-guided and reference-free approaches using experimentally sequenced
Sequins and SIRV RNA standards.

The standards provide known transcript structures against which predictions can
be assessed, while the reads retain the effects of library preparation,
sequencing and basecalling. The analyses examine how structural recovery varies
with sequencing depth and the annotation supplied to each tool.

![Study design for cDNA and direct RNA sequencing, transcript reconstruction and structural assessment](Figure1-Method.png)

## Datasets

The benchmark includes five datasets spanning cDNA and direct RNA sequencing.
The identifiers below follow the original repository.

| Dataset | RNA standard | Library |
| --- | --- | --- |
| `LSK114_SIRV_cDNA` | SIRV | cDNA |
| `LSK114_chrIS_mixA_cDNA` | Sequins Mix A | cDNA |
| `PCS109_chrIS_mixA_cDNA` | Sequins Mix A | cDNA |
| `RNA002_chrIS_mixA_dRNA` | Sequins Mix A | Direct RNA |
| `RNA004_chrIS_mixA_dRNA` | Sequins Mix A | Direct RNA |

Raw sequencing data and associated sample metadata are available from the
[European Nucleotide Archive under PRJEB74162](https://www.ebi.ac.uk/ena/browser/view/PRJEB74162).

## Finding an analysis

| To inspect | Start here |
| --- | --- |
| Software installation and execution notes | [Tools-guide.txt](Tools-guide.txt) |
| Reconstruction commands for individual tools | [Assembly-pipeline.sh](Assembly-pipeline.sh) |
| Bambu and LyRic workflows | [Bambu R script](scripts/Bambu.R) · [LyRic run notes](scripts/LyRic/README.md) |
| Synthetic reference sequences and annotations | [Reference files](references/) |
| Experiments with incomplete input annotations | [Reduced-reference benchmark](scripts/ReducedRefBenchmark/) |
| Compilation of true-positive, false-positive and false-negative counts | [Count compilation script](scripts/compile_TPFPFNcsvs.sh) |
| Code used to generate figures | [Figure scripts](scripts/figures/) |

## Running an analysis

Start with the tool guide and the relevant section of `Assembly-pipeline.sh`.
The shell script groups commands by tool and is configured for one dataset at
a time. Before running a section, review the sample identifier, input and
output directories, reference FASTA and GTF, and paths to installed software.
Bambu and LyRic have separate entry points linked above.

When reporting a result, record the repository commit, dataset, read depth,
tool version and input annotation. For a reduced-reference run, distinguish
the annotation supplied to the reconstruction tool from the full reference
used to assess recovery.

## Project history and citation

This Smith Lab repository is a fork of [msagniez/LRassBench](https://github.com/msagniez/LRassBench),
the original repository for the benchmark.

**Preprint:** [Assembly Arena: Benchmarking RNA isoform reconstruction algorithms
for nanopore sequencing](https://doi.org/10.1101/2024.03.21.586080) (2024).

**Contributors credited in the original README:** Anshul Budhraja, Qing Wang,
Mélanie Sagniez and Martin Smith.
