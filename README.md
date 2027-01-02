# Prodigal

Prodigal predicts protein-coding genes in prokaryotic sequences and reports their coordinates and translations.

Prodigal is developed by the [Prodigal project](https://github.com/hyattpd/Prodigal). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `prodigal` · `2.6.3-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/prodigal/2.6.3-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/prodigal) and [GHCR](https://github.com/taffish/prodigal/pkgs/container/prodigal).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

Prodigal 2.6.3 provides `prodigal` for prokaryotic protein-coding gene prediction, with gene coordinates, nucleotide sequences and translated proteins as outputs. Functional annotation is separate.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install prodigal 2.6.3-r1
```

## Quick Start

Use `genome.fna` for a single prokaryotic genome with enough sequence for the default training mode.

```sh
taf-prodigal-v2.6.3-r1  -i genome.fna  -o genes.gff  -f gff  -a proteins.faa  -d genes.ffn
```

Look for annotations in `genes.gff`, protein sequences in `proteins.faa` and coding sequences in `genes.ffn`.

## Usage

Show the TAFFISH wrapper help:

```sh
taf-prodigal --help
```

Show upstream Prodigal help and version:

```sh
taf-prodigal -- -h
taf-prodigal -- -v
taf-prodigal prodigal -h
```

Predict genes from a prokaryotic genome and write GFF3 plus translated proteins:

```sh
taf-prodigal \
  -i genome.fna \
  -o genes.gff \
  -f gff \
  -a proteins.faa \
  -d genes.ffn
```

Run metagenomic mode for short, mixed, or anonymous contigs:

```sh
taf-prodigal \
  -p meta \
  -i contigs.fna \
  -o genes.gff \
  -f gff \
  -a proteins.faa \
  -d genes.ffn
```

Write or reuse a single-genome training file:

```sh
taf-prodigal -i genome.fna -t genome.training -o genes.gbk
taf-prodigal -i another_contig_set.fna -t genome.training -o genes.gbk
```

Because Prodigal uses short single-letter options, ordinary option-leading calls can go directly through the default wrapper. `taf-prodigal -- -h` is useful when you specifically want to pass upstream `-h` after the TAFFISH wrapper separator.

### TAFFISH help

```sh
taf-prodigal-v2.6.3-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/prodigal/2.6.3-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Typical input is FASTA or GenBank-formatted nucleotide sequence. Prodigal can read from `-i` or stdin. Use the default `-p single` mode for single prokaryotic genomes with enough sequence for model training, and `-p meta` for metagenomes, short contigs, or anonymous contig sets.

Main outputs are controlled by upstream options:

- `-o FILE` writes the main gene feature output.
- `-f gbk|gff|sco` selects GenBank, GFF3, or Sequin table format.
- `-a FILE` writes predicted protein translations in FASTA format.
- `-d FILE` writes predicted nucleotide CDS sequences in FASTA format.
- `-s FILE` writes potential gene starts with scores.
- `-t FILE` writes a training file if none exists, or reads an existing training file.

## Technical Details

Release: [v2.6.3-r1](https://github.com/taffish/prodigal/tree/v2.6.3-r1) · [Package manifest](https://github.com/taffish/prodigal/blob/62996211a012ae8aa7604afae0967ac7c835f31a/taffish.toml) · Image: `ghcr.io/taffish/prodigal:2.6.3-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [Prodigal](https://github.com/hyattpd/Prodigal) 2.6.3, a fast prokaryotic protein-coding gene prediction tool. Prodigal predicts CDS features from bacterial, archaeal, draft-genome, and metagenomic FASTA input and can write GFF3, GenBank, or Sequin-style feature output plus translated protein and nucleotide FASTA files.

This app builds upstream tag `v2.6.3` from source and keeps TAFFISH command mode enabled. The TAFFISH package version is `2.6.3-r1`; the upstream runtime version printed by `prodigal -v` is `Prodigal V2.6.3: February, 2016`.

</details>

<details>
<summary>Packaged Commands</summary>

- `prodigal`
- `bash`
- `sh`
- `grep`
- `sed`

</details>

<details>
<summary>Boundaries</summary>

This app exposes the compiled upstream Prodigal command line in a pinned container. It does not perform functional annotation, assign product names, search protein databases, predict rRNA/tRNA genes, run genome assembly, run eukaryotic gene prediction, or choose downstream annotation policies. It also does not download databases or reference genomes; Prodigal itself does not require an external database for its core predictions.

The smoke tests validate the fixed runtime version, help text, metagenomic-mode CDS prediction, GFF3 output, protein FASTA output, and nucleotide FASTA output on a synthetic miniature contig. They do not validate every option combination or the biological appropriateness of Prodigal settings for a particular dataset.

</details>

<details>
<summary>Platform</summary>

The image is built natively for `linux/amd64` and `linux/arm64`. Prodigal is compiled from C source and links to the standard C and math libraries. Runtime is offline after installation.

</details>

<details>
<summary>Metadata</summary>

- Upstream: <https://github.com/hyattpd/Prodigal>
- Upstream release: <https://github.com/hyattpd/Prodigal/releases/tag/v2.6.3>
- Upstream tag: `v2.6.3`
- Source archive: <https://github.com/hyattpd/Prodigal/archive/refs/tags/v2.6.3.tar.gz>
- Source SHA256: `89094ad4bff5a8a8732d899f31cec350f5a4c27bcbdd12663f87c9d1f0ec599f`
- TAFFISH release: `2.6.3-r1`
- Container image: `ghcr.io/taffish/prodigal:2.6.3-r1`
- TAFFISH app license: Apache-2.0
- Upstream license: GPL-3.0-or-later
- Citation: Hyatt et al. 2010, BMC Bioinformatics 11:119
- DOI: `10.1186/1471-2105-11-119`
- PMID: `20211023`

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0-or-later.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
