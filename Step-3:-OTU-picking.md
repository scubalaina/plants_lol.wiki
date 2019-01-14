When you've finished denoising your sequences, you'll get "representative" sequences. Because there's likely many copies of the same sequence in your data, these "representative" sequences correspond to 100% unique sequences. However, these "representative" sequences may belong to the same taxonomic group or species (or OTU). So you need to further cluster your sequences into OTUs. There are three methods to pick OTUs available on QIIME2 (more details [here](http://qiime.org/tutorials/otu_picking.html)):
* closed-reference
* open-reference
* de novo

*Closed-reference* requires that you provide a reference database of 16S sequences (i.e. ARB-SILVA). The sequences that match any of those references will be clustered together based on some % ID you provide. Sequences that don't cluster with the references are discarded. This method is not recommended if working with a very novel environment.

*Open-reference* also requires that you provide a reference database. However, the sequences that aren't clustered with the reference sequences are NOT discarded. Instead, they are clustered together _de novo_.

*De novo* clustering does not require a reference database. Sequences are clustered into OTUs completely based on similarity with some threshold identity you provide. There are different clustering algorithms that could be applied here. The algorithm employed by QIIME2 is a little buried. I think it employs some tool. IDK. An investigation is in progress. Stay tuned.

### Selecting a method
Each method has their pros and cons, requirements and exceptions. I recommend reading the [tutorial](http://qiime.org/tutorials/otu_picking.html) when deciding what's best for your data. 
But I'm going to justify to you why I used *_de novo_* OTU clustering.
1. Minimize sequence data loss. My samples come from a relatively "novel" or "uncharacterized" environment in terms of its microbiome (i.e. not all bacteria from my samples have been previously isolated and sequenced). Thus, many of the sequences in these samples may not align with reference sequences and will be discarded from further analyses if using the *closed-reference* method. So I could use the *open-reference* or *de novo* method.
2. Enhanced OTU quality. Based on my fuzzy understanding, clustering those that don't match references together could skew the overall clustering. Thus, clustering everything equally minimizes the bias of clustering some to a reference and some not. I'm wording this poorly because my understanding is limited, but here's some [literature](https://peerj.com/articles/1487/) justifying _de novo_ clustering over using reference sequences.

The major drawback of clustering _de novo_ is TIME. It can take a looooonnnngggg time. But could be worth it! Depends on your circumstances. Anywho...

*The method I selected was _de novo_*

### Running the command
Your input files:

The command:
```
qiime vsearch cluster-features-de-novo \
  --i-table plant_table.qza \
  --i-sequences plant-rep-seqs.qza \
  --p-perc-identity 0.97 \
  --o-clustered-table out_table-dn-97.qza \
  --o-clustered-sequences out_rep-seqs-dn-97.qza
```