The QIIME2 tutorial provides properly formatted, reference [file](https://data.qiime2.org/2018.11/tutorials/otu-clustering/85_otus.qza) called `85_otus.qza` which is the alignment of 16S SSU from ARB-SILVA database clustered by 85% ID. Poorly-worded sentence, but I hope you get the idea.
I wanted to work with an alignment based on sequences clustered at 97% because this is the typical cutoff of species identity, so I embarked on downloading the database directly from the source.

### 1. Downloading the database
I used the most current ARB-SILVA database. Fun fact - I took one of my oral exams with Pelin Yilmaz - the leading author of one of the papers you cite when you use the SILVA database. ;) She was a kind exmaminer. 
Here's the [link](https://www.arb-silva.de/no_cache/download/archive/qiime/) to the reference database I used. I downloaded the `SILVA_release_132.zip`. 
And then unzipped it with the command:
`unzip SILVA_release_132.zip`

### 2. Importing the database into QIIME2 .qza format
LOOOOOOL L000000L. This is tricky. Stay tuned.
The following command DID NOT work for me:
```
qiime tools import --type SampleData[Sequences] --input-path /home/alaina/Desktop/Databases/SILVA_132_QIIME_release/rep_set_aligned/97/97_alignment.fna --output-path silva132_97_alignment.qza --input-format AlignedDNAFASTAFormat
```
I got this error message:
```
Exception: No transformation from <class 'q2_types.feature_data._format.AlignedDNAFASTAFormat'> to <class 'qiime2.plugin.model.directory_format.QIIME1DemuxDirFmt'>

An unexpected error has occurred:

  No transformation from <class 'q2_types.feature_data._format.AlignedDNAFASTAFormat'> to <class 'qiime2.plugin.model.directory_format.QIIME1DemuxDirFmt'>

See above for debug info.
```