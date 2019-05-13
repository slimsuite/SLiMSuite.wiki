#REVERT: Retrovirus and Endogenous Viral Element Reconstruction Tool

	Manual version: 0.8.1
	Last Edit:    05/09/16

> Copyright (C) 2015  Richard J. Edwards - See source code for GNU License Notice

##Function:


REVERT (the Retrovirus and Endogenous Viral Element Reconstruction Tool) is an automated utility for discovery candidate viruses and endogenous viral element (EVE) sequences in host genomes. (Transcriptome data, such as EST libraries, could also be used as input and REVERT should be able to retrieve expressed contemporary viruses too.)

NOTE: Version 0.7.0 has reworked the pipeline slightly. Updated docs coming soon. (REST service output might also be temporarily affected.)

##REVERT Analysis Pipeline:
1. A set of viral genomes is (downloaded to and) loaded from a genbank file, as determined by `virusgb=FILE/LIST`. This is then used to create a `*.full.fas` file of full-length genomes (for later mapping) and `*.prot.fas` file
       of proteins for initial searching against a fasta-format host genome, set by `genome=FILE`. The output basefile
       defaults to `virusgb.genome` but can be over-ruled by `basefile=FILE`. NB. A set of files can be set up for a
       batch run using `vbatch=FILELIST` and `gbatch=FILELIST` (wildcards allowed).

2. GABLAM tblastn search of viral proteins against host genome DNA. This will produce `*.gablam.tdt`, `*.hitsum.tdt`
       and `*.local.tdt` summary files, and a fasta file per protein in a directory set by `fasdir=PATH`. The fixed
       settings for GABLAM are `fasout=T fragfas=T combined=T`. Other GABLAM settings can be altered on the commandline.
       By default, GABLAM will use the BLAST complexity filter and composition-based statistics (`blastf=T blastcf=T`).
       This GABLAM search uses the fullblast=T switch by default. (Use fullblast=F to switch off.) Only Ordered GABLAM
       output is returned (outstats=GABLAMO) with a default cut-off of 50% viral protein (gablamcut=0.5
       cutstat=OrderedAlnLen cutfocus=Query).

3. The combined hits (if any) from the GABLAM search are mapped back onto the viral proteins and genome using a
       second BLAST search without the complexity filter: (1) a blastn search, aligning genome hits against the viral
       genome; (2) a blastx search aligning the viral proteins against the genome hits; (3) a tblastn search, aligning
       the translated genome hits against the original viral proteins. The latter is converted into a set of fasta
       alignments. The assemblies use the BLAST+ flat query-anchored output and can include overlapping hits.
       NOTE: The second BLAST may identify additional protein hits between the viral proteins and the genome regions that
       were missed by the original BLAST! Such examples might have HitNum of 0 but FragNum > 0.

4. The protein alignments are summarised for each virus-genome comparison and converted into % coverage and %
       identity (of the viral proteins), which are summed up across all proteins in the viral proteome. If running in
       batch mode, these will be compiled into a single protein table and single virus summary table:
       - *.revert.details.tdt = each viral protein against each genome
       - *.revert.tdt = each virus against each genome

5. Compiled results for the batch file run will then be generated and used to make additional outputs. For the virus
       and genome tables, an extra Alias field will be added to use for visualisation outputs. If `aliasfile=FILE` is
       given then aliases will be read from this file. Where missing, commandline prompts for aliases will be given. If
       no alias is given (or `aliases=F`) then the full virus or genome name will be used. Outputs are:
       - *.revert.virus.tdt = a single line for each virus, summarising the total number of genomes hit.
       - *.revert.protein.tdt = a single line for each viral protein, summarising the total number of genomes hit.
       - *.revert.genome.tdt = a single line for each genome, summarising the total number of viruses hit.

6. TO BE ADDED:
       A final compilation mode will GABLAM all (non-redundant) genome fragments against hit proteins, establish the best
       hits and apply stricter cut-offs for both protein and virus hits.
       mincov is also applied to the initial GABLAM.


Commandline:

    ### ~ Input Options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    virusgb=FILE/LIST   # Either a genbank download (must end *.gb) or a list of GenBank viral nuccore UIDs [virus.gb]
    vbatch=FILELIST     # Run REVERT on a list of virusgb files (over-rides virusgb=FILE). Wildcards allowed. []
    genome=FILE         # Fasta file containing contigs or chromosomes of host genome [genome.fas]
    gbatch=FILELIST     # Run REVERT on a list of genome files (over-rides genome=FILE). Wildcards allowed. []
    searchdb=FILE       # Fasta file of viral (& host?) proteins for assembly annotation. Use viral proteins if None. []
    taxdir=PATH/        # Will look in this directory for taxonomy input files if not found ['SourceData/']
    virusdir=PATH/      # Will look in this directory for single viral gb files ['VirusGB/']
    sourcedate=DATE     # Source file date (YYYY-MM-DD) for taxonomy files to preferentially use [None]

    ### ~ Basic Output Options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    basefile=FILE       # Root of output files. Defaults to `virusgb.genome` if blank/None [None]
    revertdir=PATH/     # Directory to output run files into. (Prefixes basefile for single runs.) [REVERT/]
    fasdir=PATH         # Directory in which to save fasta files [RevertDir/GABLAMFAS/genome/]
    blastdir=PATH       # BLAST directory for GABLAM BLAST files if keepblast=T [RevertDir/BLAST/]
    keepblast=T/F       # Whether to keep GABLAM BLAST files for reference/reuse [True]
    blaste=X            # BLAST evalue cut-off [1e-10]

    ### ~ Results Compilation/Filtering Options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    revertnr=T/F        # Compile batch run results with non-redundancy and quality filtering [True]
    gablamfrag=X        # Length of gaps between mapped residues for fragmenting local hits [100]
    minpcov=X           # Min. %coverage for viral proteins during NR reduction [40.0]
    minplocid=X         # Min. local %identity for viral proteins during NR reduction [30.0]
    minvcov=X           # Min. %coverage for viral genomes during NR reduction [40.0]
    minvlocid=X         # Min. local %identity for viral genomes during NR reduction [30.0]

    ### ~ Advanced Output Options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    aliases=T/F         # Whether to use aliases in additional outputs [True]
    aliasfile=FILE      # Delimited file of 'Name','Alias' to use in place of batch summary files [*.alias.tdt]
    vspcode=T/F         # Whether to use viral species codes (even if invented) for aliases [True]
    gspcode=T/F         # Whether to use genome species codes for aliases if able to parse name [False]
    vgablam=T/F         # Whether to compile viral genomes/proteomes and conduct all-by-all GABLAM for graphs [True]
    graphformats=LIST   # Formats for virus-genome graph outputs (svg/xgmml/png/html) (dev=T only) [xgmml,png]
    treeformats=LIST    # List of output formats for generated trees (see rje_tree.py) (dev=T only) [nwk,png]

    ### ~ Adavanced Run Options~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    farmgablam=X        # Whether to run a pre-REVERT farming of batch BLAST searches using X forks each [0]

    ### ~ Special Run Options~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    vgbparse=T/F        # Whether to parse virus IDs from vbatch tables and output BASEFILE.HOST.acc files [False]
    vhost=LIST          # List of viral hosts to output new files for. (Blank for all) []

    ### ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###

###History

    # 0.0.0 - Initial Compilation.
    # 0.1.0 - Improved pickup of existing results.
    # 0.2.0 - Additional output for visualisation of results.
    # 0.3.0 - Added extra mode for generating viral accnum lists from http://www.ncbi.nlm.nih.gov/genome/viruses/.
    # 0.4.0 - Altered *.protein.tdt output to *.details.tdt output and added new *.protein.tdt file.
    # 0.4.1 - Modified to use the new FullBlast GABLAM mode for speed.
    # 0.4.2 - Modified to farm out GABLAM BLAST searches as forks.
    # 0.4.3 - Temp fix for QSub runs with large wall-times being used for PPI Spring Layout walltime.
    # 0.4.4 - Removed limitation of farmgablam being < 1/2 forks.
    # 0.5.0 - Altered defaults and added some extra default GABLAM filtering.
    # 0.6.0 - Addition of revertnr=T/F method to remove redundancy across searches. Made default.
    # 0.7.0 - Reworking and tidying to make use of virus directory the default.
    # 0.7.1 - Minor bug fixing for REVERT REST Server.
    # 0.7.2 - Minor bug fix for updated RJE_DB module.
    # 0.8.0 - Added Local Table output to REST server and fixed virus parse bug.
    # 0.8.1 - Fixed virus genbank from ID file bug. (Need to re-check REST server.)


