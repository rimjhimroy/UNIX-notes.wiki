### faSomeRecords from Kent Utilities: very useful to extract/remove fasta records using a list
### Use 'seqtk' and 'seqkit' for several fasta manipulation

### Remove duplicates in fasta file based on ID
```
seqkit rmdup -n -D duplicated.temp -d dup.temp -j 10 -o all_dedup_march2019.fasta all_march2019.fasta
```
### Batch files rename using filename list
```
while read from to; do echo "mv ${from} $to"; done < ../Fastq_new_sample_names2.txt
```
### Replace fasta headers with list
```
seqkit replace -p "(.+)" -r '{kv}|$1' -k names.txt seq.fa 
seqkit replace -p "(.+)" -r '{kv}' -k name.conversion.tab TR.clean > TR.clean.replaced
seqkit replace -p "(scaffold.+)" -r '{kv}' -k in.fas > out.fas
```

### Replace string in a text file with values in another file
```
awk 'FNR==NR { array[$1]=$2; next } { for (i in array) gsub("\\<"i"\\>", array[i]) }1' TR.nos TR.gff > TR.new.gff
```

### Calculate number of lines in big fastq file
```
pigz -p 10 -dc barcoded.fastq.gz | wc -l
```
### Get flowcell info from fastq.gz
for i in $( ls *.gz ); do x=$(zcat $i | head -n 1 |  awk -F ":" '{print $2}'); echo $i $x; done > names.txt

### fastq to fasta


### Shorten fasta names
```
perl -nle 's/PATTERN//g; print $_' genome.fa > genome.fa.modified
```
---Simply replace 'PATTERN' with the shared string among long sequence names.

### Remove everything after space in fasta header
```
sed '/^>/ s/ .*//' file.fasta
```

### Remove everything after ':' in fasta header
```
sed '/^>/ s/:.*//' TR.fasta
```

### Add Specific Word To Fasta Header:
#### In begining:
```
perl -p -e "s/^>/>phosphate-/g" your.fasta > phosphate.fasta
```
#### At End:
```
perl -p -e 's/^(>.*)$/$1-phosphate/g' your.fasta > phosphate.fasta
```

### Extract subset of fasta file when word in header:
```
awk '/^>/ { p = ($0 ~ /Eukaryota/)} p' test_db.fasta>new.fa
```

### Remove subset of fasta file when word in header:
```
awk '/^>/ { p = ($0 ~ /Eukaryota/)} p==0' test_db.fasta>new.fa
```

### Make multiline fasta to single line
```
fasta_formatter -i temp.fa -o test.fa -w 0
```

### Normalize fasta to same number of base pairs per line
```
java -jar /home/programs/piccard/picard.jar  NormalizeFasta I=temp.fa O=test.fa
```

### Keep unique fasta entries
```
gt sequniq test.fa > uniq.fasta
```

### Remove duplicate fasta keep longest
```
$PROG/keep_longest_fasta/keep_longest.py
```
### Filter fasta less than N basepairs
```
bioawk -c fastx '{ if(length($seq) > 1000) { print ">"$name; print $seq }}' in.fasta > out.fasta
```
### Sort fasta by length 
```
seqkit sort -l hairpin.fa
```
or
```
    fasta_formatter -i Rosid.RT.new.fasta -t \
      | awk -F $'\t' '{print length($2) "\t" $0}' \ |
      | ------------------------------------------- |
      | sort -k1,1nr \                              |
      | awk '{print ">" $2 "\n" $3}' \              |
      | fasta_formatter -w 80                       |
```                                               
                                                  
                                                  