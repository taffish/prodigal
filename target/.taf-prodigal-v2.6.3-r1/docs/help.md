prodigal 2.6.3-r1

Purpose:
  TAFFISH wrapper for Prodigal 2.6.3, a prokaryotic protein-coding gene
  prediction tool for bacterial, archaeal, draft-genome, and metagenomic
  FASTA input.

Usage:
  taf-prodigal [PRODIGAL_ARGS...]
  taf-prodigal -- [PRODIGAL_ARGS...]
  taf-prodigal -i genome.fna -o genes.gff -f gff -a proteins.faa -d genes.ffn
  taf-prodigal -p meta -i contigs.fna -o genes.gff -f gff -a proteins.faa
  taf-prodigal prodigal -h

Wrapper options:
  -h, --help       Show this TAFFISH help.
  -v, --version    Show the TAFFISH package version.
  --compile        Print generated shell code instead of running it.
  --               Pass following option-leading arguments to the default
                   upstream command, prodigal.

Default upstream command:
  prodigal

  Examples:
    taf-prodigal -- -h
    taf-prodigal -- -v
    taf-prodigal -i genome.fna -o genes.gbk
    taf-prodigal -i genome.fna -o genes.gff -f gff -a proteins.faa -d genes.ffn
    taf-prodigal -p meta -i contigs.fna -o genes.gff -f gff -a proteins.faa

Command mode:
  This app keeps TAFFISH command mode enabled. If the first argument is not an
  option, TAFFISH runs that executable inside the same Prodigal container.

  Examples:
    taf-prodigal prodigal -h
    taf-prodigal prodigal -v

Common options:
  -i FILE       Input FASTA or GenBank file. If omitted, Prodigal reads stdin.
  -o FILE       Main gene feature output. Default is stdout.
  -f FORMAT     Output format: gbk, gff, or sco. Default is gbk.
  -a FILE       Protein translations in FASTA format.
  -d FILE       Nucleotide CDS sequences in FASTA format.
  -p MODE       Procedure: single or meta. Default is single.
  -g TABLE      Translation table. Default is 11.
  -c            Closed ends; do not allow genes to run off contig edges.
  -m            Treat runs of N as masked sequence.
  -s FILE       All potential genes and scores.
  -t FILE       Write a new training file, or read an existing one.
  -q            Quiet mode.

Inputs:
  Prodigal accepts nucleotide FASTA or GenBank input. Use the default single
  mode for a single prokaryotic genome with enough sequence for training. Use
  -p meta for metagenomes, short contigs, and anonymous contig sets.

Outputs:
  Prodigal writes predicted CDS features to stdout or -o. With -a and -d it
  writes protein and nucleotide CDS FASTA files. With -f it can write GenBank,
  GFF3, or Sequin table-style output.

Platform:
  Native container builds: linux/amd64 and linux/arm64. Runtime is offline and
  does not download databases, models, or reference genomes.

Boundaries:
  This app packages the compiled upstream prodigal command. It predicts
  protein-coding genes but does not perform functional annotation, protein
  database search, rRNA/tRNA prediction, genome assembly, eukaryotic gene
  prediction, or workflow orchestration.

Validation:
  Smoke tests validate the runtime version, upstream help, metagenomic-mode CDS
  prediction, GFF3 output, protein FASTA output, and nucleotide FASTA output on
  a synthetic miniature contig. They do not validate every option combination
  or the biological suitability of parameters for a study.
