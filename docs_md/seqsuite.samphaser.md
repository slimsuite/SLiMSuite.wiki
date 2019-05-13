# SAMPhaser Documentation 

```
# See below for name and description
# Copyright (C) 2016 Richard J. Edwards <redwards@cabbagesofdoom.co.uk>
#  
# This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License
# as published by the Free Software Foundation; either version 2 of the License, or (at your option) any later version.
# 
# This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied
# warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License along with this program; if not, write to 
# the Free Software Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA  02110-1301  USA
#
# Author contact: <seqsuite@gmail.com> / School of Biotechnology and Biomolecular Sciences, UNSW, Sydney, Australia.
#
# To incorporate this module into your own programs, please see GNU Lesser General Public License disclaimer in rje.py
```

This is the draft documentation for:

```
Module:       SAMPhaser
Description:  Diploid chromosome phasing from SAMTools Pileup format.
Version:      0.4.5
Last Edit:    30/06/17
Copyright (C) 2016  Richard J. Edwards - See source code for GNU License Notice
```

## Function:

_Add summary of SAMPhaser function here. Details will be in docs below_

## Commandline:

_Check defaults then remove this message._

    ### ~ Input/Output options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    seqin=FASFILE   : Input genome to phase variants in []
    pileup=FILE     : Pileup file of reads against input genome. []
    basefile=FILE   : Root of output file names (same as Pileup input file by default) []
    mincut=X        : Minimum read count for minor allele (proportion of QN if <1) for pileup parsing [0.1]
    absmincut=X     : Absolute minimum read count for minor allele (used if mincut<1) [2]
    indels=T/F      : Whether to include indels in "SNP" parsing [True]
    ### ~ Phasing options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    phasecut=X      : Minimum read count for minor allele for phasing (proportion of QN if <1) [0.25]
    absphasecut=X   : Absolute minimum read count for phasecut (used if phasecut<1) [5]
    phaseindels=T/F : Whether to include indels in "SNP" phasing [False]
    snperr=X        : Probability of an incorrect (biallelic) SNP call for individual read nucleotides [0.05]
    snpcalc=X       : Max number of SNPs to use for read probability calculations (fewer = quicker) [10]
    trackprob=X     : Min probability for assigning a read/SNP to Track A/B [0.95]
    ### ~ Unzipping options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    minsnp=X        : Min number of SNPs per phased haplotype block [5]
    endmargin=X     : Extend block ends within X nucleotides of sequence ends [10]
    unzipcut=X      : Minimum read count for allele for unzipping haplotigs (proportion of QN if <1) [0.1]
    absunzipcut=X   : Absolute minimum read count for unzipcut (used if unzipcut<1) [3]
    minhapx=X       : Minimum mean coverage for haplotig [5]
    halfhap=T/F     : Whether to allow "half haplotigs" where one halpotig in a pair is removed by minhapx [True]
    rgraphics=T/F       : Whether to generate PNG graphics using R. (Needs R installed and setup) [True]
    ### ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###

## History
    # 0.0.0 - Initial Compilation.
    # 0.1.0 - Updated SAMPhaser to be more memory efficient.
    # 0.2.0 - Added reading of sequence and generation of SNP-altered haplotype blocks.
    # 0.2.1 - Fixed bug in which zero-phasing sequences were being excluded from blocks output.
    # 0.3.0 - Made a new unzip process.
    # 0.4.0 - Added RGraphics for unzip.
    # 0.4.1 - Fixed MeanX bug in devUnzip.
    # 0.4.2 - Made phaseindels=F by default: mononucleotide indel errors will probably add phasing noise. Fixed basefile R bug.
    # 0.4.3 - Fixed bug introduced by adding depthplot code. Fixed phaseindels bug. (Wasn't working!)
    # 0.4.4 - Modified mincut=X to adjust for samtools V1.12.0.
    # 0.4.5 - Updated for modified RJE_SAMTools output.

## How SAMPhaser works


## Running SAMPhaser

