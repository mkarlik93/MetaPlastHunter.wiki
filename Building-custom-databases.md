
We strongly believe that made assumptions also can work well for small circular genomes such as mitochondrial.

In case of adding new references to your genome please do it according to following steps:

1.	Add file to the reference database file. Fasta header has to contain only one part such as identity number

2.	Update seqidmap file by adding taxid (you can find it [here](https://www.ncbi.nlm.nih.gov/taxonomy)) and name of the sequence

3.	Run MetaPlastHunter using "--update" option to new record to empirical threshold file

4.	MetaPlastHunter is ready to use!
