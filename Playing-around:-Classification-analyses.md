Here's some analyses you can do with the classified OTUs. Have fun with this!

Collapsing taxonomy info to phyla level because the full taxonomy might be too much!
```
qiime taxa collapse \
--i-table plants_18jan_denovo_97_table.qza \
--i-taxonomy plants_classification.qza
--p-level 2 \
--o-collapsed-table plants_phyla_classification \
--verbose
```

### Making a stacked barplot
Using `qiime taxa barplot` you can get the breakdown of sample composition at each level of taxonomy (numbered 1-15, where 1 is domain, 15 is like strain or something.) If you wanna focus on phyla, use level 2.

**The inputs: **

* OTU count table (output from the [OTU picking step](https://github.com/scubalaina/plants_lol/wiki/Step-3:-OTU-picking))

* taxonomy.qza output from [classifying the OTUs](https://github.com/scubalaina/plants_lol/wiki/Step-4:-Classifying)

* metadata file - tsv file, not sure what it needs to contain. Mine had: feature-id, location, treatment. "feature-id" is KEY - otherwise qiime2 will not recognize the file.

```
qiime taxa barplot \
--i-table plants_18jan_denovo_97_table.qza \
--i-taxonomy plants_taxonomy.qza \
--m-metadata-file plants_metadata.tsv \
--o-visualization plant_phyla_plots.qzv 
```

The output:
a directory of visualizations. This folder has a `.csv` and a `.jsonp` file for each level of taxonomy. Not sure how to visualize the `.jsonp` file.... the `.csv` is basically the same output as "collapsing" the taxonomy to a certain level.

For now, I'm gonna format the phyla-level counts for visualization in R... which is a bishhhhhhh to do, but tis life for now.

### Running a phylogeny

There are various [ways you can calculate a tree](https://forum.qiime2.org/t/q2-phylogeny-community-tutorial/4455) from you sequences. I used fasttree because it's pretty accurate for how quick it is. So, I'm just gonna show you what I did.

**First,** you run an alignment with [mafft](https://mafft.cbrc.jp/alignment/software/).
```
qiime aligmment mafft --i-sequences plants_clean_rep_seqs.qza \
--o-alignment plants_aligned_clean_rep-seqs.qza \
--verbose
```
**Second,** you mask the alignment.
```
qiime alignment mask--i-alignment plants_aligned_clean_rep-seqs.qza \
--o-masked-alignment masked_aligned_plants_clean_rep-seqs.qza \
--verbose
```
**Third,** you run the phylogeny.
```
qiime phylogeny fasttree \
--i-alignment masked_aligned_plants_clean_rep-seqs.qza \
--o-tree fasttree_plants_only_tree.qza \
--verbose
```
When you unzip the file with `qiime tools export`, you get a `.nwk` file. This phylogeny is _unrooted_. 

_**Optional,**_ rooting the phylogeny.

You'll need to root the phylogeny to calculate certain diversity metrics via qiime, so I recommend doing this step. To root your tree, you could visualize it via [iTOL](https://itol.embl.de/) or something and decide on a root and then download the corresponding `.nwk` file. Or you could use qiime to root the tree. Which I did. And I selected the midpoint as the root, since Archaea and Bacteria mostly comprise the tree and they're considered having separated at the longest branch.

```
qiime phylogeny midpoint-root \
--i-tree fasttree_plants_clean_tree.qza \
--o-rooted-tree plants_clean_rooted_tree.qza
```

With this unrooted tree, you can start calculating [UniFrac distances](https://www.nature.com/articles/ismej2010133)! 

### Calculating a UniFrac distance matrix and plotting this

QIIME2 is pretty nifty here with their `core-metrics-phylogenetic` command. It not only calculates distance matrices by a bunch of different methods (i.e. bray curtis, jaccard, etc.), but you also get pcoa plots of these!

**The inputs:**

* **OTU count table** - I had to re-import this after removing some contaminating sequences, but this is that frequency counts of OTUs in each sample `.qza` table.
* **rooted phylogeny** - The output from the step above (Optional, rooting the phylogeny).
* **sampling depth** - I recommend using the minimum number of reads in the samples you're keeping as this value. My negative controls only had like 300 reads, but we focused on keeping samples with at least 2000 reads, so I chose this as the "sampling depth" in this command.

**The command:**
```
qiime diversity core-metrics-phylogenetic \
--i-table plants_clean_otu_counts.qza \
--i-phylogeny plants_clean_rooted_tree.qza \
--p-sampling-depth 2000 \
--m-metadata-file plants_metadata \
--output-dir plants_diversity_metrics
```

**The output:**

* ** a directory with lots of things** - these include distance matrices and pcoa plots among others. Up to you to decide what is useful. I focused on working with the `weighted_unifrac_distance_matrix.qza` and the `weighted_unifrac_pcoa_results.qza`

