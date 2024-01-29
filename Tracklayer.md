The goal of this page focuses on data visualization. First, I will take Jordan's DE peaks and use them to produce three plots. The second uses the BigWig files I produced using DeepTools to visualize specific regions of the genome.

## Load Packages and Set Working Directory

```
library(ggplot2)
library(ggrepel)
library(ggnewscale)
library(ggthemes)
library(dplyr)
library(patchwork)
library(EnhancedVolcano)
library(trackplot)
library(TxDb.Hsapiens.UCSC.hg38.knownGene)

setwd("~/Downloads/Jordan_ATAC_peaks/")
```

## 1. Differential Peak Visualization

### Load Results

These steps load the results files, as well as TSV file I created with the overall lengths of each of the Chromosomes. For the purpose of the final figures, I chose to exclude the X and Y chromosomes. Additionally, there is an error with the LFC results, and I multiplied them by -1 to correct it. Note that I used a different file name than the real file name for Jordan's data for privacy reasons.

After loading the peak files, we will need to account for their location in the greater Manhattan plot. This is the point of getting the cumulative positions, which will then be added to the start of each peak for visualization purposes.

```
results <- readxl::read_xlsx("Jordan_DEPeaks.xlsx")
results$Chromosome <- sub("^", "chr", results$Chromosome)
results$Chromosome <- factor(results$Chromosome, levels = unique(results$Chromosome))

chrom_positions <- read.delim("chrom_positions.tsv", header = TRUE)
chrom_positions$cumulative_pos <- cumsum(c(0, head(chrom_positions$end, -1)))
chrom_order <- chrom_positions$chr
chrom_positions <- chrom_positions[chrom_positions$chrom != "chrX" & chrom_positions$chrom != "chrY",]
colnames(chrom_positions) <- c("Chromosome", "Chr_End", "Cumulative_Pos")

results <- merge(results, chrom_positions, by = "Chromosome")
results$Cumulative_Pos <-results$Cumulative_Pos + results$Start
results$Chromosome <- factor(results$Chromosome, levels = chrom_order)
colnames(results) <- make.names(colnames(results))
results <- results[order(results$Chromosome),]
results <- results[results$Chromosome != "chrX" & results$Chromosome != "chrY",]
results$shrunkenLog2FC.Lo.Hi<- results$shrunkenLog2FC.Lo.Hi * -1

axis_order <- results |>
  group_by(Chromosome) |>
  summarize(Center = mean(Cumulative_Pos))

odd_color <- "darkblue"
even_color <- "lightblue"
nonsig_odd <- "darkgray"
nonsig_even <- "lightgray"

unique_chromosomes <- sort(unique(results$Chromosome))
chrom_colors <- ifelse(as.numeric(unique_chromosomes) %% 2 == 0, even_color, odd_color)
nonsig_chrom_colors <- ifelse(as.numeric(unique_chromosomes) %% 2 == 0, nonsig_even, nonsig_odd)
```

### 1a. Manhattan Plot

For this plot, I am going to add labels for the top 20 most significant genes (by pAdj. value). Colors are based on chromosome number.

```
overall_top <- results %>%
  arrange(padj.Hi.Lo) %>%
  head(20)

man_plot_1 <- ggplot(results, aes(x = Cumulative_Pos, y = -log10(padj.Hi.Lo), color = Chromosome)) +
  geom_point() +
  geom_label_repel(data = overall_top, aes(x = Cumulative_Pos, y = -log10(padj.Hi.Lo), label = Gene.Name), color = "black",  box.padding = 0.5, max.overlaps = 15) +
  geom_hline(yintercept = -log10(0.05), linetype = "dashed", color = "red") +
  scale_x_continuous(labels = gsub("chr", "", axis_order$Chromosome), breaks = axis_order$Center, expand = c(0.1, 0)) +
  scale_y_continuous(expand = c(0.1,0)) +
  scale_color_manual(values = chrom_colors) +
  labs(x = "Coordinate", y = "-log10(Padj)", title = "Manhattan Plot") +
  theme_bw() +
  theme(axis.text.x = element_text(angle = 60, size = 8, vjust = 0.5),
        panel.border = element_blank(), panel.grid.major = element_blank(),
        panel.grid.minor = element_blank(), axis.line = element_line(colour = "black"),
        legend.position = "none",
        text = element_text(size = 16))

man_plot_1 <- man_plot_1 + coord_capped_cart(bottom='right', left='none', gap = 0.15)

ggsave("DE_Manhattan_Plot.pdf")
```

### 1b. "Charleston Plot"

Based on Jordan's requests, I've created a second Manhattan plot with some conditions. First, any peak that is not deemed significant (pAdj > 0.05) will be colored alternating shades of gray to maintain the color separation established in the previous plot. The significant peaks will then be colored based on their log fold change (LFC), and labels will be added for the top 5 most open (or negative LFC) and top 5 most closed (or positive LFC).

