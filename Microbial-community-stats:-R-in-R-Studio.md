Below are some stats I'm running on that OTU table using R studio.

### 1. Importing the OTU table as a matrix

I used R studio to import the dataset via the top left panel under "Environment" because I'm not savvy enough to use `read.csv()` to specify that the first column is variables. Another time. For now...

I renamed the file "otus" because I am laaaaaazy.
``` 
setwd("/home/alaina/Desktop/Plants/qiime2/bothv1v2/plants_all_97denovo")
otus <- (plants_all_97denovo_otu_table_forR)
```

### 2. Normalizing the data
The OTU table contains counts of sequences belonging to each OTU in each sample. Because each sample may not have the same number of reads, you need to normalize these OTU counts to the total number of reads in the sample so that you can more accurately compare OTU composition between samples.

_Rationale:_ Sample 1 might have 1000 reads, and sample 2 might have 500 reads. If there are 400 sequences of OTU:A in sample 1 and 400 in sample 2, they actually have drastically different composition (OTU:A comprises **40% ** of the sequences in sample 1 and **80%** of the sequences in sample 2).

I know, there are more efficient ways to do this, but  this honey badger dgaf.

**First,** you need a vector containing the total number of reads in each sample, the sum of each column:
```
total_reads <- colSums(otus)
```

**Next,** you use the `scale` function to divide the values in the column by that column sum vector.
```
norm_otus <- scale(otus, center = FALSE, scale = total_reads)
```
Here's a little explanation.

The first input is the otu table which I had conveniently called `otus`. 

Then I set `center = FALSE` because "centering" the values would result in +/- values based on the average value of the column. I'm not explaining that well, but just know you need to set it to `FALSE`.

Next, I set `scale = total_reads` . This tells the function to scale the values of each column by the values in the vector of that you created with the `colSums` function.

