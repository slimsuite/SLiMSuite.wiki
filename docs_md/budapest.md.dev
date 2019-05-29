BUDAPEST: Bioinformatics Utility for Data Analysis of Proteomics using ESTs
===========================================================================
© Richard J. Edwards 2013: <r.edwards@soton.ac.uk>.<br>
**Last Edit:** 31-JUL-13.

[TOC]

A peak inside the code
----------------------

### run()

The main `run()` method has an optional `rje_menu` menu, which then calls the main meat of the program, the `budapest()` method.

### budapest()

1. The first step is to `readMascot()`. This split the input MASCOT file into the “header” and “delimited” portions, saving as `*.mascot.txt` and `*.mascot.csv`, respectively. The results are read in from `*.mascot.csv` and peptides compressed by sequence (no modification), assigning peptides to EST “Hits” and stored in `self.dict['Hits'][prot]['Peptides']`.
2.	Extract EST Hits from the EST databases and translate Reading Frames (RF) using `self.convertESTtoRF(acc,seq)`. 
4.	BLAST (Altschul, et al., 1990) RF translations against protein database and remove incorrect RFs (see ‎3.2).
5.	For each EST identified by MASCOT, peptides derived from MASCOT searches of MS/MS data (“MASCOT peptides”) are mapped onto the corrected RF translations. Any peptides not mapping onto retained translations are removed. (These peptides will match to the raw EST six-RF translation but not the processed translations.) Any ESTs without any supporting peptides that map to RF translations are removed. 
6.	Any translations that have no supporting MASCOT peptide are removed, leaving for each EST identified with MASCOT only those RF translations that have survived the Translation/BLAST filtering and have 1+ identified peptides within them. If rfhits=T (the default) then all future processing is done on RF translations (hereon called “Hits”). Otherwise, a “Hit” constitutes an EST as a whole, considering all remaining translations together (where an EST has retained 2+ RFs).
7.	Redundancy is identified within the MASCOT identifications by identifying those Hits for which all identified peptides were also identified in another Hit (see ‎3.3). Hits are designated “Unique” if none of their peptides are found within another Hit.
8.	Hits are clustered based on sharing at least one peptide in common. 
9.	Unless `seqcluster=F`, Hits are clustered (see ‎3.4) according to:
	- Sharing a common top 10 BLAST hit (4)
	- Sharing BLAST-detectable sequence homology.
10. If `clusterfas=T` (default), sequences for each cluster are output along with the top ten BLAST hits for each translation in the cluster, and aligned using CLUSTALW or MUSCLE. 
10.	Translations are output for the Non-redundant MASCOT hits into `*.translations.fas`. These sequences are annotated with “Similar to…” the best BLAST hit, where appropriate. Peptides are marked in upper case on an otherwise lower case sequence.
11.	Unless `fiestacons=F`, FIESTA (Fasta Input EST Analysis) is used to generate consensus sequences from the EST translations (‎3.4.2). FIESTA will try to stick RF translations together by overlapping their ends and looking for a match. To be assembled, a region at least minaln long must align with minid identity.
12.	Clustered consensus sequences are then further processed by HAQESAC in conjunction with the BLAST search database to produce multiple sequence alignments and phylogenetic trees that can inform more accurate assignment of protein identities.
13.	A summary of the processed hits is output to `*.summary.txt`, while a detailed breakdown for each original MASCOT hit, including its top 10 BLAST hits, is given in `*.details.txt`. (The number of top BLAST hits reported is controlled by `topblast=X`.)

### readMascot()

This uses `rje_mascot.Mascot()` to process the file and then reads in and compresses the peptide sequences, ignoring modifications. These are stored in `self.dict['Hits'][prot]['Peptides']`.

### convertESTtoRF(acc,seq)

This uses a BLAST search to pick the best ORF(s) from an EST based on overlapping BLAST hits to a protein database. These data are stored in: 

* `self.dict['Hits']`
* `self.dict['Details']`
* `self.dict['RF']`

### convertHitsToRF()

This generates new accession numbers based on the EST ID and RF number and converts sequences. The following now have RF accession numbers in the form `newacc = '%s_RF%s' % (acc,rf)`:

* `self.dict['Hits']`
* `self.dict['Details']`
* `self.dict['RF']`
                    