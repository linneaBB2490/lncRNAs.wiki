$Now I have managed to run both DESeq and DESeq2 and it is really straight forward. Now I wanted to play around with the results and try to make a Volcanoplot. I used the following command for making the plot:

with(res, plot(log2FoldChange, -log10(pvalue), pch=20, main="Volcano plot", xlim=c(-10,10)))

$ Add colored points: red if padj<0.05, orange of log2FoldChange>1, green if both)

with(subset(res, padj<.05 ), points(log2FoldChange, -log10(pvalue), pch=20, col="red"))

with(subset(res, abs(log2FoldChange)>1), points(log2FoldChange, -log10(pvalue), pch=20, col="orange"))

with(subset(res, padj<.05 & abs(log2FoldChange)>1), points(log2FoldChange, -log10(pvalue), pch=20, col="green"))

$Volcanoplot on all the genes, SW620_parental vs SW480_parental

![](https://cloud.githubusercontent.com/assets/24250437/21005502/62472290-bd35-11e6-8778-bd7b6be69bcb.jpg)

$The project is really straightforward, we already got the count_table from NGI, so they had done all the analysis. We are now planning to do the analysis from the beginning. NGI used topHat for the alignment nut we are planning to use star. So now the group will focus on running Star on the raw data. 

