11 January 2023


Using a combination of GTscore and microhaplot to evaluate primer pairs for the BFAL GTseq panel.


## GTscore

I used the AmpliconReadCounter.pl script with first my R1 .fastq files and then my flashed (combined) R1&R2 .fastq files, making the assumption that if the primer sequence is found in the R1 files many more times than it is found in the combined merged files, then there is a bunch of off-target priming that could be contributing to dimer.

For the required primerProbeFile.txt file, I used the FWD primer sequences for each locus and the ploidy, and then left everything else blank.

I generated the sampleList.txt file using `ls *R1* > ../sampleListR1.txt`. That outputs the gzipped file list, so I'll use that flag for the AmpliconReadCounter.pl script.

Go ahead an use an interactive shell for this...

`srun -c 2 -t 03:00:00 --pty /bin/bash`

And then run the perl script:

`perl scripts/AmpliconReadCounter.pl -p primerProbeFile.txt -files sampleListR1.txt -i fastqgz -outDir GTscore`

Put the output from that first iteration in a new directory inside 'GTscore' called 'R1.'

Then do the same thing, but with the input files the flashed "extended frags."
`ls BFALgtseq_test2_flash/*extended* > sampleListFlashed.txt`

`perl scripts/AmpliconReadCounter.pl -p primerProbeFile.txt -files sampleListFlashed.txt -i fastqgz -outDir GTscore`

The only output file from GTscore that I was interested in was the GTscore_locusSummary.txt. I compared the "primer reads" from the R1 files and the flashed files in Rstudio.


## Some important additions:

23 January 2023

#### R1 files

*It seems that using the gzipped R1 files can produce wonky results. Best to unzip them first.

`(base) [dbaetscher@sedna rawdata]$ pigz -d *R1*.gz`
`(base) [dbaetscher@sedna BFAL_gtseq]$ ls gtseq_test3/rawdata/*R1* > gtseq_test3/sampleListR1.txt`

Make the output directory: 
`(base) [dbaetscher@sedna gtseq_test3]$ mkdir GTscore`

Try running the script from the parent BFAL_gtseq directory and pointing to the appropriate locations. [this didn't work - I moved the .pl script to the gtseq_test3 directory]

`perl scripts/AmpliconReadCounter.pl -p primerProbeFile.txt -files gtseq_test3/sampleListR1.txt -outDir GTscore`


### Now for the flashed files

(base) [dbaetscher@sedna gtseq_test3]$ ls BFALgtseq_test3_flash/*.extendedFrags.fastq.gz > sampleListFlashed.txt

(base) [dbaetscher@sedna gtseq_test3]$ perl AmpliconReadCounter.pl -p ../primerProbeFile.txt -files sampleListFlashed.txt -i fastqgz -outDir GTscore
