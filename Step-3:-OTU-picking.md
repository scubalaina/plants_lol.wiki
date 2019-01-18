When you've finished denoising your sequences, you'll get "representative" sequences. Because there's likely many copies of the same sequence in your data, these "representative" sequences correspond to 100% unique sequences. However, these "representative" sequences may belong to the same species or taxonomic group. Thus, you need to further cluster your sequences based on similarity. Often, 97% sequence identity is used to group species, but this cutoff is [hotly debated](https://www.sciencedirect.com/science/article/pii/S0723202015000223). These groups are often called [OTUs](https://en.wikipedia.org/wiki/Operational_taxonomic_unit), as they may or may not correspond to different species or genii - but whatever they are, they are the operational taxonomic unit you are working with. I used 97% ID for the time being.

### Clustering methods 
There are a few methods to pick OTUs available on QIIME2 (more details [here](http://qiime.org/tutorials/otu_picking.html)):
* closed-reference
* open-reference
* de novo

*Closed-reference* requires that you provide a reference database of 16S sequences (i.e. ARB-SILVA). The sequences that match any of those references will be clustered together based on some % ID you provide. Sequences that don't cluster with the references are discarded. This method is not recommended if working with a very novel environment.

*Open-reference* also requires that you provide a reference database. However, the sequences that aren't clustered with the reference sequences are NOT discarded. Instead, they are clustered together _de novo_.

*De novo* clustering does not require a reference database. Sequences are clustered into OTUs completely based on similarity with some threshold identity you provide. There are different clustering algorithms that could be applied here. The algorithm employed by QIIME2 is a little buried. I think it employs some tool. IDK. An investigation is in progress. Stay tuned.

### 1 . Selecting a method
Each method has their pros and cons, requirements and exceptions. I recommend reading the [tutorial](http://qiime.org/tutorials/otu_picking.html) when deciding what's best for your data. 
If you decide to use a method that requires a database, see some instructions for importing a database [here](https://github.com/scubalaina/plants_lol/wiki/Importing-a-reference-database).
But I'm going to justify to you why I used *_de novo_* OTU clustering.
* Minimize sequence data loss. My samples come from a relatively "novel" or "uncharacterized" environment in terms of its microbiome (i.e. not all bacteria from my samples have been previously isolated and sequenced). Thus, many of the sequences in these samples may not align with reference sequences and will be discarded from further analyses if using the *closed-reference* method. So I could use the *open-reference* or *de novo* method.
* Enhanced OTU quality. Based on my fuzzy understanding, clustering those that don't match references together could skew the overall clustering. Thus, clustering everything equally minimizes the bias of clustering some to a reference and some not. I'm wording this poorly because my understanding is limited, but here's some [literature](https://peerj.com/articles/1487/) justifying _de novo_ clustering over using reference sequences.

The major drawback of clustering _de novo_ is TIME. It can take a looooonnnngggg time. But could be worth it! Depends on your circumstances. Anywho...

*The method I selected was _de novo_*

### 2. Running the command
**The input files:**
* *`table.qza`* This is the output table from the denoising step. I called mine `plant_table.qza`.
* *`rep-seqs.qza`* These are the 100% unique sequences that the [denoising](https://github.com/scubalaina/plants_lol/wiki/Step-2:-Denoising) step output. I called mine `plant-rep-seqs.qza`

** The output files**
* an OTU count table: rows are OTUs, columns are samples, values are the number of sequences belonging to the OTU in the sample
* representative sequences: one sequence is selected from the OTU that represents all the other sequences in the OTU. the "chosen ones" ;)

**The command:**
```
qiime vsearch cluster-features-de-novo \
  --i-table plant_table.qza \
  --i-sequences plant-rep-seqs.qza \
  --p-perc-identity 0.97 \
  --o-clustered-table denovo_97_table.qza \
  --o-clustered-sequences denovo_97_rep-seqs.qza
```

_The options_:

`--i-table` : the input table, see "The input files" section

`--i-sequences` : the input sequences, see "The input files" section

`--p-perc-identity` : the percent identity you would like the sequences to be clustered. Aka, using 97% ID means that each OTU contains sequences that have 97% ID . The higher the number, the more similar the sequences are to each other in an OTU cluster.

`--o-clustered-table` : the output table, see "The output files" section

`--o-clustered-sequences` : the output sequences, see "The output files" section

### 3. Processing the output
Annoyingly, QIIME2 outputs these `.qza` files, which decompress into `.biom` files. The goal of this guide is to get to that output table which contains the OTU counts in each sample. Here's how you get from `.qza` to a tab-separated table.

**3a. Decompressing the `table.qza` file into a directory:**

Input: table.qza which was generated from the clustering (i.e. _denovo_97_table.qza_)

Output: directory with a feature-table.biom file that contains the Samples vs. OTUs table (i.e. _97_denovo_)
```
qiime tools export \
--input-path denovo_97_table.qza \
--output-path 97_denovo
```


Once you get this directory, go into it. There'll be a `feature-table.biom` file.

**3b. Converting the `.biom` table into a tab-separated file:**

Input: feature-table.biom, which had been generated just before. (_feature-table.biom_)

Output: tab-separated table (i.e. _97denovo_otu_counts_table.tsv_)

``` 
biom convert -i feature-table.biom -o 97denovo_otu_counts_table.tsv --to-tsv 
```

Now you have a table with the counts of sequences belonging to each OTU in each sample! 
You can then begin [multivariate analyses](https://sites.google.com/site/mb3gustame/home/why-multivariate-analysis). WOOOOO! 