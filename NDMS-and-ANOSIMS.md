### Running an NDMS and prepping to plot it.


```
setwd("/Users/alaina/Documents/1PhD/projects/Plants/E_Rv2")

# opening otu table
otus <- read.csv("plant_otus_normalized_v2.csv", sep = ",", header = TRUE)

library(vegan)

# calculating bray-curtis distance matrix
otu_dis <- vegdist(otus[,5:7989], method="bray")

# running ndms
otu_ndms <- metaMDS(otu_dis)

# prepping ndms for ggplot2
data.score <- as.data.frame(scores(otu_ndms))
data.score$sample <- otus$sample
data.score$treatment <- otus$Treatment
data.score$location <- otus$Location
data.score$version <- otus$Version
```
### Plotting the NDMS with ggplot2

```
library(ggplot2)

# creating the plot
location_plot <- ggplot() + geom_point(data=data.score, aes(y = NMDS2, x = NMDS1, colour=location))

# creating a color palette called pal1 using hex color code
pal1 <- c("#1b9e77","#d95f02","#7570b3","#e7298a")

# adding the color palette pal1 to plot
col_plot_new <- location_plot + scale_color_manual(values = pal1)

# viewing plot
col_plot_new
```
