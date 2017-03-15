###TO SORT OUT

```

    -h, --help
          Display the help message.
    -k, --klen INT
          Kmer Length. Default: 3.
    -d, --debug
          Debug Messages.
    -q, --query-file IN
          Path to the file containing your query sequence data. Valid filetypes are: .fq, .fq.bgzf, .fq.gz, .fastq,
          .fastq.bgzf, .fastq.gz, .fa, .fa.bgzf, .fa.gz, .fasta, .fasta.bgzf, .fasta.gz, .faa, .faa.bgzf, .faa.gz,
          .ffn, .ffn.bgzf, .ffn.gz, .fna, .fna.bgzf, .fna.gz, .frn, .frn.bgzf, .frn.gz, .embl, .embl.bgzf, .embl.gz,
          .gbk, .gbk.bgzf, .gbk.gz, .raw, .raw.bgzf, and .raw.gz.
    -r, --reference-file IN
          Path to the file containing your reference sequence data. Valid filetypes are: .fq, .fq.bgzf, .fq.gz,
          .fastq, .fastq.bgzf, .fastq.gz, .fa, .fa.bgzf, .fa.gz, .fasta, .fasta.bgzf, .fasta.gz, .faa, .faa.bgzf,
          .faa.gz, .ffn, .ffn.bgzf, .ffn.gz, .fna, .fna.bgzf, .fna.gz, .frn, .frn.bgzf, .frn.gz, .embl, .embl.bgzf,
          .embl.gz, .gbk, .gbk.bgzf, .gbk.gz, .raw, .raw.bgzf, and .raw.gz.
    -p, --pairwise-file IN
          Path to the file containing your sequence data which you will perform pairwise comparison on. Valid
          filetypes are: .fq, .fq.bgzf, .fq.gz, .fastq, .fastq.bgzf, .fastq.gz, .fa, .fa.bgzf, .fa.gz, .fasta,
          .fasta.bgzf, .fasta.gz, .faa, .faa.bgzf, .faa.gz, .ffn, .ffn.bgzf, .ffn.gz, .fna, .fna.bgzf, .fna.gz, .frn,
          .frn.bgzf, .frn.gz, .embl, .embl.bgzf, .embl.gz, .gbk, .gbk.bgzf, .gbk.gz, .raw, .raw.bgzf, and .raw.gz.
    -m, --markov-order INT
          Markov Order Default: 1.
    -o, --output-file OUT
          Output file.
    -n, --num-hits INT
          Number of top hits to return Default: 10.
    -t, --distance-type STR
          The method of calculating the distance between two sequences. One of d2, kmer, d2s, d2s-opt, d2star,
          manhattan, chebyshev, hao, and dai. Default: d2.
    -f, --output-format STR
          . One of tabular. Default: tabular.
    -nr, --no-reverse
          Do not use reverse compliment.
    -c, --num-cores INT
          Number of Cores. Default: 1.
    -l, --low-ram
          Does not store the reference in RAM. As long as you're not using a very large kmer size, this option will allow you to run alfsc with a large reference, however it will take much longer.
    --version
          Display version information.
```