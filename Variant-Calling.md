#### You need to convert your `.sam` file to binary form `.bam` and then sort it.
```
samtools sort WMW1184_map.sam -o WMW1184_out.bam
```
Command details

`samtools` - name of the program

`sort` - sort the opened file - - Sort what was piped from the previous command

`WMW1184_map.sam` - name of the sam file you want to convert

`>` - Send to a new file

`WMW1184_out.bam` - name of the new file to make

### Once sorted you need to index the file
```
samtools index WMW1184_out.bam
```

Command Details 
`samtools` - Program to use
`index` - index the input file
`WMW1184_out.bam` - The sorted .bam file