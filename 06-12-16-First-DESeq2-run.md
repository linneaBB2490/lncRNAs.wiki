###I tried to run DESeq2 on the first comparison: SW620_parental vs SW480_parental. 

###I used the following commands for the run:

countdata <- read.table("counts_lncRNAs.txt", header=TRUE, row.names=1)

countdata <- countdata[ ,-5:-18] #First comparison, first 4 columns. 

coldata <- data.frame(row.names=colnames(countdata), condition)

dds <- DESeqDataSetFromMatrix(countData=countdata, colData=coldata, design=~condition)

dds <- DESeq(dds)

res <- results(dds)	
	
res <- res[order(res$padj), ]

write.csv(res, file="diffexpr-results.csv")

###The analysis is really straight forward and really fast to do. I will analyze the whole count table since the time is not a problem. Then I will compare the differences between DESeq and DESeq2. I have also heard that limma is a new tool to analyze differential expressed genes and maybe it is a good idea to compare the results with that platform as well. 

###I found 10 lncRNAs to be differentially expressed with DESeq2 for the first comparison and 2 with DESeq2 using a padj threshold of 0.05. Further comparisons will be made. 

