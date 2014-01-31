With this command we can interleave the files for assembly or mapping.

    $ pairfq joinpairs -f s_1_1_trimmed_p.fq -r s_1_2_trimmed_p.fq -o s_1_interl.fq

As with the `makepairs` command, it is possible to specify that an index should be used to reduce memory usage by adding `--index` to the above command. Now we can use our interleaved pairs, along with the unpaired reads for added coverage during assembly. 
