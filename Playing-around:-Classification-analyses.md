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

There are various [ways you can calculate a tree](https://forum.qiime2.org/t/q2-phylogeny-community-tutorial/4455) from you sequences. I'm just gonna show you what I did.

**First, import a reference alignment.** 
Honestly, idk where I saw that I need a reference alignment - it makes sense to align against a reference, but 
I explain this [here](https://github.com/scubalaina/plants_lol/wiki/QIIME2:-Importing-a-reference-database). But below, it is again:
```
qiime tools import\
--input-path /home/alaina/Desktop/Databases/SILVA_132_QIIME_release/rep_set_aligned/97/97_alignment.fna\
--output-path silva132_97_aligned \
--type FeatureData[AlignedSequence] \
--input-format AlignedDNAFASTAFormat
```

**Next, align your sequences to the reference.**

```
