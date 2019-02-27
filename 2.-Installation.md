**MetaPlastHunter** rc relies on a number of python and few non-python dependencies, all of which must be installed to run :

##### Python 2.7

[networkx](https://networkx.github.io)

[ete3](http://etetoolkit.org)

[pandas](https://pandas.pydata.org)

[pysam](https://pysam.readthedocs.io/en/latest/)


##### Binaries

[bbtools](https://jgi.doe.gov/data-and-tools/bbtools/) that contains bbduk, bbmap, pileup, randomreads programs


To install MetaPlastHunter downloaded from github:

```bash
git clone https://github.com/mkarlik93/MetaPlastHunter.git
```

```bash
cd MetaPlastHunter
```

```bash
python setup.py install
```

### Before the first use


To make it easier whole global settings were put into settings file in yaml format which it’s template you can find here (link).  Please note that your file has to have the same structure as the example file presented below. All mentioned files such as plastid reference database and SILVA ribosomal operon database are ready to download on Figshare and weekly updated.

<pre>
#################################
##     MetaPlastHunter         ##
##      settings file          ##
## Please add full paths below ##
#################################

###### Software ######

Software dependencies:


  bbduk.sh: /opt/bbmap/
  bbmap.sh: /opt/bbmap/
  pileup.sh: /opt/bbmap/
  randomreads.sh: /opt/bbmap/

#### Databases and mapping files ######

Databases and mapping files:

  bbmap_base: /home/karlicki reference_database_no_masked_1209_new.fasta
  seqid2taxid.map: /home/karlicki/seqid2taxid.map
  silva: /home/karlicki/ribosomal_db.fa
  empirical_treshold: /home/karlicki/metaplasthunter_empirical_tresholds.txt

#### Params ####
Params:

  min_number_of_reads: 50
  percentile_treshold: 1
  min_bin_coverage: 0
  bincov4_report: 0
  lca_treshold: 0.00001
  static_coverage_treshold[%]: 1
  min_identity: 0.7
  bincov_len: 100
</pre>


#### Parameter explanation


<pre>
min_number_of_reads -> Minimum number of reads for consider taxa
min_bin_coverage -> Absolute value necessary for calculating %COV threshold
bincov4_report: 0
lca_treshold -> Minimal percent of all assigned reads for taxa report
static_coverage_treshold[%] -> Discard reference genome below this threshold
min_identity -> Minimum identity of reads during mapping step
bincov_len -> bin coverage length it should be average length of read
</pre>

#### NCBI taxonomy

Before the first use [ete3](http://etetoolkit.org) package will download NCBI taxonomy into in your working directory.