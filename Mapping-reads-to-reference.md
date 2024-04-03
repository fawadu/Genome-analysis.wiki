#### Download the reference Genome
```
wget https://www.ncbi.nlm.nih.gov/datasets/taxonomy/573/
```
#### Index the reference database
```
bowtie2-build GCF_000240185.1_ASM24018v2_genomic.fna GCF_Ref
```

Command details

`bowtie2-build` - command to build the indexed reference files  
`GCF_000240185.1_ASM24018v2_genomic.fna` - Name of reference in .fasta format  
`GCF_Ref` - name of the referenced index and where to put it  

#### Mapping reads to your indexed database
```
bowtie2 -x GCF_Ref -1 WMW1184_R1_trimmed.fastq.gz -2 WMW1184_R2_trimmed.fastq.gz -S WMW1184_map.sam
```
Command details

`bowtie2` - command to map reads to the indexed reference

`-x` - option to specify the reference

`GCF_Ref` - name of reference

`-1` - option to specify the read 1 (forward reads)

`WMW1184_R1_trimmed.fastq.gz` - name of read 1 (forward reads)

`-2` - option to specify read 2 (reverse reads)

`WMW1184_R2_trimmed.fastq.gz` - name of read 2 (reverse reads)

`-S` - option to specify output file as a .sam file

`WMW1184_map.sam` - name of file to be created as the output.

look at the last few lines your output .sam file