```
LFC_scale <- scale_color_gradient2(low = "darkblue", mid = "lightgray", high = "darkred", na.value = "darkgray", midpoint = 0) # Blue to white to red color scale

overall_pLFC <- results %>%
  arrange(-shrunkenLog2FC.Lo.Hi) %>%
  head(5)

overall_nLFC <- results %>%
  arrange(shrunkenLog2FC.Lo.Hi) %>%
  head(5)

man_plot_2 <- ggplot(results, aes(x = Cumulative_Pos, y = -log10(padj.Hi.Lo), color = shrunkenLog2FC.Lo.Hi)) +
  geom_point() +
  scale_x_continuous(labels = gsub("chr", "", axis_order$Chromosome), breaks = axis_order$Center, expand = c(0.1, 0)) +
  scale_y_continuous(expand = c(0.1,0)) +
  LFC_scale +
  labs(x = "Coordinate", y = "-log10(Padj)", title = "Charleston Plot", color = "LFC") +
  theme_bw() +
  theme(axis.text.x = element_text(angle = 0, hjust = 1),
        panel.border = element_blank(), panel.grid.major = element_blank(),
        panel.grid.minor = element_blank(), axis.line = element_line(colour = "black"),
        text = element_text(size = 20)) +
  new_scale_color() +
  geom_point(data = subset(results, padj.Hi.Lo > 0.05), aes(x = Cumulative_Pos, y = -log10(padj.Hi.Lo), color = Chromosome), show.legend = FALSE) +
  geom_label_repel(data = overall_pLFC, aes(x = Cumulative_Pos, y = -log10(padj.Hi.Lo), label = Gene.Name), color = "darkred", box.padding = 0.5, max.overlaps = 15) +
  geom_label_repel(data = overall_nLFC, aes(x = Cumulative_Pos, y = -log10(padj.Hi.Lo), label = Gene.Name), color = "darkblue", box.padding = 0.5, max.overlaps = 15) +
  geom_hline(yintercept = -log10(0.05), linetype = "dashed", color = "red") +
  scale_color_manual(values = nonsig_chrom_colors) +
  theme(axis.text.x = element_text(angle = 60, size = 8, vjust = 0.5),
        text = element_text(size = 16))

man_plot_2 <- man_plot_2 + coord_capped_cart(bottom='right', left='none', gap = 0.15)
  
ggsave("DE_Manhattan_Plot_LFC.pdf")
```

### 1c. Volcano Plot

In keeping with the purpose of the "Charleston Plot," I made a Volcano Plot to help visualize the most significant peaks with the greatest LFCs.

```
volc_plot <- EnhancedVolcano(results,
                             lab = results$Gene.Name,
                             x ="shrunkenLog2FC.Lo.Hi",
                             y = "padj.Hi.Lo",
                             title = "Stiff vs. Soft",
                             pointSize = 3.0,
                             labSize = 6.0,
                             col=c('grey', 'black', 'blue3', 'red3'),
                             colAlpha = 1,
                             legendLabels=c('NotSig','Log2FC','p-val',
                                            'p-val&Log2FC'),
                             legendPosition = 'bottom',
                             legendLabSize = 16,
                             legendIconSize = 5.0)

ggsave("DE_Volcano_Plot.pdf", height = 12, width = 12)
```

## 2. Visualize Peaks with BigWig Files

### Load BigWigs with TrackPlot

```
bigWigs <- c("bigWigs/1_0CA5_01UBMUSC_Hi-4-HCF_ATAC_hs_i225_UCSC.bw", 
             "bigWigs/2_0CA6_01UBMUSC_Hi-5-HCF_ATAC_hs_i226_UCSC.bw", 
             "bigWigs/3_0CA7_01UBMUSC_Hi-6-HCF_ATAC_hs_i227_UCSC.bw", 
             "bigWigs/4_0CA8_01UBMUSC_Lo-4-HCF_ATAC_hs_i228_UCSC.bw", 
             "bigWigs/5_0CA9_01UBMUSC_Lo-5-HCF_ATAC_hs_i229_UCSC.bw", 
             "bigWigs/6_0CAA_01UBMUSC_Lo-6-HCF_ATAC_hs_i230_UCSC.bw")

bigWigs <- read_coldata(bws = bigWigs, build = "hg38")
```

### 2a. Overall Plot of MYH10

```
t1 <- track_extract(colData = bigWigs, gene = "MYH10")
track_cols <- c("grey", "grey", "grey", "darkblue", "darkblue", "darkblue")

pdf(file = "bw_plot_MYH10.pdf")
track_plot(summary_list = t1, col = track_cols, show_ideogram = TRUE)
dev.off()
```

### 2b. "Zoomed Out" Plot

```
MYH10_out <- "chr17:8454224-8650761"
t2 <- track_extract(colData = bigWigs, loci = MYH10_out)

pdf(file = "bw_plot_MYH10_zoomOut.pdf")
track_plot(summary_list = t2, col = track_cols, show_ideogram = TRUE)
dev.off()
```

### 2c. "Zoomed In" Plot

```
MYH10_in <- "chr17:8538000-8550000"
t4 <- track_extract(colData = bigWigs, loci = MYH10_in)

pdf(file = "bw_plot_MYH10_zoomIn.pdf")
track_plot(summary_list = t4, col = track_cols, show_ideogram = TRUE, y_max = 100)
dev.off()
```