The basic SAMPhaser run command needs a genome sequence (`seqin=FASFILE`) and pileup file (`pileup=FILE`):

    python ~/slimsuite/dev/samphaser.py -seqin <genome.fasta> -pileup <genome.pileup>

SAMPhaser then runs 4 main phases:

1. [Pileup parsing](#parsing).
2. [Phasing](#phasing).
3. [Unzipping](#unzipping).
4. [Report generation](#report).

**NOTE:** If the `*.blocks.tdt` output file is found, SAMPhaser will load this and skip straight to the unzipping step. Otherwise, if the `rje_samtools` output (below) is already present, it will be read in and reused (skipping the parsing step) unless `force=T`.


<a name="input"></a>
### SAMPhaser input

**Genome fasta file.** This should be in standard fasta format.

_Check for SAMPhaser-specific needs._

**Pileup file.** This should have reads mapped again the genome file given. Example commands to generate this file are given in the **Pileup parsing** section.

If the `*.blocks.tdt` output file is found, SAMPhaser will load this and skip straight to the unzipping step. Otherwise, if the `rje_samtools` output (below) is already present, it will be read in and reused unless `force=T`.

<a name="output"></a>
### SAMPhaser output

Pileup parsing by `rje_samtools` generates the following outputs:

* `*.rid.tdt` = A table of individual read start/stop positions. (**NOTE:** SAMPhaser expects this to have been generated from the sorted pileup file. If you have previously generated this from an unsorted SAM file, you may need to delete it so that it is remad.
* `*.Q30.10.snponly.bFiT.tdt` = A table of SNP frequencies. This suffix is generated by default settings. The `QX.N.` part is from the `rje_samtools` settings `qcut=X` and `minqn=X`. `bXiX` marks whether `biallelic=T/F` and `indels=T/F`.

_Update to include some example output:_

            #==> S288C-ISH.chrI.Q30.10.tdt <==
            #Locus	Pos	Ref	N	QN	Seq	Dep	RID
            #chrI_YEAST__BK006935	26	A	148	148	A:107|C:2	0.74	A:2,3,6,7,8,9,10,12,14,15,17,18,19,20,21,22,23,25,28,29,30,32,34,35,36,37,38,39,40,41,42,43,44,45,46,47,48,50,51,52,53,54,55,56,57,58,59,60,61,62,63,64,65,68,70,71,73,75,76,79,80,81,82,83,84,85,86,87,88,89,90,91,92,93,94,95,98,99,100,102,103,104,106,108,110,112,116,117,119,120,121,123,124,125,128,129,131,132,135,136,137,138,140,142,146,147,148|C:78,127
            #
            #==> S288C-ISH.chrI.QC.tdt <==
            #Qual	Count
            #1	0
            #
            #==> S288C-ISH.chrI.rid.tdt <==
            #RID	Locus	Start	End
            #chrI_YEAST__BK006935	176	61	351

SAMPhaser then generates the following additional output files. By default, file prefixes match that of `pileup=FILE`. This is over-ridden with `basefile=X`, which will also set the logfile name unless `log=X` is also used.

_!Add output here!_

* # Load/use data from the *.blocks.tdt output
            #Locus	Block	Track	Start	End	HapStart	HapEnd	SNP
            #chrXII_YEAST__BK006945	1	A	1	468925	176	450984	176:G|11572:G|11993:C|13147:G|13381:G|13486:A|13571:...

* `*.haplotigs.tdt`

            #i# Use RID assignments from *.haprid.tdt
            #># RID     Locus   Start   End     Block   Track   pTrack  SNP
            #># 1       chrI_YEAST__BK006935    1       12483   15      B       0.997237569061  119:G|530:G|929:C|1263:T|1645:A|1779:T|2068:A|2137:A|2207:G|2295:C|2377:A|3049:T|3279:A|3518:A|4508:C|4696:A|4907:G|5446:T|5811:C|6645:A|6785:G|6972:A|11676:A|11732:A|11835:G|11997:A

* `*.'%s.haplotigs.fas' % self.baseFile()` = Phased and unzipped haplotig sequences

<a name="parsing"></a>
### Pileup Parsing
SAMPhaser uses the `rje_samtools.SAMTools` class (`rje_samtools.py`) to parse a `*.pileup` file created from a SAM file by SAMTools (example with `seqin=genome.fasta pileup=genome.pileup`):

```
samtools faidx genome.fasta                          # Index genome
samtools view -bo genome.bam -S genome.sam"          # Convert SAM to BAM
samtools sort -@ 16 -f genome.bam genome.sort.bam    # Sort BAM file (16 threads)
samtools index -b genome.sort.bam                    # Index sorted BAM file
samtools mpileup -BQ0 -d10000000 -f genome.fasta genome.sort.bam > genome.pileup  # Make Pileup file.
```

`rje_samtools` is given a new default setting of `mincut=0.1`. This means that the default parsed file will contain all variable positions where the minor allele frequency is at least 10% (`mincut=X`) and has at least 2 reads (`absmincut=X`). SAMPhaser needs the `*.rid.tdt` file generated by `rje_samtools` and thus sets: `rid=T snponly=T`. 

Although SAMPhaser by default only considers biallelic SNPs, `biallelic=F` is set by default as non-biallelic positions are used during the unzipping process to modify the haplotig sequences. Likewise, `indels=T` is used by default, which affects the unzipping process but not phasing. The `phaseindels=T/F` controls whether to include indels in "SNP" phasing, [default: False]. **NOTE:** `indels=F` will also set `phaseindels=F` by removing indels from the parsed pileup file.

Following `rje_samtools` parsing, SAMPhaser performs additional filtering of the parsed SNPs, reducing them to postions with _exactly 2 alleles_ with a minimum frequency of `phasecut=X` (default=0.25) and minimum read count of `absphasecut=X` (default=5). If `phaseindels=F` (default) then positions are restricted to those with two non-gap characters.


<a name="phasing"></a>
### SNP Phasing

Following SNP parsing, SAMPhaser performs the phasing step. This is done by iteratively assigning alleles and reads to haplotypes, which are labelled `A` and `B`.

The SNP table has the following fields added:

* `V1` = Allele 1
* `R1` = List of RID for allele 1
* `A1` = Probability of Track A for Allele 1
* `V2` = Allele 2
* `R2` = List of RID for allele 2
* `A2` = Probability of Track A for Allele 2
* `Block` = Assigned haplotype block

The RID table has the following fields added:

* `A` = Prob of trackA
* `B` = Prob of trackB
* `SNP` = List of SNPs (pos,allele)
* `Block` = Haplotype Block

Initially, each read is given an equal 50% probability of being in track A and B and alleles of first SNP are assigned to tracks. The reference allele of the first SNP defines track A.

SAMPhaser works through each locus in turn and then through each SNP position in order. For each position, SAMPhaser iteratively calculates the probability that each allele is in Track A given the Track A probabilities for reads containing that allele, and then the probability that each read is in Track A given the Track A probabilities for the alleles that read contains. (See `snpA` and `readA` calculations, below.

Each time the read probabilities are calculated, the last `snpcalc=X` SNPs have their allele assignment probabilities recalculated. This also sets the number of alleles used to calculate read assignment probabilities. By default, the last 10 SNPs are used for this purpose.

_Increasing `snpcalc=X` is expected to make calculations more accurate at the cost of speed. Future work may compare different `snpcalc=X` settings more directly._

This progresses until all SNPs have been processed. If at any point, all reads with 1+ processed SNP positions reach their ends before another SNP is reached, a new phasing block is started.

This ends with the log statement for each LOCUS:

    #PHASE - Phased X LOCUS SNPs: N phased total haplotype blocks

The next step is to resolve these draft blocks into the final haplotype blocks where there is sufficient support. Where the probability of assignment of a read to TrackA or TrackB meets the `trackprob=X` cutoff (95% by default), that read is assigned to that block. SNPs are likewise assigned to tracks if the probability satisfies `trackprob=X`. The extent of the block is then calculated. This corresponds to two distinct length concepts:

1. The phase block itself is defined by the extreme positions of the SNPs in that block (`HapStart` and `HapEnd`). This will be identical for each Track.

2. The track block is defined by the extreme starts and ends of the mapped reads assigned to that track (`Start` and `End`). Each track will extend beyond each end of the phase block. Adjacent blocks will generally overlap in terms of read coverage and thus have overlapping ends, even though a lack of SNPs between them allows the phase blocks to merge.

_Summarise output: detail in Output section._

            riddb.saveToFile(filename='%s.haprid.tdt' % self.baseFile(),sfdict={'pTrack':3})

            bdb.setFields(['Locus','Block','Track','Start','End','HapStart','HapEnd','SNP'])

            snpdb.setFields(['Locus','Block','Pos','Ref','A','B','nA','nB','pA'])

            snpdb.saveToFile(filename='%s.hapsnp.tdt' % self.baseFile(),sfdict={'pA':3})
            bdb.saveToFile()




**snpA calculation.** This sets the probability of each allele in the SNP position under consideration being trackA, using:

1. The list of RIDs currently being phased.
2. The probability of an incorrect (biallelic) SNP call for individual read nucleotides, set by `snperr=X` (default=0.05).

If there are no RIDs currently being phased, a new phase block will be started. In this case, the Reference allele (_e.g._ the one matching the `seqin=FILE` sequence) is defined as Track A. If neither allele matches the reference, Allele 1 is set as Track A.

Assuming there are reads currently being phased, the raw TrackA:TrackB likelihood ratio is calculated for each allele. For each allele:

* `pA` = exp( sum-over-reads-with-allele[ math.log(rp*(1-erate) + (1-rp)*erate) ] )
* `pB` = exp( sum-over-reads-with-allele[ math.log((1-rp)*(1-erate) + rp*erate) ] )

where `rp` is the probability that a given read is Track A and erate is the probability of an incorrect (biallelic) SNP call set by `snperr=X`. For each calculation, only reads with the alleles under consideration at that position are included, _i.e._ sequencing errors will be ignored from the calculation (unless they generate the _wrong_ allele).

This works on the principle that each read has an `erate` probability of having the "wrong" allele. Therefore the TrackA probability for a given read is the combination of the TrackA read probability if the allele is correctly assigned, `rp*(1-erate)`, plus the probability that the read is TrackB and the allele is incorrect, `(1-rp)*erate`. The overall likelihoods are the product of these values over all reads with that allele.

The likelihood ratios of `pA` and `pB` are then normalised to sum to 1.0. The TrackA (`pa`) probabilities for the two alleles are then normalised to sum to 1.0 and the normalised value assigned as the `snpA` probability for that allele.


**readA calculation.** This sets the probability that a read is in Track A, given:

1. The list of alleles in the read. This is restricted to the last `snpcalc=X` SNP positions that have been calculated.
2. The probability of an incorrect (biallelic) SNP call for individual read nucleotides, set by `snperr=X` (default=0.05).

For each assessed SNP in the read (up to the last `snpcalc=X`), the probability of that allele being from each track is calculated in a similar way to the `snpA` calculations:

`ra` = pa*(1-erate) + (1-pa)*erate
`rb` = (1-pa)*(1-erate) + pa*erate 

The overall `ra` and `rb` values are the product across all SNPs considered. These are then normalised to sum to 1.0.



<a name="unzipping"></a>
### Haplotig unzipping

Once phasing has been performed, the final step is to "unzip" the contigs into their haplotigs. SAMPhaser does this fairly crudely, and so it is important to do additional read mapping and error correction after unzipping. Only phase blocks with at least `minsnp=X` SNPs will be unzipped. Regions that are not unzipped are output as "Collapsed" (`C`) blocks.

The unzip process works by:

1. Identifying all the reads associated with a given phase block track. (The `*.haprid.tdt` file.)

2. Filtering haplotigs are filtered on the basis of depth of coverage. For each haplotig, the mean depth of coverage (e.g. summed read lengths divided by haplotig block length) is calculated. If this depth of coverage is less than `minhap=X` (default=5) then that haplotig is discarded.

3. Following haplotig filtering, there is the option to drop "orphan" haplotigs that are no longer phased into two haplotypes. This is controlled by `halfhap=T/F`. By default (True), "half haplotigs" are retained. **NOTE:** Setting `halfhap=F` might leave missing coverage in the final output. It is primarily used when output needs matched A & B haplotigs for assessment of phasing.

4. Extension. If a haplotig starts or terminates near the very end of the contig, it will be extended. This is controlled by the `endmargin=X` setting. The default is 10, i.e. a block will be extended by up to 10 nt to reach the start or end of the phased contig.

5. "Collapsed" (C) blocks are established based on the reads that do not fall into phased blocks. All the RIDs associated with a given locus are identified and reduced to the set that are not assigned to a phased track. Unassigned reads are then checked against phase blocks and any reads wholly contained within a phased haplotig (`Start` to `End`) are removed. **Note:** The full length is used for this, not just the phased region. This is to prevent short reads that fall outside the phased SNPs adding lots of small "C" regions that wholly overlap with phased A/B tracks.

6. Unzipped sequences are generated and output to `*.haplotigs.fas`. The reference sequence is used for the basis of the these sequences. Each allele for each SNP is considered and the dominant allele for a given haplotype is selected. If it has at least `unzipcut=X` (and `absunzipcut=X` if `unzipcut` < 1) `QN` reads supporting it then it is assigned to the haplotig. The final haplotig sequence is the original contig sequence with any assigned non-reference alleles substituted in at the appropriate positions. Deletions (`-` alleles) are cut out of the sequence and so it may end up shorter than the original contig. Insertions (`+N` and longer deletions `-N`) are not currently handled and are ignored; for this reason, it is important to re-map reads and correct the final haplotig sequences, e.g. with Quiver.

7. Finally, the subsets of reads assigned to haplotypes are used to generate new haplotype-specific read depth data. If `rgraphics=T` these will also be plotted for each locus. Because not all reads can be confidently assigned to a phased track, the summed depth of `A`+`B` tracks may not reach the total read depth for a given part of the original contig. Note also that positions in these plots are relative to the original contig, not the haplotig sequences, which may be shortened due to deletions.

**Planned update:** Due to structural variants and rearrangements, it is possible for one haplotig to completely lose coverage for large chunks. In future, there will be an option to split up these haplotigs on these regions.

<a name="report"></a>
### HTML report generation

SNPs are plotted in the frequency and colour of the track that is different from the Reference sequence. If both alleles are non-Reference, the combined frequency is plotted in the colour of Track C.

```
                if self.getBool('RGraphics'): self.report()


#########################################################################################################################
    def report(self):   ### Generates HTML reports of SAMPhaser haplotigs
        '''Generates HTML reports of SAMPhaser haplotigs.'''
        try:### ~ [0] Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            self.devLog('#RUN','report',debug=False)
            db = self.db()
            self.printLog('#~~#','## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~ SAMPhaser Report HTML ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##')
            ## ~ [0a] Setup file paths ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            hfile = '%s.report.html' % self.baseFile()
            if rje.exists(hfile) and not self.force():
                self.printLog('#HTML','HTML report found: %s' % hfile)
                return True
            # plotbase will point to files within the PAGSAT plots folder
            basename = self.baseFile(strip_path=True)
            plotbase = '%s.haplotigs.Plots/%s' % (self.baseFile(),basename)
            ## ~ [0b] Check for required files ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            #i# Not all files are listed but these should indicate that things have run correctly.
            wanted = ['haplotigs.tdt']  # Summary delimited text file
            for wext in wanted:
                wfile = '%s.%s' % (self.baseFile(),wext)
                if not os.path.exists(wfile): raise IOError('Cannot find %s!' % wfile)

            #!# Edited to here #!#

            ## ~ [0c] Setup HTML ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            #!# Consider making an HTML table where each entry is a section, with fields:
            #!# |-- Section, Order, Link, LinkDesc, HTML
            sectdata = {}   # Start with a secdata{Link, LinkDesc, HTML} dictionary that could become table.dict['Data']

            #i# Each section should have a description in the desc dictionary and a corresponding <a name=""> xref.
            sections = ['Contents','Summary Table','Haplotig Plots']
            #i# links is a dictionary to link the TEXT description to ANAME when the latter is not just the first word of TEXT
            links = {}
            #i# desc is a dictionary of ANAME identifiers and the corresponding mouseover description (title="X")
            #i# These are now laid out in order of appearance:
            desc = {'contents':'Report contents and quick links',
                    'summary':'Summary table of phased haplotigs',
                    'haplotig':'Plots of haplotig read depth and SNPs against parent sequence'
                    }
            #i# hlink is HTML that can be repeated in each section.
            #i# The link identifier should be used with <a name=""> at the start of the section.
            hlink = ['<p>','Quick Links:']
            for section in sections:
                if section in links: link = links[section]
                else: link = string.split(section)[0].lower()
                hlink.append('~ <a href="#%s" title="%s">%s</a>' % (link,desc[link],section))
                sectdata[section] = {'Link':link, 'LinkDesc':desc[link],
                                     'LinkHTML':'<a href="#%s" title="%s">%s</a>' % (link,desc[link],section),
                                     'HTML':[]}  # This will need to be joined at the end.
            hlink += ['</p>','']
            hlink = string.join(hlink,'\n')
            #i# Elsewhere, a link to the top can be provided:
            toplink = '[<a href="#head" title="Return to top of page">Top</a>]'

            ## ~ [0d] Sort out sequence links and PNG files ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            #i# Each locus gets its own <A NAME="Locus"> link subsection with its PNG file.
            #i# These should be linked from the summary tables.
            hapdb = db.copyTable(self.db('haplotigs',add=True,mainkeys=['Block','Track']),'HapSummary')
            hapdb.dataFormat({'Block':'int','Start':'int','End':'int','HapStart':'int','HapEnd':'int','nSNP':'int','nRID':'int','MeanX':'num'})
            hapdb.remakeKeys()
            hapfields = hapdb.fields()
            #># Locus	Block	Track	Start	End	HapStart	HapEnd	Haplotig	HapAcc	nSNP	nRID	MeanX
            tdtitle = {'Locus':'Sequence/Locus Accession Number',
                       'HapAcc':'Sequence name'}
            # Replace certain field values with <a href="#xxx"> links to PNGs
            # Use # for sorting the order
            hapdb.addFields(['PNG','Link'])
            for entry in hapdb.entries():
                entry['PNG'] = '%s.haplotigs.%s.png' % (plotbase,entry['Locus'])
                entry['Link'] = '<a href="#%s" title="%s">%s</a>' % (entry['Locus'],entry['Locus'],entry['Locus'])

            ### ~ [1] ~ Contents ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            #i# Report contents and quick links to sections
            section = 'Contents'
            if section in sections:
                hbody = sectdata[section]['HTML']
                hbody += ['<a name="%s"></a><h2 title="%s">%s %s</h2>' % (sectdata[section]['Link'],sectdata[section]['LinkDesc'],basename,section),hlink,'']

            ### ~ [2] ~ Summary Table ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            #i# Summary table of assembly against reference chromosomes
            section = 'Summary Table'
            if section in sections:
                hbody = sectdata[section]['HTML']
                hbody += ['<a name="%s"></a><h2 title="%s">%s %s</h2>' % (sectdata[section]['Link'],sectdata[section]['LinkDesc'],basename,section),hlink,'']
                htxt = '''
                <p>SAMPhaser haplotig phasing summary. Locus names link to read depth/SNP plots.</p>
                '''
                hbody.append(htxt)
                for entry in hapdb.entries(): [entry['Locus'],entry['Link']] = [entry['Link'],entry['Locus']]
                hbody.append(rje_html.dbTableToHTML(hapdb,hapfields,tdtitles=tdtitle))  # Could modify CSS for tabid formatting?
                for entry in hapdb.entries(): [entry['Locus'],entry['Link']] = [entry['Link'],entry['Locus']]

            ### ~ [3] ~ Haplotig Plots ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            #i# Summary plot of assembly against reference chromosomes
            section = 'Haplotig Plots'
            plotlink = '%s [<a href="#haplotig" title="Haplotig Plots">Haplotig Plots</a>]' % toplink
            if section in sections:
                hbody = sectdata[section]['HTML']
                hbody += ['<a name="%s"></a><h2 title="%s">%s %s</h2>' % (sectdata[section]['Link'],sectdata[section]['LinkDesc'],basename,section),hlink,'']
                loci = []
                for ekey in hapdb.dataKeys():
                    entry = hapdb.data(ekey)
                    if entry['Locus'] in loci: continue
                    loci.append(entry['Locus'])
                    lkeys = hapdb.index('Locus')[entry['Locus']]
                    hbody.append('<hr width="80%%"><a name="%s"></a><h3 title="%s">%s ~ %s</h3>' % (entry['Locus'],entry['Locus'],entry['Locus'],plotlink))
                    pngfile = entry['PNG']
                    hbody.append(rje_html.dbTableToHTML(hapdb,hapfields,datakeys=lkeys,tabwidth=1050,tdtitles=tdtitle))
                    hbody.append('<p><code>%s</code></p>' % pngfile)
                    hbody.append('<a href="%s"><img src="%s" width="100%%" title="%s"></a>' % (pngfile,pngfile,'%s haplotigs read depth plot' % entry['Locus']))

            ### ~ [X] Output HTML ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            html = rje_html.HTML(self.log,self.cmd_list)    #!# Add default css here. (Put in SLiMSuite? Or Plots/?)
            if rje.exists(hfile) and not self.force() and not assembly:
                self.printLog('#HTML','HTML report found: %s' % hfile)
            else:
                HTML = open(hfile,'w')
                HTML.write(html.htmlHead(title=basename,tabber=False,frontpage=True,keywords=[],redirect='',refresh=0))
                HTML.write('<a name="head"><h1>%s SAMPhaser Report</h1></a>\n\n' % basename)
                HTML.write(rje_html.progStartHTML(self))
                for section in sections: HTML.write(string.join(sectdata[section]['HTML'],'\n'))
                HTML.write(html.htmlTail(tabber=False))
                HTML.close()
                self.printLog('#HTML','HTML report output: %s' % hfile)
            return sectdata
        except: self.errorLog('%s.report error' % self.prog()); return False
#########################################################################################################################
### End of SECTION II: SAMPhaser Class                                                                                  #
#########################################################################################################################

                                                    ### ~ ### ~ ###

#########################################################################################################################
### SECTION III: MODULE METHODS                                                                                         #
#########################################################################################################################

#########################################################################################################################
### END OF SECTION III                                                                                                  #
#########################################################################################################################

                                                    ### ~ ### ~ ###

#########################################################################################################################
### SECTION IV: MAIN PROGRAM                                                                                            #
#########################################################################################################################
def runMain():
    ### ~ [1] ~ Basic Setup of Program  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    try: (info,out,mainlog,cmd_list) = setupProgram()
    except SystemExit: return  
    except: print 'Unexpected error during program setup:', sys.exc_info()[0]; return
    
    ### ~ [2] ~ Rest of Functionality... ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    try: SAMPhaser(mainlog,cmd_list).run()

    ### ~ [3] ~ End ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    except SystemExit: return  # Fork exit etc.
    except KeyboardInterrupt: mainlog.errorLog('User terminated.')
    except: mainlog.errorLog('Fatal error in main %s run.' % info.program)
    mainlog.endLog(info)
#########################################################################################################################
if __name__ == "__main__":      ### Call runMain 
    try: runMain()
    except: print 'Cataclysmic run error:', sys.exc_info()[0]
    sys.exit()
#########################################################################################################################
### END OF SECTION IV                                                                                                   #
#########################################################################################################################
```
