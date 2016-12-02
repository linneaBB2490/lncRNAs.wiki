Today we had a group meeting and we tried to run the DESeq with the lncRNA count file. There were some problems with the uppmax connection so we did not manage to run the DESeq. But we decided to try run DESeq ourselves and also read about DESeq1 and DESeq2 and see which one we are going to use for our data. 

I try ro run the data myself and it worked. 

data=read.table("/home/linneape/Project_lncRNA/counts_lncRNAs.txt" , header=TRUE)

data=data[,-1]

data1=data[,-5:-18]
$just compare the first 4 columns, SW480_parental and SW620_parental in duplicates. 

conds=c("SW620_parental", "SW620_parental", "SW480_parental", "SW480_parental")

cds = newCountDataSet(data1,conds)

cds = estimateSizeFactors(cds)

cds = estimateDispersions(cds)

res = nbinomTest(cds,"SW620_parental","SW480_parental")

$I wanted to open the result in excel and I managed to copy the file to excel using following:
write.table(res,sep="\t")
$without this command the data was not separated in different columns when copying the data to excel. 

$I also tried removing all the rows with 0 expression in all columns which I managed to do with this command:
df[!!rowSums(abs(df[-c(1:2)])),]

$But then I lost the gene_ID when some rows where deleted. It was not possible to copy the data to the excel file containing the gene_ID since some rows were removed. I will run DESeq again with the gene_ID including in the file to have this information regardless if some rows are deleted.

**Preliminary results for the first data:**
No differntially expression for any lncRNAs with a FDR less than 5%

