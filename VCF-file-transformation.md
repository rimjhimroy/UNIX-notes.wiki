### Run freebayes in parallel
```
faidx -i bed reference > mapped.bed
split -l 200  --numeric-suffixes mapped.bed mapped.
mapped.* | sed 's/mapped.//g'  | shuf | parallel -j 3 --joblog job.log --no-notice --delay 1 freebayes -L ../bamfile -t mapped.{} -v raw.{}.vcf -f ref/ref_6.7_80.fasta -m 5 -q 5 -E 3 --min-repeat-entropy 1 -V -n 10 --populations ../popmap
```
### Merge several vcf for different scaffold
```
cat `ls raw.*.vcf -1v` | vcffirstheader | vcfstreamsort | vcfuniq > TotalSNPs.vcf
```

### Count the number of SNPs     
```
grep  -c -v "^#" input.vcf
```

### Extract VCF using bed file
```
vcftools --vcf input.vcf --bed bed_file_describing_the_range.bed --out output_prefix --recode --keep-INFO-all
```

### Filter vcf on max missing data (0 allows sites that are completely missing and 1 indicates no missing data allowed)
```
vcftools --recode --vcf your_input.vcf --max-missing ([0-1]) --out your_output.vcf
```

### Output missingness of sites
```
vcftools --vcf input.vcf  --missing-site --out missing
```