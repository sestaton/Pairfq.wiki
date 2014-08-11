The most common reason to use this method would be where you have quality/adapter trimmed two paired-end sequence files and now they are out of sync. In this case, it is necessary to re-pair them, and then interleave the pairs for assembly.

    $ pairfq makepairs -f s_1_1_trimmed.fq \
    -r s_1_2_trimmed.fq \
    -fp s_1_1_trimmed_p.fq \
    -rp s_1_2_trimmed_p.fq \
    -fs s_1_1_trimmed_s.fq \
    -rs s_1_2_trimmed_s.fq \
    --index

In the above command, we specify the `makepairs` positional argument for pairing reads. The short arguments are `-f` for the file of forward reads, `-r` for the reverse reads, `-fp` for the file of paired forward reads, `-rp` for the file of reverse paired reads, `-fs` for the file of forward singleton/unpaired reads, and `-rs` for the singleton/unpaired reverse reads. 

The last argument, `--index`, is optional and specifies that an index will be constructed (instead of all computation being done in memory). The computation will be much slower but less memory will be used. If you have a moderate amount of memory and not so many reads, omit this last option, as the processing will go much faster.

Below are some rough benchmarks (with and without the `--index`) for `pairfq makepairs` using a FASTQ file of 10.7 million forward reads and a FASTQ file of 10.8 million reverse reads.

    Command                                         Time (real)    RAM (RSS)
    pairfq_lite.pl makepairs ...                    10m49.513s     4.3G      
    pairfq makepairs ...                            9m32.055s      4.3G
    pairfq makepairs ... --index                    1887m1.052s    12m

These figures should be taken with caution, as they will vary depending on the machine and obviously, the amount of data being processed. It should be noted that given FASTA data, the above commands will use much less memory (and be faster).

Adding the `--stats` option (with or without the `--index` option) will print some useful information about the pairing results.

    $ pairfq makepairs -f s_1_1_trimmed.fq -r s_1_2_trimmed.fq -fp s_1_1_trimmed_p.fq -rp s_1_2_trimmed_p.fq -fs s_1_1_trimmed_s.fq -rs s_1_2_trimmed_s.fq --stats
    ========= pairfq version : 0.12 (completion time: Mon Jun  2 20:15:18 EDT 2014)
    Total forward reads (s_1_1_trimmed.fq)                   :   10722606
    Total reverse reads (s_1_2_trimmed.fq)                   :   10852237
    Total forward paired reads (s_1_1_trimmed_p.fq)          :   10529423
    Total reverse paired reads (s_1_2_trimmed_p.fq)          :   10529423
    Total forward unpaired reads (s_1_1_trimmed_s.fq)        :     193183
    Total reverse unpaired reads (s_1_2_trimmed_s.fq)        :     322814
    
    Total paired reads                                       :   21058846
    Total unpaired reads                                     :     515997

Starting in version 0.13, it is possible to find pairs from an interleaved file that has been trimmed. The command would be:

    $ pairfq makepairs -i s_interl_trimmed.fq \
    -fp s_1_1_trimmed_p.fq \
    -rp s_1_2_trimmed_p.fq \
    -fs s_1_1_trimmed_s.fq \
    -rs s_1_2_trimmed_s.fq \
    --stats

Note the `--index` option is unavailable when pairing reads from an interleaved file. The reason is that only two reads will be kept in memory at a time, so that option is unnecessary for this use case.