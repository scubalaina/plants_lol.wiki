QIIME2 calls sequence classification: **feature classification**.
It provides a few methods, including one that uses machine learning, to classify your sequences.
I could get into the details, but for now you're gonna have to read for yourself [here](https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-018-0470-z).

I chose the __classify-consensus-vsearch__ method. 

1) Because it's fast. 

2) Because there are potential error propagation that could occur with the machine-learning based classification - especially since most of these programs are largely biased toward human microbiome bugs. I'm just not a very trusting person.


### The inputs
* **Representative sequences** from the OTU clustering (I had called mine `denovo_97_rep-seqs.qza` from [Step 3](https://github.com/scubalaina/plants_lol/wiki/Step-3:-OTU-picking))
* **Reference 16S sequences**, which I explain how to download [here](https://github.com/scubalaina/plants_lol/wiki/Importing-a-reference-database)
* **Reference taxonomy file** - this file contains the taxonomic information of each fasta header in the reference file . When you follow my instructions for importing the reference sequences from SILVA, the taxonomy file is also in this massive folder under `/SILVA_132_QIIME_release/taxonomy/16S_only/97/` And the name of the file I used is `taxonomy_all_levels.tsv`.

### The command
```
qiime feature-classifier classify-consensus-vsearch \
--i-query plants_18jan_denovo_97_rep-seqs.qza
--i-reference-reads silva132_16S.qza \
--i-reference-taxonomy silva132_taxonomy.qza \
--o-classification plant_classification
```

**The options**

* `--i-query` : the input representative sequences
* `--i-reference-reads` the input reference sequences
* `--i-reference-taxonomy` the input taxonomy file
* `--o-classification` the name of the file that the process will make. I called mine `plant_classification`

### The output
A table that contains an OTU ID and the corresponding classification. As per uge (ushe? uje?), this is generated as a `.qza` file so you need to "export" it.
```
qiime tools export --input-plath plants_classification.qza --output-path plants_classified
```
Then you get a file in the `plants_classified` directory called: `taxonomy.tsv`.
To minimize confusion for future analyses, I renamed this file `plants_taxonomy.tsv`. I work in a marine lab so just saying "plants" is specific enough. 

With these classifications, you can do a million and one things - like build trees or create those famed stacked barplots. I'm working on a separate page for that 'ish'. 