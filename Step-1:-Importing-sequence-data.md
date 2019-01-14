The official guide of QIIME2 even admits this is the must frustrating part of the entire pipeline. But we are brave and persistent!

## What you need to import

**Three types of files:**

1) the **forward reads** for each sample in individual `.fastq.gz` files per sample
2) the **reverse reads** for each sample in individual `fastq.gz` files per samples
3) a comma-separated **"guide" file**


**The "guide" file**

This is basically substituting the "barcodes" file used when importing multiplexed reads. Even though your sample sequences are already demultiplexed, QIIME2 still needs a guide file to put together paired reads that belong together. For example, it needs to create some organized file structure that puts together sample1_forward.fastq.gz with sample1_reverse.fastq.gz that is separate from sample2_forward.fastq.gz and sample2_reverse.fastq.gz.

_Basic guide file format_

sample-id,absolute-filepath,direction

_Example guide file_

sample-id,absolute-filepath,direction
sample1,/home/alaina/plantproj/sequences/trial/sample1_R1.fastq.gz,forward
sample1,/home/alaina/plantproj/sequences/trial/sample1_R2.fastq.gz,reverse
sample2,/home/alaina/plantproj/sequences/trial/sample2_R1.fastq.gz,forward
sample2,/home/alaina/plantproj/sequences/trial/sample2_R2.fastq.gz,reverse

You can save this file with whatever name you like, but make sure it is as a comma-separated file. I saved it as `guide`.


## Folder structure for running the command
As long as the absolute filepath is correct, I'm sure it doesn't matter where your reads are, but I'm just gonna tell you what I did anyway.

My reads were located in the same directory that the guide was and I called the directory `trial`. Here are the contents:

`sample1_R1.fastq.gz  sample1_R2.fastq.gz  sample2_R1.fastq.gz  sample2_R2.fastq.gz  guide`

## Command to run the import
In this `trial` directory, I ran the following command:

```
qiime tools import --type SampleData[PairedEndSequencesWithQuality] --input-path guide --output-path plant_demux.qza --input-format PairedEndFastqManifestPhred33
```

The core function is `qiime tools import`. 
The rest are options - I think `input-format` is optional but the rest are mandatory. Here's some deets on the options I specified.

* `--type` refers to the types of sequences. You can type `qiime tools import --show-importable-types` and it will display the different options you can type. 
In this case, I used `--type SampleData[PairedEndSequencesWithQuality]`

* `--input-path` refers to the guide file you made. In my case, `--input-path guide`.
* `--output-path` refers to the magical `.qza` output file that contains this organization of files which QIIME2 needs for downstream steps. In this case, I called the output file `plant_demux.qza` Demux refers to that the samples are demultiplexed.
* `--input-format` refers to the "format" of the data you are importing. You can view the different permissible "formats" by typing `qiime tools import --show-importable-formats` NOTE: a lot of tutorials call this option `--source-format` That is not the name of an option for the most recent version of QIIME2. Trust me, I've tried it.

### The output
You get a single `.qza` file. I called mine `plant_demux.qza`.

## Now you can happily move on to [denoising](https://github.com/scubalaina/plants_lol/wiki/Step-2:-Denoising)!