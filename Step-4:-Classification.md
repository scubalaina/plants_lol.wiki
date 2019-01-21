QIIME2 calls sequence classification: **feature classification**.
It provides a few methods, including one that uses machine learning, to classify your sequences.
I could get into the details, but for now you're gonna have to read for yourself [here](https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-018-0470-z).

I chose the __classify-consensus-vsearch__ method. 1) Because it's fast. 2) Because there are potential error propagation that could occur with the machine-learning based classification - especially since most of these programs are largely biased toward human microbiome bugs. I'm just not a very trusting person.

Once you have a reference database imported, which you can find the wikipage for that [here](https://github.com/scubalaina/plants_lol/wiki/Importing-a-reference-database), you are basically ready to go.

### The inputs
* **Representative sequences** from the OTU clustering (I had called mine `denovo_97_rep-seqs.qza` from [Step 3](https://github.com/scubalaina/plants_lol/wiki/Step-3:-OTU-picking))
* **Reference 16S sequences**, which I explained how to download [here](https://github.com/scubalaina/plants_lol/wiki/Importing-a-reference-database)
* **Reference taxonomy file** This file contains the taxonomic information of each fasta header in the reference file . When you follow my instructions for importing the reference sequences from SILVA, the taxonomy file is also in this massive folder under `/SILVA_132_QIIME_release/taxonomy/16S_only/97/` And the name of the file I used is `taxonomy_all_levels.tsv`.