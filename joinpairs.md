With this command we can interleave the files for assembly or mapping.

    $ pairfq joinpairs -f s_1_1_trimmed_p.fq -r s_1_2_trimmed_p.fq -o s_1_interl.fq

As with the `makepairs` command, it is possible to specify that an index should be used to reduce memory usage by adding `--index` to the above command. Here is a glimpse at the resource usage of `joinpairs` on two FASTQ files each containing just over 10.5 million records (performance and resource usage of the main application will be almost identical to the standalone script).

    Command                                         Time (real)    RAM (RSS)
    pairfq_lite.pl joinpairs ...                    13m09s         4.2G
    
 Now it is possible to use the interleaved pairs, along with the unpaired reads for added coverage during assembly. 
