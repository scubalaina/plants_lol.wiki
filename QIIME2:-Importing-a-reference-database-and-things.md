The QIIME2 tutorial provides properly formatted, reference [file](https://data.qiime2.org/2018.11/tutorials/otu-clustering/85_otus.qza) called `85_otus.qza` which is the alignment of 16S SSU from ARB-SILVA database clustered by 85% ID. Poorly-worded sentence, but I hope you get the idea.
I wanted to work with an alignment based on sequences clustered at 97% because this is the typical cutoff of species identity, so I embarked on downloading the database directly from the source.

### 1. Downloading the database
I used the most current ARB-SILVA database. Fun fact - I took one of my oral exams with Pelin Yilmaz - the leading author of one of the papers you cite when you use the SILVA database. ;) She was a kind exmaminer. 
Here's the [link](https://www.arb-silva.de/no_cache/download/archive/qiime/) to the reference database I used. I downloaded the `SILVA_release_132.zip`. 

And then unzipped it with the command:
`unzip SILVA_release_132.zip`

### 2. Importing the reference fasta file and taxonomy file into QIIME2 .qza format

**Reference sequences**
```
qiime tools import \
--input-path /home/alaina/Desktop/Databases/SILVA_132_QIIME_release/rep_set/rep_set_16S_only/97/silva_132_97_16S.fna \
--type SampleData[Sequences] \
--output-path silva132_16S.qza 
```

**Reference taxonomy**
```
qiime tools import \
--input-path /home/alaina/Desktop/Databases/SILVA_132_QIIME_release/taxonomy/16S_only/97/taxonomy_all_levels.txt \
--output-path silva132_taxonomy.qza --type FeatureData[Taxonomy] \
--input-format HeaderlessTSVTaxonomyFormat
```

**Reference alignment**

Takes a LONG time
```
qiime tools import\
--input-path /home/alaina/Desktop/Databases/SILVA_132_QIIME_release/rep_set_aligned/97/97_alignment.fna\
--output-path silva132_97_aligned \
--type FeatureData[AlignedSequence] \
--input-format AlignedDNAFASTAFormat
```

### Importing other "things"
**Decontaminated sample sequences**

I'm working with plants and often chloroplast rRNA gets amplified with the 16S primers, as well as mitochondrial rRNA. So I removed these sequences with [seqtk](https://github.com/lh3/seqtk). Anyway, QIIME2 only recognizes this file when it is `.qza`, so I have to re-import it. Here's the command for this:
```
qiime tools import \
--input-path /home/alaina/Desktop/Plants/qiime2/clean_otus/plants_clean_97denovo.fasta \
--type FeatureData[Sequence] \
--output-path plants_clean_rep_seq
```

_**Decontaminated OTU counts**_

I had to remove OTUs that corresponded to chloroplast and mitochondrial rRNA from the OTU counts table. And then I needed to convert this table from a `.tsv` to that `.qza` thing.

**First**, you need to rename the `.tsv` to `.txt` 

`mv file.tsv file.txt`


**Next**, you need to convert the `.txt` to a `.biom` table:
```
biom convert -i plants_clean_otu_counts.txt \
-o plants_clean_otu_counts.biom \
--table-type="OTU table" \
--to-hdf5
```
**Then**, you need to import the `.biom` file into qiime2 to get the `.qza` file:
```
qiime tools import \
--input-path /home/alaina/Desktop/Plants/qiime2/clean_otus \
--output-path plants_clean_otu_counts \
--type FeatureTable[Frequency]
```