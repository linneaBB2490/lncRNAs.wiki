I ran the DESeq on SW620 treated with DMSO and SW620 treated with E2 using following commands after loading the DESeq. 

data2=data[,13:16]
$just compare the columns 13-16

conds1=c("SW620_DMSO", "SW620_DMSO", "SW620_E2", "SW620_E2")

cds1 = newCountDataSet(data2,conds1)

cds1 = estimateSizeFactors(cds1)

cds1 = estimateDispersions(cds1)

res1 = nbinomTest(cds,"SW620_DMSO","SW620_E2")

write.table(res,sep="\t") $so the data could be copied to excel. 

Between these two conditions some lncRNAs where differentially expressed with a FDR lower than 5%. 

The next step is to run DESeq2 on the same data to see if the same results are obtained. I will also extract the lncRNAs that are differentially expressed between the conditions and read about them to see if they are known to be connected with e.g. colon cancer or cancer development. 