###ToDO
    # [Y] : Populate Module Docstring with basic info.
    # [Y] : Populate makeInfo() method with basic info.
    # [Y] : Add full description of program to module docstring.
    # [Y] : Create initial working version of program.
    # [Y] : Add addition of addflanks=X to GABLAM fragment hits.
    # [Y] : Improve file organisation. Add revertdir=PATH/ for run directory.
    # [Y] : Rename the final protein assembly files. Do not need such a long filename!
    # [?] : Add some filters including min length of match and extra complexity filter for repetitive sequences.
    # [ ] : Allow SeqIn over-ride of VirusGB for analysis without viral genome mapping. (Or different proteins.)
    # [ ] : Improve REVERT forking: currently forking within GABLAM.
    # [ ] : Fix odd bug when possible incomplete BLAST causes a GABLAM forking runtime error when forks=1.
    # [Y] : Add additional visualisation output.
    # [ ] : Document additional visualisation output.
    # [ ] : Add EdgeTypes for XGMML output.
    # [ ] : Add optional pre-screening of vector sequence database.
    # [ ] : Add viral all-by-all protein and genome GABLAM searches and incorpotate in XGMML output.
    # [ ] : Add option to remove certain text from genomes (".dna.toplevel")
    # [ ] : Add organism to *.revert.tdt output? (Not just genome name.)
    # [ ] : Add zipping of blast results. (And other results?)
    # [ ] : Add compilation=T/F method.
    # [ ] : Add actual consensus sequence to consensus.tdt - put method in rje_seqlist.
    # [ ] : Improved handling (warning not error) for viruses without protein sequence data.
    # [ ] : Look for genome file and abort earlier if missing.
    # [ ] : Add combined local hit tables to REST output.


###REST Server Outputs
Add details here:
            self.dict['Output']['virusgb'] = 'VirusGB'
            self.dict['Output']['genome'] = 'Genome'
        return ['nr','nr.details','consensus','revert','details','local','virusgb',
                'virus.locus','virus.feature','virus.prot','virus.full','genome']

## Main REVERT Outputs

self.dict['Output']['virusgb'] = 'VirusGB'
            self.dict['Output']['genome'] = 'Genome'
        return ['nr','nr.details','consensus','revert','details','local','virusgb',
                'virus.locus','virus.feature','virus.prot','virus.full','genome']


##Main Run Method
REVERT runs a batch mode, in which a number of virus and host genome files are searched against each other, followed by combining the results. For each viral/host dataset pair, the main workflow is as follows:

1. Setup

2. Perform GABLAM search [self.gablamSearch()]

3. Generate REVERT Summary files [self.revertSummary()]

Details of the Batch Run Mode are given below.

###Setup

###Perform GABLAM search [self.gablamSearch()]

###Generate REVERT Summary files [self.revertSummary()]


###Batch Run Mode
This performs a batch run of multiple input files. `vbatch=LIST` sets files of viral genomes (either accession numbers or genbank files), whicl `gbatch=LIST` sets the list of genome files. If a list is empty then `virusgb=FILE` or `genome=FILE` will be used as appropriate.

Next the REST outputs are setup and the Database object for processing results.

If `basefile=FILE` has not been given, `basefile` is set to `revert.*`.

Next the `revert.details` table is setup. This will be loaded and updated if already present and has the following headers:
    'VirusAcc','Virus','Genome','Protein','ProtAcc','Product','HitNum','MaxScore','EVal','Length','FragNum','Coverage','Identity','Local'

The unique keys are: `'VirusAcc','Genome','Protein'`

**NOTE:** `VirusGB` is no longer in the headers. Will need to check this does not impact the NR results phase.

The `revert` table of compiled virus vs genome data is setup next:

    'VirusAcc','Virus','Genome','HitNum','Length','ProtNum','ProtHits','ProtAcc','FragNum','Coverage','Identity','Local'
    
Keys: `'VirusAcc','Genome'`

####Setup viruses [self.setupViruses()]. *Add details.*
The `VBatch` list is now transformed into Genbank genome loci, which are used from now on. This allows data from `virusdir=PATH` to be reused and means that the virus batch list is now individual viruses. (Viruses can be in multiple input files without excessive running.)

####Farm GABLAM [self.farmGABLAM()]
If `farmgablam=X` is set, the pre-run GABLAM BLAST farming will be performed. *Add details.*

####Run REVERT
Each pair of virus and host genomes are now processed in turn.


    self.printLog('#VBATCH','%d VBatch viral genomes.' % len(self.list['VBatch']))
    self.printLog('#GBATCH','%d GBatch host genomes.' % len(self.list['GBatch']))
    self.printLog('#BATCH','Total batch runs: %s (%d x %d).' % (rje.iStr(rtot),len(self.list['VBatch']),len(self.list['GBatch'])))

The `revert` table is checked and if the pair has already been run, it will be skipped (unless `force=T`).

    self.printLog('#SKIP','Skipping batch run %d of %d: virusgb="%s"; genome="%s".' % (rx,rtot,virus,gfile))

Otherwise, it will run.

    self.printLog('#BATCH','Batch running %d of %d: virusgb="%s"; genome="%s".' % (rx,rtot,virus,gfile))

This run actually initiates a new REVERT object and populates its attributes before triggering the non-batch run of single virus versus single genome. `VirusLoc` and `VirusFT` tables are passed to the new object prior to run.

**Check: does this avoid the need for setup of virus? - YES!**

Following the run, the presence of a `revert` output table will be checked. If found, the `revert` and `revert.details` tables will be merged into the main data.

    self.printLog('#~~#','## ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##',timeout=False)
    self.printLog('#BATCH','%s batch runs complete; %s skipped; %d failed.' % (rx,sx,fx))

If no successful runs were detected, REVERT will exit: `No successful runs!`. Otherwise, the `revert` and `revert.details` tables will be saved.

