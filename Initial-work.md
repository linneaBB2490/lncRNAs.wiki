I downloaded the fpkm table from uppmax to my computer using following command when standing in the directory where I wanted the file:

scp linneape@milou.uppmax.uu.se:/home/linneape/fpkm_table.txt . 

I opened the file with excel. The data had both ENSEMBL and Gene ID so I checked if it was possible to characterize the lncRNAS from the Gene ID. I found out that the lncRNAS was named LINC (long intergenic noncoding RNAs). I also found out that one should use the raw data counts when doing differentially gene expression analysis. So I downloaded that file as well and opened it with excel but that file did not contain the gene ID. I copied the gene ID column to the count table and then I extracted the lincRNAs and saved it as a txt document.  

I uploaded the extracted lincRNA count txt document to uppmax with following command: 

scp /Users/linneapettersson/Desktop/Project/counts_lncRNAs.txt linneape@milou.uppmax.uu.se:/home/linneape/Project_lncRNA

Then I read the lab3 instructions and read a bit more about DESeq to understand more how to run DESeq on the data. The next step would be to try to run DESeq on the data. 