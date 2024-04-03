#### Download the reference Genome
```
wget https://github.com/stechtmann/BL4300-5300/raw/master/data/In_class/E.coli_K12.fasta
```
#### Index the reference database
```
bowtie2-build E.coli_K12.fasta K12_Ref
```

Command details
`bowtie2-build` - command to build the indexed reference files  
`E.coli_K12.fasta` - Name of reference in .fasta format  
`K12_Ref` - name of the referenced index and where to put it  

#### Mapping reads to your indexed database
```
bowtie2 -x K12_Ref -1 E.coli_DBNPA_R1_Trimmed.fastq.gz -2 E.coli_DBNPA_R2_Trimmed.fastq.gz -S DBNPA_map.sam
```
Command details

`bowtie2` - command to map reads to the indexed reference

`-x` - option to specify the reference

`K12_Ref` - name of reference

`-1` - option to specify the read 1 (forward reads)

`TE.coli_DBNPA_R1_Trimmed.fastq.gz` - name of read 1 (forward reads)

`-2` - option to specify read 2 (reverse reads)

`E.coli_DBNPA_R2_Trimmed.fastq.gz` - name of read 2 (reverse reads)

`-S` - option to specify output file as a .sam file
`DBNPA_map.sam` - name of file to be created as the output.

look at the last few lines your output .sam file