#Building Star indices
Over the weekend I have tried to make the Star indices but I struggled a bit and needed to read more, but today I managed. 

##Download and installation of Star
wget https://github.com/alexdobin/STAR/archive/STAR_2.4.0f1.tar.gz
tar xf STAR_2.4.0f1.tar.gz
rm STAR_2.4.0f1.tar.gz
chmod 755 STAR-STAR_2.4.0f1/bin/MacOSX_x86_64/STAR
ln -s STAR-STAR_2.4.0f1/bin/MacOSX_x86_64/STAR star

##Download GRCh38 FASTA files
wget ftp://ftp.ensembl.org/pub/release-77/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.{1..22}.fa.gz
wget ftp://ftp.ensembl.org/pub/release-77/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.{MT,X,Y}.fa.gz
gunzip -c Homo_sapiens.GRCh38.dna.chromosome.* > GRCh38_r77.all.fa

##Download the annotation file
wget ftp://ftp.ensembl.org/pub/release-77/gtf/homo_sapiens/Homo_sapiens.GRCh38.77.gtf.gz
gunzip Homo_sapiens.GRCh38.77.gtf.gz

#Following sbatch script was used 

#!/bin/bash
# Run the script like this:
# sbatch <OPTIONS> sbatch_template.sh
# Where the OPTIONS are all of:
#SBATCH -A g2016025 #SBATCH -t 2:00:00 #SBATCH -p node #SBATCH -o star.aln.out
#SBATCH -p node -n 8
#SBATCH --mail-type=All
#SBATCH --mail-user=linnea.pettersson@scilifelab.se

module load bioinfo-tools module load star

cd /home/linneape/myNGSdir

STAR --runThreadN 8 --runMode genomeGenerate --genomeDir data/GRCh38/star_indices_overhang100/ --genomeFastaFiles data/GRCh38/sequence/GRCh38_r77.all.fa --sjdbGTFfile data/GRCh38/annotation/Homo_sapiens.GRCh38.77.gtf --sjdbOverhang 99

The job was finishes successfully and I got a SAindex. Tomorrow I will try to align the RNA-seq reads to the genome. 