If `revertnr=F` then the run will stop here. Otherwise, results will be converted into results non-redundant *per host genome* to account for similar viral genomes/proteins hitting the same regions. (The original `revert` and `revert.details` tables are destroyed during this process.

*Is this the same as for an individual genome run?! - Not done in individual runs now.*

QC Filtering of viruses and proteins based on coverage and local identity. This is now done early to make subsequent steps more efficient. Filtering is done (by host genome) based on genome-specifc viral hits. 

First, Viral hits failing QC and their proteins are removed. If total viral genome coverage does not meet `mincov=X` or local percentage identity does not meet `minvlocid=X` then that virus is removed. Next, proteins failing the protein QC thresholds (`minpcov=X` and `minplocid`) are removed and their coverage reduced to 0.0. Global values for the whole virus are recalculated (though the table itself is *not* updated) and any viruses now failing the virus-level QC are dropped.

	self.printLog('#QC','%s %s viruses had low coverage and/or identity proteins removed' % (rje.iLen(badvirus),genome))
	self.printLog('#QC','%s %s viruses removed (low coverage and/or identity proteins): %s remain' % (rje.iLen(badvirus),genome,rje.iStr(gvdb.entryNum())))

At this point, self.makeAliases(grdb) is run for the Genome and the genome name in the table updated to the alias.

The main **revertNR** method is now triggered for the genome, appending the NR tables if they exist. [self.revertNR(genome,grdb,append)]


#### Additional Batch Summaries
*This is developmental only (`dev=T`). Details to follow.*

	### >>> DEV ONLY AT PRESENT >>> ###

	if not self.dev(): return True

	#if len(self.list['GBatch']) > 1:
	#    self.printLog('#NR','RevertNR currently unavailable for multiple genomes.')
	#    return False
	#if not self.revertNR(): return False
	rdb = self.db('revertnr.details',add=False)
	vdb = self.db('revertnr',add=False)
	## ~ [3a] ~ Load/Create Alias Table ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
	if not self.getStrLC('AliasFile'): self.setStr({'AliasFile':'%s.alias.tdt' % self.basefile()})
	if self.getBool('Aliases'): adb = db.addTable(self.getStr('AliasFile'),['Name'],name='alias',expect=False)
	else: adb = None
	if not adb:
		afile = '%s.alias.tdt' % self.basefile()    # Look for basefile.alias.tdt if given file not found
		if self.getBool('Aliases') and rje.exists(afile) and self.i() >= 0 and rje.yesNo('Use %s for aliases?' % afile,default='Y'):
			adb = db.addTable(afile,['Name'],name='alias',expect=True)
		else: adb = db.addEmptyTable('alias',['Name','Alias'],['Name'])
	## ~ [3b] ~ Check/Load taxonomy data ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
	needtax = False
	for entry in vdb.entries():
		if needtax: break
		needtax = entry['Virus'] not in adb.data() and entry['VirusAcc'] not in adb.data()
		needtax = needtax or entry['Genome'] not in adb.data()
	if needtax:
		tax = self.obj['Taxonomy']
		if not tax.getBool('Setup'): tax.setup()
	self.printLog('#~~#','## ~~~~~~~~~~~~~~~~~~~~ ADDITIONAL BATCH OUTPUT ~~~~~~~~~~~~~~~~~~~~ ##',timeout=False)
            
	#~~#	#~+~~+~#	## ~~~~~~~~~~~~~~~~~~~~ ADDITIONAL BATCH OUTPUT ~~~~~~~~~~~~~~~~~~~~ ##

	#########################################
	# #> Alias options for A.albopictus: <# #
	#########################################
	
	G = Genome Name: A.albopictus
	A = Auto-extract species abbreviation: A
	S = Species code: A
	E = Enter Alias
	X = No Alias
	
	Please select [default=A]:  
            
	## ~ [3b] ~ Virus Summary Table ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
	vdb.dataFormat({'HitNum':'int','Length':'int','FragNum':'int','Coverage':'num','Identity':'num','ProtNum':'int','ProtHits':'int'})
	vsumdb = db.copyTable(vdb,'virus')     # ['VirusGB','VirusAcc','Virus','Genome','HitNum','Length','ProtNum','ProtHits','Protein','FragNum','Coverage','Identity','Local']
	try: vsumdb.renameField('ProtAcc','Protein')
	except: pass
	for entry in vsumdb.entries(): entry['Genome'] = {True:1,False:0}[entry['FragNum']>0]
	vsumdb.compress(['Virus'],rules={'Length':'max','VirusGB':'list','VirusAcc':'list','Protein':'list','Identity':'max','Coverage':'max','Local':'max'},default='sum',joinchar='|')
	vsumdb.addField('Alias','Virus')
	for ekey in vsumdb.dataKeys():
		entry = vsumdb.data(ekey)
		entry['Protein'] = rje.sortUnique(string.split(entry['Protein'],'|'))
		if '' in entry['Protein']: entry['Protein'].remove('')
		entry['ProtHits'] = len(entry['Protein'])
		entry['Protein'] = string.join(entry['Protein'],'|')
		#self.debug(entry['Protein'])
		#if entry['Genome']:
		#    entry['Identity'] = '%.2f' % (entry['Identity']/entry['Genome'])    # Mean of those hit
		#    entry['Coverage'] = '%.2f' % (entry['Coverage']/entry['Genome'])
		if adb:
			if entry['Virus'] in adb.data(): entry['Alias'] = adb.data(entry['Virus'])['Alias']
			elif entry['VirusAcc'] in adb.data(): entry['Alias'] = adb.data(entry['VirusAcc'])['Alias']
			elif self.getBool('VSpCode'):
				entry['Alias'] = tax.getSpCode(entry['Virus'])
				adb.addEntry({'Name':entry['Virus'],'Alias':entry['Alias']})
			elif self.i() >= 0:
				spcode = tax.getSpCode(entry['Virus'])
				menulist = [('S','Species Code: %s' % spcode,'return',spcode),
							('A','Accession Number: %s' % entry['VirusAcc'],'return',entry['VirusAcc']),
							('V','Virus Name: %s' % entry['Virus'],'return',entry['Virus']),
							('E','Enter Alias','return','ENTER'),
							('X','No Alias','return','')]
				entry['Alias'] = rje_menu.menu(self,'Alias options for %s (%s):' % (entry['Virus'],entry['VirusAcc']),menulist,choicetext='Please select:',changecase=True,default='S')
				if entry['Alias'] == 'ENTER': entry['Alias'] = rje.choice('Enter new Alias:',confirm=True)
				if entry['Alias']: adb.addEntry({'Name':entry['Virus'],'Alias':entry['Alias']})
	vsumdb.dropField('Protein')
	## ~ [3c] ~ Genome Summary Table ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
	gsumdb = db.copyTable(vdb,'genome')     # ['VirusGB','VirusAcc','Virus','Genome','HitNum','Length','ProtNum','ProtHits','Protein','FragNum','Coverage','Identity','Local']
	try: gsumdb.renameField('ProtAcc','Protein')
	except: pass
	for entry in gsumdb.entries(): entry['Virus'] = {True:1,False:0}[entry['FragNum']>0]
	gsumdb.compress(['Genome'],rules={'Length':'max','Protein':'list'},default='sum')
	gsumdb.dropFields(['VirusGB','VirusAcc','Length','ProtNum','Coverage','Identity','Local'])
	gsumdb.addField('Alias','Genome')
	gsumdb.list['Fields'] = gsumdb.list['Fields'][1:3] + gsumdb.list['Fields'][:1] + gsumdb.list['Fields'][3:]
	for ekey in gsumdb.dataKeys():
		entry = gsumdb.data(ekey)
		entry['Protein'] = rje.sortUnique(string.split(entry['Protein'],'|'))
		if '' in entry['Protein']: entry['Protein'].remove('')
		entry['ProtHits'] = len(entry['Protein'])
		entry['Protein'] = string.join(entry['Protein'],'|')
		#self.debug(entry['Protein'])
		#if entry['Virus']:
		#    entry['Identity'] = '%.2f' % (entry['Identity']/entry['Virus'])    # Mean of those hit
		#    entry['Coverage'] = '%.2f' % (entry['Coverage']/entry['Virus'])
		if adb:
			spabbrev = ''
			if entry['Genome'] not in adb.data():
				taxon = string.split(entry['Genome'],'.')[0]
				if taxon.count('_') == 1:
					spcode = tax.getSpCode(taxon,invent=False)
					spabbrev = string.split(taxon,'_')
					try: spabbrev = '%s.%s' % (spabbrev[0].upper()[:1],spabbrev[1].lower())
					except: spabbrev = spabbrev[0]
				else:
					spcode = tax.getSpCode(string.replace(string.split(taxon,'_')[0],'-',' '),invent=False)
					spabbrev = string.split(string.split(taxon,'_')[0],'-')[:2]
					try: spabbrev = '%s.%s' % (spabbrev[0].upper()[:1],spabbrev[1].lower())
					except: spabbrev = spabbrev[0]
			if entry['Genome'] in adb.data(): entry['Alias'] = adb.data(entry['Genome'])['Alias']
			elif self.getBool('GSpCode') and spcode: entry['Alias'] = spcode; adb.addEntry({'Name':entry['Genome'],'Alias':entry['Alias']})
			elif self.i() >= 0:
				menulist = [('G','Genome Name: %s' % entry['Genome'],'return',entry['Genome']),
							('E','Enter Alias','return','ENTER'),
							('X','No Alias','return','')]
				if spcode: menulist.insert(1,('S','Species code: %s' % spcode,'return',spcode))
				else: menulist.insert(1,('S','Generate species code','return','SPCODE'))
				if spabbrev: menulist.insert(1,('A','Auto-extract species abbreviation: %s' % spabbrev,'return',spabbrev))
				if self.getBool('GSpCode'): entry['Alias'] = rje_menu.menu(self,'Alias options for %s:' % (entry['Genome']),menulist,choicetext='Please select:',changecase=True,default='S')
				elif spabbrev: entry['Alias'] = rje_menu.menu(self,'Alias options for %s:' % (entry['Genome']),menulist,choicetext='Please select:',changecase=True,default='A')
				else: entry['Alias'] = rje_menu.menu(self,'Alias options for %s:' % (entry['Genome']),menulist,choicetext='Please select:',changecase=True,default='E')
				if entry['Alias'] == 'ENTER': entry['Alias'] = rje.choice('Enter new Alias:',confirm=True)
				elif entry['Alias'] == 'SPCODE':
					entry['Alias'] = tax.getSpCode(rje.choice('Enter species for Species Code:',confirm=True))
				if entry['Alias']: adb.addEntry({'Name':entry['Genome'],'Alias':entry['Alias']})
			elif spabbrev: entry['Alias'] = spabbrev
	gsumdb.dropField('Protein')
	## ~ [3d] ~ Protein Summary Table ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
	psumdb = db.copyTable(rdb,'protein')     # ['VirusGB','VirusAcc','Virus','Genome','Protein','ProtAcc','Product','HitNum','MaxScore','EVal','Length','FragNum','Coverage','Identity','Local']
	# Output fields: ['VirusGB','VirusAcc','Virus','Genome','ProtAcc','Product','HitNum','Length','FragNum','Coverage','Identity','Local']
	for entry in psumdb.entries(): entry['Genome'] = {True:1,False:0}[entry['FragNum']>0]
	psumdb.compress(['Virus','ProtAcc'],rules={'Length':'max','VirusGB':'list','VirusAcc':'list','Identity':'max','Coverage':'max','Local':'max'},default='sum',joinchar='|')
	psumdb.keepFields(['VirusGB','VirusAcc','Virus','Genome','ProtAcc','Product','HitNum','Length','FragNum','Coverage','Identity','Local'])
	psumdb.list['Fields'] = ['VirusGB','VirusAcc','Virus','ProtAcc','Product','Genome','HitNum','Length','FragNum','Coverage','Identity','Local']
	psumdb.addField('Alias','Virus')
	for ekey in psumdb.dataKeys():
		entry = psumdb.data(ekey)
		#if entry['Genome']:
		#    entry['Identity'] = '%.2f' % (entry['Identity']/entry['Genome'])    # Mean of those hit
		#    entry['Coverage'] = '%.2f' % (entry['Coverage']/entry['Genome'])
		if adb:
			if entry['Virus'] in adb.data(): entry['Alias'] = adb.data(entry['Virus'])['Alias']
			elif entry['VirusAcc'] in adb.data(): entry['Alias'] = adb.data(entry['VirusAcc'])['Alias']
			elif self.getBool('VSpCode'):
				entry['Alias'] = tax.getSpCode(entry['Virus'])
				adb.addEntry({'Name':entry['Virus'],'Alias':entry['Alias']})
			elif self.i() >= 0:
				spcode = tax.getSpCode(entry['Virus'])
				menulist = [('S','Species Code: %s' % spcode,'return',spcode),
							('A','Accession Number: %s' % entry['VirusAcc'],'return',entry['VirusAcc']),
							('V','Virus Name: %s' % entry['Virus'],'return',entry['Virus']),
							('E','Enter Alias','return','ENTER'),
							('X','No Alias','return','')]
				entry['Alias'] = rje_menu.menu(self,'Alias options for %s (%s):' % (entry['Virus'],entry['VirusAcc']),menulist,choicetext='Please select:',changecase=True,default='S')
				if entry['Alias'] == 'ENTER': entry['Alias'] = rje.choice('Enter new Alias:',confirm=True)
				if entry['Alias']: adb.addEntry({'Name':entry['Virus'],'Alias':entry['Alias']})

	## ~ [3e] ~ Save tables ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
	vsumdb.saveToFile()
	gsumdb.saveToFile()
	psumdb.saveToFile()
	if adb: adb.saveToFile()
	for entry in vsumdb.entries():
		if not entry['Alias']:
			entry['Alias'] = entry['Virus']
			adb.addEntry({'Name':entry['Virus'],'Alias':entry['Alias']})
	for entry in gsumdb.entries():
		if not entry['Alias']:
			entry['Alias'] = entry['Genome']
			adb.addEntry({'Name':entry['Genome'],'Alias':entry['Alias']})

	### ~ [4] ~ Additional Batch Output ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
	self.batchOutput()
	return True

## Setup Viruses (`setupViruses()`)

Before the main REVERT pipeline can run, the viral genomes and proteomes must be set up for searching. Viral data is now set up in the directory set by `virusdir=T`. This allows data to be re-used between different REVERT runs.

First, '`virusdir` is created (if not found) and the alias file is loaded/set up. Next, each virus file is processed. This can either be a genbank file (`*.gb` or `*.gbk`), else it must be a list of nucleotide IDs from genbank. In this latter case, the genbank entries will be downloaded into a corresponding genbank (`*.gb`) file for processing using `rje_genbank`. This processing parses out the features (`*.Feature.tdt`), locus identifiers (`*.Locus.tdt`) and fasta files of proteins, genes and full genome sequences. `protein_id` information will be used for protein sequences, else `locus_tag` if blank.

Feature Table:

    locus	feature	position	start	end	locus_tag	protein_id	details
    NC_001434	CDS	4..5085	4	5085	HEVgp01	NP_056779.1	/note="ORF 1" /codon_start="1" /product="polyprotein" /db_xref="GI:9626448" /db_xref="GeneID:1494415"

Locus Table:

    locus   length  type    definition      accession       version gi      organism        spcode
    NC_001434       7176    ss-RNA  Hepatitis E virus, complete genome.     NC_001434       NC_001434.1     9626440 Hepatitis E virus       HEV

The Feature and Locus tables are then loaded into REVERT. Each genome locus is used for the actual batch runs (see Batch Runs). A second protein fasta file is also created (`*.prot.acc.fas`) that has pure accession numbers for names. This to make some of the results parsing/processing easier.


## Individual Run Setup

This creates the basefile for this virus vs genome comparison (path stripped `VIRUS.GENOME`) and makes the `revertdir=PATH` if required. This is where the main run output will be placed. REVERT then checks for a previous run by identifying `revert.tdt` and `revert.details.tdt` files for this pair. If found (and `force=F`), theses results are loaded and the run will be skipped.


## Main REVERT Search Methods

### Step 0: GABLAM Farming

If `farmgablam=X` is set then there will be a pre-run farming out of GABLAM searches. This is only really useful when the number of forks available for BLAST searches (`forks=X`) is more than optimal. For example, it can be quicker to run four BLASTs in parallel that each use 4 processors, than run them in serial using 16 processors. In this case, one would set `forks=16 farmgablam=4`. This will then use 4-forks for each GABLAM run and run them in parallel until 16 forks reached. (See GABLAM Search) Once all GABLAM runs are complete, REVERT will resume normal running. These GABLAM results are then identified as pre-existing.

### Step 1: GABLAM Search

The first step is to search the viral proteins against the host genome using a GABLAM tblastn search, which in turn uses BLAST+. The BLAST itself is output into `revertblastdir=PATH`. Other GABLAM output is saved in `<path>GABLAM/` where `<path>` is set by `revertdir=PATH`. If the `gablam`, `hitsum`, and `local` tables are found, these are loaded. Otherwise GABLAM is run with the following settings:

Defaults (can be changed): `blaste=1e-10 keepblast=T fullblast=T outstats=GABLAMO`

Other settings: `fasout=F fragfas=F combinedfas=F  dismat=F blastf=T blastcf=T qryacc=T qassemble=T`

The `qassemble=T` setting adds combined query (i.e. protein) match data to the `hitsum` output.


### Step 2: REVERT Summary

The next step is to combined the results of the GABLAM search into summary files. This creates `revert.tdt` and `revert.details.tdt` files for this pair in `<path>PAIRWISE/` where `<path>` is set by `revertdir=PATH`. If these are found, they will be loaded, otherwise generated, along with a `revert.consensus.tdt` table:

REVERT Details:

    VirusAcc Virus Genome Protein ProtAcc Product HitNum MaxScore EVal Length FragNum Coverage Identity Local
    
where Local is Identity/Coverage.

REVERT Consensus:

    Protein Product Genome Consensus
    
Coverage and Identity statistics are loaded from the GABLAM hitsum table (QAssemble stats) for each protein. In addition, a "consensus" sequence is produced by mapping the local alignments onto the protein sequence. Where an amino acid is included in an alignment, it is used for the consensus. Where another amino acid is present in the translated genome, an `x` is used instead (unless present in a different alignment to the genome). If an insertion is needed in the protein to align with the translated genome due to indels, a `-` will be inserted. Otherwise, the position will be represented with `.`.

In other words, the consensus is the length of the protein plus gaps with the following characters:

* `ACDEFGHIKLMNPQRSTVWY` = Matching amino acid in 1+ alignment.
* `x` = Mismatching amino acid in 1+ alignment. (None matching.)
* `.` = Not covered by any alignments.
* `-` = Insertion in 1+ alignments.

The Details file is then compressed into the REVERT summary table with coverage and identity as raw values (not %) for the complete viral proteome. In addition, the number of viral proteins with genome hits and total number of viral proteins are added:

    VirusAcc Virus Genome HitNum Length ProtNum ProtHits ProtAcc FragNum Coverage Identity Local
    
    




### Virus Assembly    



Virus Assembly is now done as part of RevertNR and is no longer Step 2.

    def virusAssembly(self,seqtype='genome',basefile=None,vbase=None): ### Step 2: Search viral genome against GABLAM hits and assemble.
        '''Step 2: Search viral genome against GABLAM hits and assemble.'''
        try:### ~ [1] Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            #self.debug('>>> ASSEMBLY?')
            self.printLog('#~~#','## ~~~~~~~~~~~~~~~~~~ VIRUS ASSEMBLY ~~~~~~~~~~~~~~~~~~~ ##',timeout=False)
            if not basefile: basefile = self.basefile()
            if not vbase: vbase = rje.baseFile(self.getStr('VirusGB'))
            gfile = '%s.fas' % basefile      # Output sequence fragments
            if seqtype == 'genome':
                vfile = '%s%s.full.fas' % (self.getStr('VirusDir'),vbase)
                if not rje.exists(vfile): raise IOError('Viral full genome (%s) missing!' % vfile)
                blastp = 'blastn'
            elif seqtype == 'protein':
                vfile = '%s.prot.fas' % vbase
                if not rje.exists(vfile): raise IOError('Viral protein file (%s) missing!' % vfile)
                blastp = 'tblastn'
            elif seqtype == 'host':
                gfile = '%s.prot.fas' % vbase
                if not rje.exists(gfile): raise IOError('Viral protein file (%s) missing!' % gfile)
                vfile = '%s.fas' % basefile
                if not rje.exists(vfile): self.printLog('#SKIP','No GABLAM hits found (%s): no host assembly.' % vfile); return True
                blastp = 'blastx'
            else: raise ValueError('Sequence type "%s" not recognised.' % seqtype)
            #bfile = rje.makePath('%s.ASSEMBLY/' % self.basefile()) + '%s.%s.assembly' % (os.path.basename(self.basefile()),seqtype)
            bfile = rje.makePath('%sASSEMBLY/' % self.getStr('RevertDir')) + '%s.%s.assembly' % (os.path.basename(basefile),seqtype)
            if rje.exists(bfile) and not self.force():
                self.printLog('#BLAST','BLAST assembly file "%s" found (force=F).' % bfile)
                return True
            if not rje.exists(gfile): self.printLog('#SKIP','No GABLAM hits found (%s): no %s assembly.' % (gfile,seqtype)); return True
            self.printLog('#ALIGN','%s assembly of %s vs %s' % (blastp,vfile,gfile))
            bcmd = ['blastopt=-outfmt "4"','blastp=%s' % blastp,'formatdb=T','blastf=F','blastcf=T',
                    'blasti=%s' % vfile,     # Input file (BLAST -i FILE) [None]
                    'blastd=%s' % gfile,     # BLAST database (BLAST -d FILE) [None]
                    'blasto=%s' % bfile]   # Output file (BLAST -o FILE) [*.blast]
            # Read from GABLAM?    blastv=X        : Number of one-line hits per query (BLAST -v X) [500]
            # Read from GABLAM?    blastb=X        : Number of hit alignments per query (BLAST -b X) [250]
            blast = rje_blast_V2.blastObj(self.log,['blaste=1e-10']+self.cmd_list+bcmd)
            blast.log.warnings.append("comp_based_statswarn")
            ### ~ [2] ~ Run BLAST ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            blast.blast(wait=True,cleandb=True,use_existing=True,log=True)
            ### ~ [3] ~ Convert BLAST Assembly into fasta alignment and statistics ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            rje.mkDir(self,'%sASSEMBLYFAS/' % self.getStr('RevertDir'))
            if seqtype in ['protein']:  #,'host']:    #?# Add host too? (Instead?) Needs to deal with RF: will break at present.
                blast.assemblyToAlignments(bfile,fullquery=True)
                fx = 0
                for pafile in glob.glob('%s.*' % bfile):
                    afasfile = '%sASSEMBLYFAS/%s' % (self.getStr('RevertDir'),os.path.basename(string.replace(pafile,'.%s.assembly.' % seqtype,'.')))
                    os.rename(pafile,afasfile); fx += 1
                if fx: self.printLog('#MOVE','%s fasta files moved from ASSEMBLY/ to ASSEMBLYFAS/' % rje.iStr(fx))
            #!# Impose a minimum % identity filter: Should GABLAM be re-run for the viral protein versus hit fragments
            #.. and/or their translations?
            #!# Need more than a simple GABLAM of initial hits, as will want to combine by species for summary stats
            #!# Probably want to add an over-arching summary results file to batch mode that single mode can append
            return rje.exists(bfile)
        except: self.errorLog('REVERT.virusAssembly() error.'); return False
#########################################################################################################################



    def batchOutput(self):  ### Additional all-by-all comparisons and graphics
        '''Additional all-by-all comparisons and graphics.'''
        try:### ~ [0] ~ Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            db = self.db()
            vdb = self.db('revertnr',add=False)     # Table of virus-genome summary data
            vsumdb = self.db('virus',add=False)   # Table of viruses
            gsumdb = self.db('genome',add=False)  # Table of genomes
            vgabdb = None               # Table of viral genome all-by-all gablam (if run).
            ## Protein details ##
            rdb = self.db('revertnr.details',add=False)
            psumdb = self.db('protein',add=False)

            ## ~ [1] ~ All-by-all GABLAMs ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            if self.getBool('VGABLAM'):
                ## Viral Genomes ##
                vfullfile = '%s.vgenome.fas' % self.basefile()
                if self.force() or not rje.exists(vfullfile):
                    vfullseq = rje_seqlist.SeqList(self.log,self.cmd_list+['autoload=F'])
                    for vfile in self.list['VBatch']:
                        vfull = '%s.full.fas' % rje.baseFile(vfile,strip_path=False)
                        vfullseq.loadSeq(vfull,nodup=True,clearseq=False,mode='tuple')
                    vfullseq.saveSeq(seqfile=vfullfile,reformat=None,append=False,log=True,screen=None,backup=True)
                vbase = rje.baseFile(vfullfile)
                rungablam = self.force()
                for gabfile in ['gablam','hitsum','local']: rungablam = rungablam or not rje.exists('%s.%s.tdt' % (vbase,gabfile))
                if rungablam:
                    bcmd = ['blaste=1e-10','keepblast=T']
                    gcmd = ['local=F','seqin=%s' % vfullfile,'searchdb=%s' % vfullfile,'blastp=blastn','saveupc=T',
                            'qryacc=F','basefile=%s' % vbase,'blastdir=%sVBLAST/' % self.getStr('RevertDir')]
                    gablam.GABLAM(self.log,bcmd+self.cmd_list + gcmd).run()
                vgabdb = self.db().addTable('%s.gablam.tdt' % vbase,mainkeys=['Qry','Hit'])
                ## Viral Proteomes ##
                vprotfile = '%s.vproteome.fas' % self.basefile()
                if self.force() or not rje.exists(vprotfile):
                    vfullseq = rje_seqlist.SeqList(self.log,self.cmd_list+['autoload=F'])
                    for vfile in self.list['VBatch']:
                        vfull = '%s.prot.fas' % rje.baseFile(vfile,strip_path=False)
                        vfullseq.loadSeq(vfull,nodup=True,clearseq=False,mode='tuple')
                    vfullseq.saveSeq(seqfile=vprotfile,reformat=None,append=False,log=True,screen=None,backup=True)
                vbase = rje.baseFile(vprotfile)
                rungablam = self.force()
                for gabfile in ['gablam','hitsum']: rungablam = rungablam or not rje.exists('%s.%s.tdt' % (vbase,gabfile))
                if rungablam:
                    bcmd = ['blaste=1e-10','keepblast=T']
                    gcmd = ['local=F','seqin=%s' % vprotfile,'searchdb=%s' % vprotfile,'blastp=blastp','saveupc=T',
                            'qryacc=F','basefile=%s' % vbase,'blastdir=%sVBLAST/' % self.getStr('RevertDir')]
                    gablam.GABLAM(self.log,bcmd+self.cmd_list + gcmd).run()

            ### ~ [2] ~ XGMML network ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            #!# Need to be wary of multiple viruses with same alias. Currently these will map to same nodes. #!#
            ppi = self.obj['PPI'] = rje_ppi.PPI(self.log,self.cmd_list)
            ppi.setNum({'Walltime':min(ppi.getNum('Walltime'),0.2)})
            ppi.basefile(self.basefile())
            ppi.obj['DB'] = self.obj['DB']
            ndb = db.addEmptyTable('Node',['Node','Name','Type','Size'],['Node'])
            #for vgb in vsumdb.indexKeys('VirusGB'): ndb.addEntry({'Node':vgb,'Name':vgb,'Type':'VirusGB','Size':len(vsumdb.index('VirusGB')[vgb])})
            for entry in vsumdb.entries(): ndb.addEntry({'Node':self.alias(entry['Virus']),'Name':entry['Virus'],'Type':'Virus','Size':'Genome'})
            for entry in gsumdb.entries(): ndb.addEntry({'Node':self.alias(entry['Genome']),'Name':entry['Genome'],'Type':'Genome','Size':'Virus'})
            edb = db.copyTable(vdb,'Edge')
            edb.renameField('Virus','Hub'); edb.renameField('Genome','Spoke')
            edb.compress(['Hub','Spoke'],rules={'VirusAcc':'list'},default='max')
            #edb.dropFields(['VirusGB']);
            edb.addField('Type',evalue='REVERT'); edb.addField('Evidence',evalue='REVERT');
            edb.dropEntriesDirect('FragNum',[0])
            for edge in edb.entries():
                #self.debug(edge)
                edge['Hub'] = self.alias(edge['Hub'])
                if edge['Hub'] not in ndb.data(): raise ValueError('Hub %s missing from Nodes!' % edge['Hub'])
                edge['Spoke'] = self.alias(edge['Spoke'])
                if edge['Spoke'] not in ndb.data(): raise ValueError('Spoke %s missing from Nodes!' % edge['Spoke'])
            edb.remakeKeys()

            #!# Add GABLAM links #!#
            if self.getBool('VGABLAM'):
                vgabdb.renameField('Qry','Hub'); vgabdb.renameField('Hit','Spoke')
                for entry in vgabdb.entries():
                    entry['Type'] = 'GABLAM'; entry['Evidence'] = 'GABLAM'
                    entry['Identity'] = (float(entry['Qry_AlnID'])+float(entry['Hit_AlnID']))/2.0
                    edb.addEntry(entry)

            ## VirusGB-Virus links
            #for vgb in vsumdb.indexKeys('VirusGB'):
            #    for virus in vsumdb.indexDataList('VirusGB',vgb,'Alias'):
            #        edb.addEntry({'Hub':vgb,'Spoke':virus,'Type':'VirusGB','Identity':100.0,'Evidence':'Genbank'})
            #        #if not self.dev(): ppi.addPPI(vgb,virus,evidence=1,asdict=None,sym=True)
            edb.saveToFile()
            ## Virus-Genome links ##
            ppi.ppiFromEdges(sym=False,clear=True)
            vglist = rje.sortUnique(edb.indexKeys('Hub')+edb.indexKeys('Spoke'))
            #vglist = vsumdb.indexKeys('VirusGB')
            #for entry in vdb.entries():
            #    if not entry['Identity']: continue
            #    (hub,spoke) = (adb.data(entry['Virus'])['Alias'],adb.data(entry['Genome'])['Alias'])
            #    if hub not in vglist: vglist.append(hub)
            #    if spoke not in vglist: vglist.append(spoke)
            #    #if not self.dev(): ppi.addPPI(hub,spoke,evidence=entry['Identity'],asdict=None,sym=True)
            fullG = ppi.dict['PPI'] # Main PPI dictionary: {hub:{spoke:evidence}}
            xgmml = ppi.ppiToXGMML(fullG,'full.%s' % self.basefile())
            xgmml.saveXGMML('%s.xgmml' % self.basefile())
            G = rje_ppi.subGraph(ppi.dict['PPI'],vglist)
            G = ppi.symmetry(G,inplace=False)
            G = rje_ppi.subGraph(G,rje_ppi.kCore(G,k=1))     # ppi.purgeOrphans() on subgraph
            if not G and self.dev(): self.printLog('#GRAPH','No virus-genome hits for graph/tree output.')
            if self.list['GraphFormats'] and G and self.dev():
                npos = ppi.rjeSpringLayout(G)
                ppi.addCol(coldict={'VirusGB':6,'Virus':5,'Genome':3},ckey='Type')
                if 'svg' in self.list['GraphFormats'] or 'html' in self.list['GraphFormats']:
                    svghtm = ppi.saveSVG(npos,basefile=self.basefile(),G=G,font=0,width=1600,ntype='ellipse',backups=True)
                if 'png' in self.list['GraphFormats'] or 'html' in self.list['GraphTypes']:
                    ppi.saveR(npos,basefile=self.basefile(),G=G,cleantdt=False,backups=True)
                #!# Add EdgeTypes for XGMLL output.
                if 'xgmml' in self.list['GraphFormats']:
                    xgmml = ppi.ppiToXGMML(G,self.basefile())
                    xgmml.saveXGMML('%s.revert.xgmml' % self.basefile())
                if 'html' in self.list['GraphFormats']:
                    import rje_html
                    html = rje_html.htmlHead(self.info['Name'],stylesheets=[],tabber=False) + svghtm
                    html += '\n<hr>\n<img src=%s.png width=1600>\n' % self.basefile()
                    html += rje_html.htmlTail(copyright='RJ Edwards 2014',tabber=False)
                    open('%s.htm' % self.basefile(),'w').write(html)
                self.printLog('#OUT','REVERT Virus-Genome graph output complete')
            ## ~ [4b] ~ Virus Tree ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            if self.list['TreeFormats'] and G and vsumdb.entryNum() > 2 and self.dev():
                vtree = rje_tree.Tree(self.log,['treeformats=nsf,png']+self.cmd_list+['autoload=F'])
                vdm = rje_dismatrix.DisMatrix(self.log,self.cmd_list)
                vdis = {}
                for entry in vdb.entries():
                    if entry['Virus'] not in vdis: vdis[entry['Virus']] = {}
                    if not entry['FragNum']: continue
                    dis1 = vdis[entry['Virus']]
                    if entry['Genome'] in dis1: dis1[entry['Genome']] = max(dis1[entry['Genome']],entry['Identity'])    # Might have several versions of same virus
                    else: dis1[entry['Genome']] = entry['Identity']
                for virus1 in vsumdb.dataKeys():
                    if self.alias(virus1) not in G: continue    # Exclude viruses w/o hits from tree
                    id1 = virus1    # adb.data(virus1)['Alias']
                    dis1 = vdis[virus1]
                    for virus2 in vsumdb.dataKeys():
                        if self.alias(virus2) not in G: continue    # Exclude viruses w/o hits from tree
                        id2 = virus2    #adb.data(virus2)['Alias']
                        dis2 = vdis[virus2]
                        pdis = []
                        for genome in rje.listUnion(dis1.keys(),dis2.keys()):
                            if genome in dis1 and genome in dis2 and max(dis1[genome],dis2[genome]):
                                pdis.append((max(dis1[genome],dis2[genome])-min(dis1[genome],dis2[genome]))/max(dis1[genome],dis2[genome]))
                            elif genome in dis1 and genome in dis2: continue    # Both zero: ignore
                            else: pdis.append(1.0)
                        if pdis: vdm.addDis(id1,id2,sum(pdis)/len(pdis))
                        else: vdm.addDis(id1,id2,1.0)
                if vdm.objNum() > 1: vdm.savePNG(vtree,'%s.viruses' % self.basefile(),singletons=False)
            ## ~ [4c] ~ Genome Tree ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            if self.list['TreeFormats'] and G and gsumdb.entryNum() > 2 and self.dev():
                gtree = rje_tree.Tree(self.log,['treeformats=nsf,png']+self.cmd_list+['autoload=F'])
                gdm = rje_dismatrix.DisMatrix(self.log,self.cmd_list)
                gdis = {}
                for entry in vdb.entries():
                    if entry['Genome'] not in gdis: gdis[entry['Genome']] = {}
                    if not entry['FragNum']: continue
                    dis1 = gdis[entry['Genome']]
                    if entry['Virus'] in dis1: dis1[entry['Virus']] = max(dis1[entry['Virus']],entry['Identity'])    # Might have several versions of same virus
                    else: dis1[entry['Virus']] = entry['Identity']
                for genome1 in gsumdb.dataKeys():
                    id1 = genome1   #adb.data(genome1)['Alias']
                    dis1 = gdis[genome1]
                    for genome2 in gsumdb.dataKeys():
                        id2 = genome2   #adb.data(genome2)['Alias']
                        dis2 = gdis[genome2]
                        pdis = []
                        for virus in rje.listUnion(dis1.keys(),dis2.keys()):
                            if virus in dis1 and virus in dis2 and max(dis1[virus],dis2[virus]):
                                pdis.append((max(dis1[virus],dis2[virus])-min(dis1[virus],dis2[virus]))/max(dis1[virus],dis2[virus]))
                            elif virus in dis1 and virus in dis2: continue    # Both zero: ignore
                            else: pdis.append(1.0)
                        if pdis: gdm.addDis(id1,id2,sum(pdis)/len(pdis))
                        else: gdm.addDis(id1,id2,1.0)
                if gdm.objNum() > 1: gdm.savePNG(gtree,'%s.genomes' % self.basefile(),singletons=False)
            ## ~ [4d] ~ Summarise failures ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            #!# Should this be independent of G?
            #self.debug(G)
            if G:
                rnull = {}  # Dictionary of {type:null list}
                for rkey in ['VirusGB','Virus','Genome']:
                    rnull[rkey] = []
                    for rname in rje.sortKeys(vdb.index(rkey)):
                        if rname in G or self.alias(rname) in G: continue
                        rnull[rkey].append(rname)
                        self.printLog('#NULL','No REVERT reconstructions for %s "%s".' % (rkey,rname))
            else: self.printLog('#NULL','No REVERT reconstructions!')
            ## ~ [4e] ~ Add combined HTML output. Move to new directory? ~~~~~~~~~ ##
            return True
        except: self.errorLog('Problem with REVERT.batchOutput()'); return False
#########################################################################################################################
    ### <4> ### Special Viral Genome ID parsing                                                                         #
#########################################################################################################################
    def vgbParse(self):     # Parses viral IDs and hosts from vbatch files and outputs *.acc files
        '''Parses viral IDs and hosts from vbatch files and outputs *.acc files.'''
        try:### ~ [0] ~ Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            if not self.list['VBatch']:
                if not self.getStrLC('VirusGB'): raise IOError('Cannot find vbatch or virusgb files!')
                self.list['VBatch'] = [self.getStr('VirusGB')]
            self.log.no_suppression += ['entry_overwrite','Invented SpCode']
            self.log.warnings += ['SpCode Missing TaxID']
            db = self.obj['DB'] = rje_db.Database(self.log,self.cmd_list)
            if not self.getStrLC('Basefile'): self.setBaseFile('revert')
            ### ~ [1] ~ Parse Genbank viral genome info downloads ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            gbhead = ["Representative","Neighbor","Host","Lineage","Taxonomy","Segment"]
            gbkeys = ["Representative",'Neighbor']
            gbdb = db.addTable(filename=self.list['VBatch'][0],name='genomes',mainkeys=gbkeys,headers=gbhead,expect=True)
            for gbfile in self.list['VBatch'][1:]:
                db.mergeTables(gbdb,db.addTable(filename=gbfile,name='tmp',mainkeys=gbkeys,headers=gbhead,expect=True),overwrite=False,matchfields=True)
            gbdb.index('Representative')
            vhosts = rje.sortKeys(gbdb.index('Host',splitchar=','))
            gbdb.indexReport('Host')
            ### ~ [2] Generate output ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            if not self.list['VHost']: self.list['VHost'] = vhosts
            for host in ['all'] + self.list['VHost']:
                if host.lower() == 'none': continue
                if host.lower() == 'all':
                    viruses = rje.sortKeys(gbdb.index('Representative'))
                else:
                    if host not in vhosts: self.warnLog('No viruses found for host "%s".' % host); continue
                    viruses = gbdb.indexDataList('Host',host,'Representative')
                hfile = '%s.%s.acc' % (self.basefile(),host)
                rje.backup(self,hfile)
                open(hfile,'w').write(string.join(viruses+[''],'\n'))
                self.printLog('#ACC','%s representative Genbank IDs output to %s.' % (rje.iLen(viruses),hfile))
            diffx = rje.listDifference(self.list['VHost'],vhosts)
            if diffx: self.printLog('#VHOST','%s vhost=LIST hosts not found in vbatch files.' % rje.iStr(diffx))
            diffx = rje.listDifference(vhosts,self.list['VHost'])
            if diffx: self.printLog('#VHOST','%s vbatch hosts excluded by vhost=LIST.' % rje.iStr(diffx))
        except: self.errorLog(self.zen()); return False
#########################################################################################################################
    ### <5> ### 
    
##Species Aliases

For each of human reading of output, species are replaced by aliases, which are loaded or saved from the `*.alias.tdt` file. Species alias generation uses taxonomy data from the `rje_taxonomy` module if the aliases are not complete. (See details elsewhere.) This is controlled by `taxdir=PATH` and `sourcedate=DATE`. 

### Alias setup
If present, the `*.alias.tdt` will be loaded. This needs two fields: `Name` and `Alias`. `Name` will match the `Virus` or `Genome` names derived from the genbank file or genome fasta file, respectively. (See output.)

### Alias generation (`makeAliases()`)

Alias generation will set up the alias table (if not already loaded/created) and then cycle through the virus and genome species to establish whether any are lacking aliases. If so, the taxonomy data is set up (see above) and default aliases created. 

For each virus, the species code is used for the alias [`vspcode=T`]. If no species code is found, one is generated from the virus name. (NOTE: `vspcode=F` does not currently do anything.)

For each host genome, the species is extracted from the file name. The first element of the file, split on `.`, is used to derive the name. This should either be in the form `Genus_species` or `Genus-species-otherstuff`. The default name is then `G.species`, where `G` is the first letter of the genus and `species` is the species. If `gspcode=T`, this will be converted into a Uniprot species code instead. The alias file is then saved.


Unless `i=-1`, the user is then given the option of changing the alias.




## REVERT Non-Redundancy Combining and Filtering of data

    self.printLog('#~~#','## ~~~~~~~~~~~~~~~~~~ REVERT NR/QC FILTERING ~~~~~~~~~~~~~~~~~~~~ ##',timeout=False)

Following pairwise runs, the next step is to performs non-redundancy and quality filtering for combined data of each host genome. This is done across all viruses, irrespective of source input file (if `vbatch=LIST`). Results from the NR processing are output into `<path>NR/`:

* `*.local.tdt` [REST only] = combined local hits table
* `*.prot.fas` = combined viral proteins *Check!!*
* `*.gfraq.fas` = Combined and merged genome fragments hit by viruses. *Check!!*

A GABLAM is then performed of the combined viral proteins against the new set of genome fragments. Proteins are then rated based on the number of identities:

* `1` = Best protein hit for that region (most identical residues versus translation)
* `0` = Not the best protein but within a margin of error of the best one. This is based on Poisson distribution estimating a < 5% chance of that few identities if actually the same as the best protein.
* `-1` = Outside margin of error: bad (redundant) protein hit.

These genome-fragment ratings are saved in `*.best.tdt` and then the `-1` category are dropped. These values are then added to the REVERT summary tables as the maximum score for each genome/protein pair. (e.g. Two proteins might have the best hits to different genome regions.) `BestProt` is whether a protein has a best hit anywhere, whereas `Best` is the best rating of all proteins for that virus. In the summary file, `BestProt` is summed, whereas `Best` remains as a max rating.

Viruses without any quality hits (`Best<0`) are removed.

            #1. Use the *.local.tdt files to assemble fasta files of (a) combined non-overlapping genome fragments and (b) 
            #2. Perform a genomefrag vs vprot blastx GABLAM search
            #3. Load GABLAM results for NR and further QC filtering
            #4. Filter poorer hits using logPoisson(obs+1,best) >= 0.95? (i.e. < 5% chance of that few identities if actually
            #5. Count the number of best genome hits per protein too - include in output
            #6. Regenerate the revert output with the reduced protein hits.
            self.printLog('#REVNR','%s of %s viruses rejected: no quality proteins hits' % (rje.iLen(badvirus),rje.iLen(rdb.indexKeys('VirusAcc'))))


??? Are Best<0 proteins dropped from coverage calculations? If not, why not? Check Log!

            ddb = rdb

            #7. Filter according to viral coverage (40%) and local identity (30%)
            rdb = db.copyTable(rdb,'revertnr')
            rdb.addField('ProtNum',evalue=1,after='Length')
            rdb.addField('ProtHits',evalue=1,after='ProtNum')
            for entry in rdb.entries():
                entry['Length'] = int(entry['Length'])
                entry['Coverage'] = entry['Length'] * float(entry['Coverage']) / 100.0
                entry['Identity'] = entry['Length'] * float(entry['Identity']) / 100.0
                #try: entry['ProtNum'] = vdb.indexDataList('VirusAcc',entry['VirusAcc'],'ProtNum')[0]
                #except: entry['ProtNum'] = 0
                if entry['Best'] < 0: entry['ProtAcc'] = ''; entry['ProtHits'] = 0
            rdb.compress(['VirusAcc','Genome'],rules={'ProtAcc':'list','Best':'max'},joinchar='|',default='sum')    #
            rdb.dropFields(['Protein','Product'],log=False)
            badvirx = 0   # Count of viruses to filter
            for entry in rdb.entries():
                if len(string.split(entry['ProtAcc'],'|')) != entry['ProtHits']: self.debug('Protein ID/number mismatch! %s vs %s' % (entry['ProtHits'],entry['ProtAcc']))
                entry['Local'] = 100.0 * entry['Identity'] / entry['Coverage']
                if entry['Local'] < self.getNum('MinVLocID'): entry['Best'] = -1; badvirx += 1; continue
                entry['Coverage'] = 100.0 * entry['Coverage'] / entry['Length']
                if entry['Coverage'] < self.getNum('MinVCov'): entry['Best'] = -1; badvirx += 1; continue
                entry['Identity'] = 100.0 * entry['Identity'] / entry['Length']
                for field in ['Identity','Coverage','Local']: entry[field] = '%.2f' % entry[field]
            self.printLog('#QC','%s viruses rejected due to low coverage/identity' % rje.iStr(badvirx))
            rdb.dropEntriesDirect('Best',[-1])
            ddb.dropEntriesDirect('VirusAcc',rdb.indexKeys('VirusAcc'),inverse=True)
            if not rdb.entryNum(): return False
            rdb.saveToFile(append=append)
            ddb.saveToFile(append=append)

            ### [2] Generate Viral Assemblies and Consensus Sequences ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            scmd = ['autoload=T','autofilter=T','seqin=%s' % gfragfas,'goodseq=%s' % (string.join(goodfrag,','))]
            fragseq = rje_seqlist.SeqList(self.log,self.cmd_list+scmd)
            fragseq.saveSeq(seqfile='%s.fas' % nrbase)
            ## ~ [2a] Assembly BLASTs ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            self.virusAssembly('protein',basefile=nrbase,vbase=nrbase)
            self.virusAssembly('host',basefile=nrbase,vbase=nrbase)
            for virus in self.list['VBatch']:
                self.virusAssembly('genome',basefile=nrbase,vbase=virus)
            ## ~ [2b] Protein consensus output ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            #?# Why were we looking for this file and then overwriting the entries #?#
            cdb = self.db('revert.consensus',add=False,mainkeys=['Genome','Protein'])
            if not cdb:
                cdb = db.addEmptyTable('revert.consensus',['Genome','Protein','Desc','Consensus'],['Genome','Protein'])
                append = False
            vprotdict = vprotseq.makeSeqNameDic()
            for vprot in rje.sortKeys(vprotdict):
                paln = '%sASSEMBLYFAS/%s.%s.fas' % (self.getStr('RevertDir'),gbase,vprot)
                if os.path.exists(paln):
                    aseqlist = rje_seqlist.SeqList(self.log,self.cmd_list+['seqin=%s' % paln,'seqmode=tuple','autoload=T','autofilter=F'])
                    (qname,qseq) = aseqlist.seqs()[0]
                    consensus = []  #'.'] * len(qseq)
                    for i in range(len(qseq)):
                        consensus.append('.')
                        if qseq[i] == '-': consensus[-1] = '-'; continue
                        for hit in aseqlist.seqs()[1:]:
                            hseq = hit[1]
                            if hseq[i] == '-': continue
                            if hseq[i] == qseq[i]:
                                consensus[-1] = qseq[i]
                                break
                            consensus[-1] = 'x'     #?# Should an actual consensus be produced too? Harder!
                    consensus = string.join(consensus,'')
                    (pname,pdesc) = string.split(qname,maxsplit=1)
                    self.verbose(0,1,'%s %s\n%s' % (pname,pdesc,consensus))
                    cdb.addEntry({'Genome':gbase,'Protein':pname,'Desc':pdesc,'Consensus':consensus})
            if cdb.entryNum(): cdb.saveToFile(append=append)

            return True
        except: self.errorLog('REVERT.revertNR() error.'); return False


