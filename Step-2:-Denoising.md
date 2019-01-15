Now we're going to "denoise" the sequence data. Basically remove and trim basepairs with questionable quality. I'm using quality score cutoffs and read length cutoffs as specified by my advisor. I'll ask why he chose those values... eventually...

There are a few [tools and approaches](https://docs.qiime2.org/2018.11/tutorials/overview/#denoising-and-clustering) to denoise your data available with QIIME2. I used the tool DADA2.

### The input
*`.qza` file*

In the case of my data, this corresponds to the `plant_demux.qza` file. A.k.a. whatever file you generated from the importing step.

### The output
You'll get several files:
* **representative sequences** (`plant-rep-seqs.qza`) - these "representative" sequences correspond to the unique sequences in the data. It's likely that several of the reads have identical (100%) sequences to each other. DADA2 clusters sequences that have identical sequences together and keeps one for downstream analyses.  
* **a table** (`plant_table.qza`) This table contains a line for each unique sequence and the number of reads of that sequence in each sample. The columns are samples; the rows are unique (or representative) sequences.
* **denoising stats file** (`plant-denoising-stats.qza`). This file contains information on how many sequences were filtered out, how many clustered together, etc.

## The command
```
qiime dada2 denoise-paired --i-demultiplexed-seqs plant_demux.qza \
--p-trim-left-f 10 --p-trim-left-r 10 \
--p-trunc-len-f 200 --p-trunc-len-r 200 \
--p-max-ee 2.0 \
--p-chimera-method consensus \
--p-n-threads 8 \
--o-table plant_table.qza \
--o-representative-sequences plant-rep-seqs.qza \
--o-denoising-stats plant-denoising-stats.qza \
--verbose
```

**The options**

Honestly, it might be best to just type `qiime dada2 denoise-paired` and read the official description of the options. But if you're feeling lazy, feel free to read my descriptions and rationale for choosing certain specifications.
* `--i-demultiplexed-seqs` (_required_) refers to that `.qza` file you generated when you imported. In my case, the `plant_demux.qza`
* `--p-trim-left-f` (_optional_) means that you will provide (`p`) or specify the number of bases to be trimmed (`trim`) from the beginning (`left`) of the forward (`f`) sequence. In my case, 10 basepairs.
* `--p-trim-left-r` (_optional_) again, you are going to provide (`p`) the number of bases to be trimmed from the beginning (`left`) but this time of the _reverse_ reads (`r`). Again, I specified 10 basepairs.
* `--p-trunc-len-f` (_optional_) Now you are providing (`p`) the length ('len') you want the sequence to be, which means some sequences of the forward (`f`) reads will be truncated (`trunc`) or shortened. In my case, they were 200 bp. If a read is shorter than 200 bp, it will be discarded.
* `--p-trunc-len-f` (_optional_) Similarly you are providing (`p`) the length ('len') you want the sequence to be, which means some sequences of the reverse (`r`) reads will be truncated (`trunc`) or shortened. Again, in my case, they were 200 bp. If a read is shorter than 200 bp, it will be discarded.
* `--p-max-ee` The maximum expected errors a read may contain to be included. Reads with higher expected error counts are discarded.
* `--p-chimera-method` (_optional_) This specifies which method is used to remove chimeras. There is a "none" option, which means no chimeras are removed. The default method is "consensus", so I guess I didn't need to specify that. Nevertheless, the "consensus" method detects chimeras in samples individually. This means, to quote QIIME2 "Sequences found chimeric in a sufficient fraction of samples are removed." Honestly, I only know what chimeric sequences are in reference to contigs that are composed of reads belonging to different genomes - a potential error of assemblers. But we didn't assemble anything, so I'm not sure what "chimeric" refers to here. Anyway...
* `--p-n-threads` (_optional_) Gee, I wonder what this means... You are providing (`p`) the number (`n`) of threads (`threads`) to be used. I used 8.
* `--o-table` This flag is where you specify the name of the output (`o`) table (`table`). I called mine `plant_table.qza`. This table refers to the feature table... which I'm still figuring out what it contains. Stay tuned. I believe its the sequences to be included for OTU picking later on. 
* `--o-representative-sequences` This option is where you name the file containing the sequences that passed the trimming and truncation. I called this file `plant-rep-seqs.qza`.
* `--o-denoising-stats` You guessed it! The file name you specify with this flag contains the denoising (`denoising`) statistics (`stats`) that were calculated when you did the quality trimming, etc. For example, which percentage or reads were discarded, the average quality score, etc.
* `--verbose` (_optional_) I think this flag just means that you see that commands that are happening as they happen and are displayed as standard ouptut or `stdout`. Any errors that occur will be directed to the standard error or `stderr` stream.

## The next step: [OTU picking](https://github.com/scubalaina/plants_lol/wiki/Step-3:-OTU-picking)
Now that you have your "cleaned up", unique (representative) sequences, you can start to group them together into OTUs.