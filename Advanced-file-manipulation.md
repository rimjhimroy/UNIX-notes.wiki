### Get python module version 
pip freeze | grep pysam

### Truncate a column in a table upto first comma
```
awk '{split($1,a,/,/);$1=a[1]}1' Oxalis_LTRRT1.gff3
```

### Recursively find files
```
find . -name "foo*"
find . -print | grep -i foo
```

### Awk to check is subtraction of two columns is greater than something.. used to filter gff3 by length
```
awk ' $6 < 250 ' oxalis_genome.fasta.ltr.sort.gff3 > oxalis_genome.fasta.ltr.80.gff3
```


### Combine two files in tab separated columns
```
paste file1 file2 | column -s $'\t' -t
```

### Change (flip) two columns
```
awk '{ print $2 "\t" $1}' LTR.nos | column -t >LTR.nos.flip
```

### Convert space separated files to tab separated
```
sed 's/ /\t/g' Oxalis_LTRRT1.bed
```

### Replace value from one column with value from another column in the same file
```
awk '{$4 = $10; print $0}' Oxalis_LTRRT2.bed
```

### Recursively find files containing pattern
```
grep -rnw '/path/to/somewhere/' -e 'pattern'
```

### Same as above but give the file names
```
grep -lrnw '/path/to/somewhere/' -e 'pattern'
```

### Make tabix index for all vcf files in a folder
```
for f in *.vcf ; do bgzip -c "$f" > "$f.gz" ;done
for f in *.vcf.gz ; do tabix -p vcf "$f" ;done
```

### Add a column to a table
```
awk -v OFS='\t' '{print $1, "1"}' Random_chr7_433338bp1.bed
```

### Show hidden characters in file
```
cat -v file.txt
```

### Replace character with sed
```
sed 's/>//g' Random_chr7_433338bp.bed
```

### Remove ^M characters from file
```
sed -e "s/\r//" filename > newfilename
```

### AWK Get the max value in one column based on another column
```
awk '$2>max[$1]{max[$1]=$2; row[$1]=$0} END{for (i in row) print row[i]}' file
sort -k1,1 -k2,2nr file | sort -u -k1,1
```

### Replace comma with new line:
```
tr -s ',' '\n' < loci_in_each_pop.txt> newfile
```

### Remove first n characters from each line in a text file
```
less file | cut -c n-
```

### Remove last n characters from each line in a text file
```
less file | rev |cut -c (n+1)- |rev
```

### Remove first m characters and last n charactersfrom each line in a text file
```
less file | rev |cut -c (n+1)- |rev|cut -c m-
```

### Remove duplicate lines in text file
```
awk '!seen[$0]++' file.txt
```
 
### Fast way of finding lines in one file that are not in another
```
diff --new-line-format="" --unchanged-line-format="" <(sort file1) <(sort file2)
```

### Remove everything upto a colon
```
sed 's/^[^:]*://g' textwithcolon.txt
sed -e 's/^[^|]*|/>/g' Oxalis_LTRRT2.fasta > Oxalis_LTRRT2_new.fasta
```
or
```
sed -e 's/[^|]*|/>/' Oxalis_LTRRT2.fasta > Oxalis_LTRRT2_new.fasta
```

``` 
cat ambiguous.txt | xargs -I % cp multi-seq/% ambiguous/.
```
### Swap two columns 
```
awk '{ print $2 " " $1}' file.txt | column -t
```

### Parallel cd-hit
```
parallel 'cd-hit-est -i {} -o {}.clust.fasta -g 1 -c 0.8 -n 5 -d 0 -G 0 -aS 0.80 -t 6 -p 1 -T 6 -B 1 -r 0' ::: ambiguous/*.fas
```