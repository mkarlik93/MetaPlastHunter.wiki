
### External mapper (Starting from SAM file)


MetaPlastHunter also supports usage of external mapper such as [bowtie2](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3322381/), [minimap2](https://github.com/lh3/minimap2). Please note that MetaPlastHunter strongly relies on absolute coverage calculation (absolute completeness) which is calculated after ribosomal operon filtration. So do prefiltration is mandatory.  Please follow presented protocol:

1. **Filtration of ribosomal reads** - for this crucial step you have two options: ultrafast (exact-kmer matching strategy more info you can find [here](http://seqanswers.com/forums/showthread.php?t=58221)), and normal way based of mapping.


***Accelerated k-mer matching strategy***

compressed_ribosomal_db.fa.gz you will find on Figshare

```bash

bbduk.sh in1=example_1.fastq in2=example_2.fastq outm1=ribo_example_1.fq outm2=ribo_example_2.fq outu1=example_for_bowtie_1.fq  outu2=example_for_bowtie_2.fq  k=31 ref=../compressed_ribosomal_db.fa.gz

```

***Classic mapping approach***

SILVA_db you will find on our Figshare

```bash
bbmap.sh in1=example_1.fastq in2=example_2.fastq outm1=ribo_example_1.fq outm2=ribo_example_2.fq outu1=example_for_bowtie_1.fq  outu2=example_for_bowtie_2.fq  k=31 ref=../SILVA_db

```


2. **Mapping** -> In this step please follow instruction of the mapper. Remember that you need prepare database using provided plastid genomes. Make sure that you have reference base compatible with seqidmap and empirical treshold file.

For example using bowtie2:

First of all you have to build a db (you can use our prebuilded database available on figshare)
```bash

bowtie2-build plastid_database.fa plast_db

```
Then use bowtie2

```bash

bowtie2 -x plast_db -1 example_reads_1.fq  -2 example_reads_2.fq -S file.sam 

```



3. **Use MetaPlastHunter** -> Please remember to use flag "-A" or "--sam_assign"

```bash

MetaPlastHunter -A --in_1 mapped.sam --settings full_path_of_settings_file --output example --threads XX


```