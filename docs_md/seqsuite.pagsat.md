#PAGSAT:  Pairwise Assembled Genome Sequence Analysis Tool

	Version:      1.1.2
	Last Edit:    04/08/15

##Function:
PAGSAT is a module for the assessment of an assembled genome versus a suitable reference. For optimal results, the reference genome will be close to identical to that which should be assembled. However, comparative analyses should still be useful when different assemblies are run against a related genome - although there will not be the same expectation for 100% coverage and accuracy, inaccuracies would still be expected to make an assembly less similar to the reference.

PAGSAT has been designed and optimised with Saccharomyces cerevisiae in mind and works best with reasonably small genomes (<100 Mb) with 8-20 chromosomes. However, some of the outputs may be useful for larger or smaller genomes, either in terms of chromosome size and/or number.


## Input
Main input for PAGSAT is an assembled genome in fasta format (`assembly=FILE`) and a reference genome in fasta format
    with corresponding `*.gb` genbank download for feature extraction. 

##Output:

Primary output goes into two parent directories and a number of subdirectories. By default these directories will be named after a concatenation of the assembly and reference file names (extensions trimmed), which sets "`BASEFILE`". This can be over-ridden using `basefile=X`. Because files will be reused where possible, it is best to use `logfile=FILE` if you are simply wanting to rename the output log file. **NOTE:** The `minloclen=X` and `minlocid=X` settings will be added to file names as required (`BASEFILE.LXXXIDXX.*`) and therefore do not need to be in `basefile=X`.

The primary output directories are:

* `BASEFILE.GABLAM/`. This is where all of the reference vs assembly BLAST and GABLAM output files go. Some of these will be reused by subsequent PAGSAT runs.
* `BASEFILE.PAGSAT/`. This is where the main PAGSAT results files will go.




    Main output is a number of delimited text files and PNG graphics made with R. Details to follow.

##Commandline:
    ### ~ Input/Setup Options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    assembly=FILE   : Fasta file of assembled contigs to assess [None]
    refgenome=FILE  : Fasta file of reference genome for assessment (also *.gb for full functionality) [None]
    spcode=X        : Species code for reference genome (if not already processed by rje_genbank) [None]
    ### ~ Reference vs Assembly Options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    minlocid=X      : Minimum percentage identity for local hits mapping to chromosome coverage [99.0]
    minloclen=X     : Mininum length for local hits mapping to chromosome coverage [1000]
    genesummary=T/F : Whether to include reference gene searches in summary data [True]
    protsummary=T/F : Whether to include reference protein searches in summary data [True]
    ### ~ Output Options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    basefile=X      : Basename for output files and directories. (Leading directories will be trimmed.) [assembly+ref]
    rgraphics=T/F   : Whether to generate PNG graphics using R. (Needs R installed and setup) [True]
    dotplots=T/F    : Whether to use gablam.r to output dotplots for all ref vs assembly. [False]
    report=T/F      : Whether to generate HTML report [True]
    ### ~ Comparison Options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    compare=FILES   : Compare assemblies selected using a list of *.Summary.tdt files (wildcards allowed). []
    fragcov=LIST    : List of coverage thresholds to count min. local BLAST hits (checks integrity) [50,90,95,99]
    chromcov=LIST   : Report no. of chromosomes covered by a single contig at different %globID (GABLAM table) [95,98,99]
    ### ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
"""
#########################################################################################################################
### SECTION I: GENERAL SETUP & PROGRAM DETAILS                                                                          #
#########################################################################################################################
import os, string, sys, time
slimsuitepath = os.path.abspath(os.path.join(os.path.dirname(os.path.realpath(__file__)),'../')) + os.path.sep
sys.path.append(os.path.join(slimsuitepath,'libraries/'))
sys.path.append(os.path.join(slimsuitepath,'tools/'))
### User modules - remember to add *.__doc__ to cmdHelp() below ###
import rje, rje_db, rje_genbank, rje_obj, rje_seqlist, rje_tree
import rje_dismatrix_V3 as rje_dismatrix
import gablam
#########################################################################################################################
def history():  ### Program History - only a method for PythonWin collapsing! ###
    '''
    # 1.0.0 - Initial working version for based on rje_pacbio assessment=T.
    # 1.1.0 - Fixed bug with gene and protein summary data. Removed gene/protein reciprocal searches. Added compare mode.
    # 1.1.1 - Added PAGSAT output directory for tidiness!
    # 1.1.2 - Renamed the PacBio class PAGSAT.
    '''
#########################################################################################################################
def todo():     ### Major Functionality to Add - only a method for PythonWin collapsing! ###
    '''
    # [Y] : Populate Module Docstring with basic info.
    # [Y] : Populate makeInfo() method with basic info.
    # [ ] : Add full description of program to module docstring.
    # [Y] : Create initial working version of program.
    # [ ] : Add REST outputs to restSetup() and restOutputOrder()
    # [ ] : Add to SLiMSuite or SeqSuite.
    # [ ] : Add reduced functionality if genbank file not given (i.e. no features).
    # [ ] : Add HTML report output.
    # [ ] : Add indels to QAssemble
    # [ ] : Have a min minloclen (=localcut) but then try increasing by 1kb chunks without increasing "N" periods?
    # [Y] : Calculate the difference from Reference as a number for comparisons.
    # [ ] : Pull out "N" regions of the reference - QAssemble back against the pre-assembly and subreads.
    # [ ] : Add (interactive?) reformatting of *.full.fas for refgenome input.
    # [Y] : Include minloclen in relevant file names - GABLAM and default basefile.
    # [Y] : Consider using minloclen for localcut=X GABLAM Cut-off length for local alignments contributing to global stats.
    # [Y] : Option to switch off Gene and Protein searches for increased speed. (Need to edit R summGraph() too)
    # [ ] : Improve gene search to extend hits to full length of genes/proteins.
    # [ ] : Separate minloclen and localcut?
    # [ ] : Add thumbnails=T/F for report and R graphics
    # [ ] : Add maxcontig=X for a single summary page. (Ask to proceed if more contigs?)
    # [ ] : Add summary stats for assembly and reference? (Could load them into SeqList objects)
    # [ ] : Add reading of unitig coverage and quality scores from quiver (*.qv.csv files)
    # [Y] : Need to tidy up outputs. Generate a *.PAGSAT/ directory for most outputs: update R script accordingly.
    # [ ] : blastdir=PATH   : Path for blast results file (unless keepblast=F) [./assembly.BLAST/]
    # [ ] : Add separate GABLAM directory for feature searches? (./assembly.GABLAM/) (These ignore cutoffs, right?)
    # [ ] : Add (and distinguish) minlocid to output file names as well as minloclen. (Make integer? *.LXXX.IDXX.*)
    '''
#########################################################################################################################
def makeInfo(): ### Makes Info object which stores program details, mainly for initial print to screen.
    '''Makes Info object which stores program details, mainly for initial print to screen.'''
    (program, version, last_edit, copy_right) = ('PAGSAT', '1.1.1', 'July 2015', '2015')
    description = 'Pairwise Assembled Genome Sequence Analysis Tool'
    author = 'Dr Richard J. Edwards.'
    comments = ['This program is still in development and has not been published.',rje_obj.zen()]
    return rje.Info(program,version,last_edit,description,author,time.time(),copy_right,comments)
#########################################################################################################################
def cmdHelp(info=None,out=None,cmd_list=[]):   ### Prints *.__doc__ and asks for more sys.argv commands
    '''Prints *.__doc__ and asks for more sys.argv commands.'''
    try:### ~ [1] ~ Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
        if not info: info = makeInfo()
        if not out: out = rje.Out()
        ### ~ [2] ~ Look for help commands and print options if found ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
        cmd_help = cmd_list.count('help') + cmd_list.count('-help') + cmd_list.count('-h')
        if cmd_help > 0:
            print '\n\nHelp for %s %s: %s\n' % (info.program, info.version, time.asctime(time.localtime(info.start_time)))
            out.verbose(-1,4,text=__doc__)
            if rje.yesNo('Show general commandline options?'): out.verbose(-1,4,text=rje.__doc__)
            if rje.yesNo('Quit?'): sys.exit()           # Option to quit after help
            cmd_list += rje.inputCmds(out,cmd_list)     # Add extra commands interactively.
        elif out.stat['Interactive'] > 1: cmd_list += rje.inputCmds(out,cmd_list)    # Ask for more commands
        ### ~ [3] ~ Return commands ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
        return cmd_list
    except SystemExit: sys.exit()
    except KeyboardInterrupt: sys.exit()
    except: print 'Major Problem with cmdHelp()'
#########################################################################################################################
def setupProgram(): ### Basic Setup of Program when called from commandline.
    '''
    Basic Setup of Program when called from commandline:
    - Reads sys.argv and augments if appropriate
    - Makes Info, Out and Log objects
    - Returns [info,out,log,cmd_list]
    '''
    try:### ~ [1] ~ Initial Command Setup & Info ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
        info = makeInfo()                                   # Sets up Info object with program details
        cmd_list = rje.getCmdList(sys.argv[1:],info=info)   # Reads arguments and load defaults from program.ini
        out = rje.Out(cmd_list=cmd_list)                    # Sets up Out object for controlling output to screen
        out.verbose(2,2,cmd_list,1)                         # Prints full commandlist if verbosity >= 2 
        out.printIntro(info)                                # Prints intro text using details from Info object
        cmd_list = cmdHelp(info,out,cmd_list)               # Shows commands (help) and/or adds commands from user
        log = rje.setLog(info,out,cmd_list)                 # Sets up Log object for controlling log file output
        return (info,out,log,cmd_list)                      # Returns objects for use in program
    except SystemExit: sys.exit()
    except KeyboardInterrupt: sys.exit()
    except: print 'Problem during initial setup.'; raise
#########################################################################################################################
### END OF SECTION I                                                                                                    #
#########################################################################################################################

                                                    ### ~ ### ~ ###

#########################################################################################################################
### SECTION II: PAGSAT Class                                                                                            #
#########################################################################################################################
class PAGSAT(rje_obj.RJE_Object):
    '''
    PAGSAT Class. Author: Rich Edwards (2015).

    Str:str
    - Assembly=FILE   : Fasta file of assembled contigs to assess [None]
    - RefBase=X       : Basefile for reference genome for assessment (*.gb) [None]
    - RefGenome=FILE  : Fasta file of reference genome for assessment (also *.gb for full functionality) [None]
    - ResDir          : Results directory = BASEFILE.PAGSAT/

    Bool:boolean
    - DotPlots=T/F    : Whether to use gablam.r to output dotplots for all ref vs assembly. [False]
    - GeneSummary=T/F : Whether to include reference gene searches in summary data [True]
    - ProtSummary=T/F : Whether to include reference protein searches in summary data [True]
    - RGraphics=T/F   : Whether to generate PNG graphics using R [True]
    - Report=T/F      : Whether to generate HTML report [True]

    Int:integer
    - MinLocLen=X     : Mininum length for local hits mapping to chromosome coverage [100]

    Num:float
    - MinLocID=X      : Minimum percentage identity for local hits mapping to chromosome coverage [0.99]

    File:file handles with matching str filenames
    
    List:list
    - ChromCov=LIST   : Report no. of chromosomes covered by a single contig at different %globID (GABLAM table) [95,98,99]
    - Compare=FILES   : Special mode to compare a list of *.Summary.tdt files (wildcards allowed). []
    - FragCov=LIST    : List of coverage thresholds to count min. local BLAST hits (checks integrity) [50,90,95,99]

    Dict:dictionary    

    Obj:RJE_Objects
    - Features  : Reference Features Database table (reused for Compare=T).
    '''
#########################################################################################################################
    ### <1> ### Class Initiation etc.: sets attributes                                                                  #
#########################################################################################################################
    def _setAttributes(self):   ### Sets Attributes of Object
        '''Sets Attributes of Object.'''
        ### ~ Basics ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
        self.strlist = ['Assembly','RefBase','RefGenome','ResDir']
        self.boollist = ['DotPlots','GeneSummary','ProtSummary','RGraphics','Report']
        self.intlist = ['MinLocLen']
        self.numlist = ['MinLocID']
        self.filelist = []
        self.listlist = ['ChromCov','Compare','FragCov']
        self.dictlist = []
        self.objlist = ['DB','Features']
        ### ~ Defaults ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
        self._setDefaults(str='None',bool=False,int=0,num=0.0,obj=None,setlist=True,setdict=True,setfile=True)
        self.setStr({})
        self.setBool({'DotPlots':False,'GeneSummary':True,'ProtSummary':True,'RGraphics':True,'Report':True})
        self.setInt({'MinLocLen':1000})
        self.setNum({'MinLocID':99.0})
        self.list['ChromCov'] = [95,98,99]
        self.list['FragCov'] = [50,90,95,99]
        ### ~ Other Attributes ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
        self._setForkAttributes()   # Delete if no forking
#########################################################################################################################
    def _cmdList(self):     ### Sets Attributes from commandline
        '''
        Sets attributes according to commandline parameters:
        - see .__doc__ or run with 'help' option
        '''
        for cmd in self.cmd_list:
            try:
                self._generalCmd(cmd)   ### General Options ### 
                self._forkCmd(cmd)  # Delete if no forking
                ### Class Options (No need for arg if arg = att.lower()) ### 
                #self._cmdRead(cmd,type='str',att='Att',arg='Cmd')  # No need for arg if arg = att.lower()
                #self._cmdReadList(cmd,'str',[])   # Normal strings
                #self._cmdReadList(cmd,'path',['Att'])  # String representing directory path 
                self._cmdReadList(cmd,'file',['Assembly','RefGenome'])  # String representing file path
                #self._cmdReadList(cmd,'date',['Att'])  # String representing date YYYY-MM-DD
                self._cmdReadList(cmd,'bool',['DotPlots','GeneSummary','ProtSummary','RGraphics','Report'])  # True/False Booleans
                self._cmdReadList(cmd,'int',['MinLocLen'])   # Integers
                #self._cmdReadList(cmd,'float',[]) # Floats
                self._cmdReadList(cmd,'perc',['MinLocID'])
                #self._cmdReadList(cmd,'max',['Att'])   # Integer value part of min,max command
                #self._cmdReadList(cmd,'list',[])  # List of strings (split on commas or file lines)
                self._cmdReadList(cmd,'ilist',['ChromCov','FragCov'])  # List of strings (split on commas or file lines)
                #self._cmdReadList(cmd,'clist',['Att']) # Comma separated list as a *string* (self.str)
                self._cmdReadList(cmd,'glist',['Compare']) # List of files using wildcards and glob
                #self._cmdReadList(cmd,'cdict',['Att']) # Splits comma separated X:Y pairs into dictionary
                #self._cmdReadList(cmd,'cdictlist',['Att']) # As cdict but also enters keys into list
            except: self.errorLog('Problem with cmd:%s' % cmd)
#########################################################################################################################
    ### <2> ### Main Class Backbone                                                                                     #
#########################################################################################################################
    def run(self):  ### Main run method
        '''Main run method.'''
        try:### ~ [1] ~ Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            if not self.setup(): return False
            ### ~ [2] ~ Add main run code here ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            if self.list['Compare']: return self.compare()
            if self.getBool('Report'): return self.report()
            else: return self.assessment()
        except:
            self.errorLog(self.zen())
            raise   # Delete this if method error not terrible
#########################################################################################################################
    def setup(self):    ### Main class setup method.
        '''Main class setup method.'''
        try:### ~ [1] Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            self.printLog('#~~#','## ~~~~~ PAGSTAT Setup ~~~~~ ##')
            self.obj['DB'] = rje_db.Database(self.log,self.cmd_list)
            #if self.getStrLC('REST') and not self.basefile(return_none=''): self.basefile('pagsat')
            if self.list['Compare']:
                if not self.basefile(return_none=''): self.basefile('pagsat')
                return True
            checkfiles = []
            ## ~ [1a] Reference Genome ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            if rje.exists('%s.gb' % self.getStr('RefGenome')): self.setStr({'RefBase':self.getStr('RefGenome')})
            else: self.setStr({'RefBase':rje.baseFile(self.getStr('RefGenome'))})
            rungb = False   # Whether to run rje_genbank on RefGenome
            for rfile in ['full.fas','gene.fas','prot.fas','Feature.tdt']:
                gfile = '%s.%s' % (self.getStr('RefBase'),rfile)
                self.printLog('#CHECK','%s: %s' % (gfile,{True:'Found.',False:'Missing!'}[os.path.exists(gfile)]))
                rungb = rungb or not os.path.exists(gfile)
                checkfiles.append(gfile)
            self.debug('Run Genbank: %s' % rungb)
            if rungb:
                gcmd = ['protacc=locus_tag','details=product,gene_synonym,note,db_xref']   # Defaults
                gcmd += self.cmd_list   # Can over-ride/add. This include spcode=X
                gcmd += ['seqin=%s.gb' % self.getStr('RefBase'),'taxdir=','tabout=T','fasout=full,gene,cds,prot']
                rje_genbank.GenBank(self.log,gcmd).run()
                for cfile in checkfiles:
                    if not rje.exists(cfile): raise IOError('Cannot find %s!' % cfile)
            if not self.getStr('RefGenome').endswith('.fas') or not rje.exists(self.getStr('RefGenome')):
                self.printLog('#NAMES','%s.full.fas sequence names will not be suitable.' % self.getStr('RefBase'))
                self.printLog('#NAMES','Please modify gene names in %s.full.fas (e.g. ChrX) and save as %s.fas re-run.' % (self.getStr('RefBase'),self.getStr('RefBase')))
                self.printLog('#NAMES','Then re-run with refgenome=%s.fas.' % self.getStr('RefBase'))
                return False
            self.printLog('#REF','Reference genome fasta: %s' % self.getStr('RefGenome'))
            if not rje.exists(self.getStr('RefGenome')): raise IOError('Cannot find RefGenome: %s!' % self.getStr('RefGenome'))
            ## ~ [1b] Assembly ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            if not rje.exists(self.getStr('Assembly')): raise IOError('Cannot find Assembly: %s!' % self.getStr('Assembly'))
            ### ~ [2] Report on Key settings ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            self.printLog('#INPUT','Assembly file: %s' % self.getStr('Assembly'))
            self.printLog('#INPUT','Reference genome file: %s' % self.getStr('RefGenome'))
            self.printLog('#INPUT','Reference genbank file: %s.gb' % self.getStr('RefBase'))
            minloclen = self.getInt('MinLocLen')    #!# Add to basefile #!#
            self.printLog('#PARAM','Min. local BLAST alignment length: %sbp' % rje.iStr(minloclen))
            if not self.baseFile(return_none=None):
                self.baseFile('%s.%s.%d' % (rje.baseFile(self.getStr('Assembly'),strip_path=True),rje.baseFile(self.getStr('RefGenome'),strip_path=True),minloclen))
            basedir = '%s.PAGSAT/' % self.baseFile()
            rje.mkDir(self,basedir)
            self.baseFile('%s%s' % (basedir,os.path.basename(self.baseFile())))
            self.printLog('#BASE',self.baseFile())
            self.db().basefile(self.basefile())
            return True     # Setup successful
        except: self.errorLog('Problem during %s setup.' % self.prog()); return False  # Setup failed
#########################################################################################################################
    def restSetup(self):    ### Sets up self.dict['Output'] and associated output options if appropriate.
        '''
        Run with &rest=help for general options. Run with &rest=full to get full server output as text or &rest=format
        for more user-friendly formatted output. Individual outputs can be identified/parsed using &rest=OUTFMT for:

        coverage = main results table
        '''
        try:### ~ [0] ~ Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            for outfmt in self.restOutputOrder(): self.dict['Output'][outfmt] = 'No output generated.'
            #!# Add specific program output here. Point self.dict['Output'][&rest=X] to self.str key.
            return
        except: self.errorLog('RestSetup error')
#########################################################################################################################
    def restOutputOrder(self): return ['coverage']
#########################################################################################################################
    ### <3> ### PAGSAT GABLAM Methods                                                                                   #
#########################################################################################################################
    def runGABLAM(self,gabcmd,blastgz=True): ### Runs GABLAM with given commands and basefile, managing *blast file.
        '''
        Runs GABLAM with given commands and basefile, managing *blast file. Adds minloclen for actual run.
        >> gabcmd:list = List of GABLAM run commands. Will extract basefile from this list.
        >> blastgz:bool [True] = whether to make/process a general BLAST file if possible. (e.g. rename and g(un)zip)
        '''
        try:### ~ [0] Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            basefile = None
            for gcmd in gabcmd:
                if gcmd.startswith('basefile='): basefile = string.split(gcmd,'=',1)[1]
            self.printLog('#~~#','## ~~~~~ %s GABLAM ~~~~~ ##' % basefile)
            # Set blastbase = basefile name for blast file
            if basefile.endswith('.%d' % self.getInt('MinLocLen')): blastbase = string.join(string.split(basefile,'.')[:-1],'.')
            else: blastbase = basefile
            ### ~ [1] Run GABLAM, processing BLAST file as required ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            blastfile = '%s.blast' % blastbase
            # Unzip file if required
            if rje.exists('%s.gz' % blastfile) and blastgz:
                os.system('gunzip %s.gz' % blastfile)
                self.printLog('#GUNZIP','%s unzipped.' % blastfile)
            # Rename BLAST file if found
            if rje.exists(blastfile) and blastbase != basefile:
                os.rename(blastfile,'%s.blast' % basefile)
                self.printLog('#BLAST','%s -> %s.blast' % (blastfile,basefile))
            elif not rje.exists(blastfile): self.printLog('#BLAST','%s not found.' % (blastfile))
            # Run GABLAM
            gablam.GABLAM(self.log,gabcmd).run()
            # Rename BLAST file if kept
            if rje.exists('%s.blast' % basefile) and blastbase != basefile:
                os.rename('%s.blast' % basefile,blastfile)
                self.printLog('#BLAST','%s.blast -> %s' % (basefile,blastfile))
            # (Re)zip BLAST file if required
            if rje.exists(blastfile) and blastgz:
                os.system('gzip %s' % blastfile)
                self.printLog('#GZIP','%s (re)zipped.' % blastfile)
            return True
        except: self.errorLog('%s.runGABLAM() error' % self.prog()); return False
#########################################################################################################################
    def qAssembleGABLAM(self,gtype='Assembly'):   ### Generate GABLAM analyses for assembly assessment.
        '''
        Generate GABLAM analyses for assembly assessment.
        >> gtype:str ['qassemble'] = type of GABLAM to run (Assembly/Reciprocal/Genes/Proteins/Genes.Reciprocal/Proteins.Reciprocal)
        '''
        try:### ~ [0] Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            ## Process reference gb file if required and find genome, genes and proteins
            refbase = self.getStr('RefBase')
            basefile = self.baseFile()
            gdir = '%s.GABLAM/' % basefile
            if gtype not in ['Assembly','Reciprocal'] and basefile.endswith('.%d' % self.getInt('MinLocLen')):
                gdir = '%s.GABLAM/' % string.join(string.split(basefile,'.')[:-1],'.')
                gbase = '%s%s' % (gdir,string.join(string.split(self.baseFile(strip_path=True),'.')[:-1],'.'))
            else: gbase = '%s%s' % (gdir,self.baseFile(strip_path=True))
            self.printLog('#GDIR',gdir)
            rje.mkDir(self,gdir,log=True)
            if not self.force():
                runfound = True
                if gtype == 'Assembly' and not rje.exists('%s.hitsum.tdt' % gbase): runfound = False
                if gtype == 'Assembly' and not rje.exists('%s.gablam.tdt' % gbase): runfound = False
                if gtype == 'Assembly' and not rje.exists('%s.local.tdt' % gbase): runfound = False
                if gtype != 'Assembly' and not rje.exists('%s.%s.hitsum.tdt' % (gbase,gtype)): runfound = False
                self.printLog('#GABLAM','%s GABLAM %s.* found: %s' % (gtype,gbase,runfound))
                if runfound: return True
            if gbase.endswith('.%d' % self.getInt('MinLocLen')): ftbase = string.join(string.split(gbase,'.')[:-1],'.')
            else: ftbase = gbase
            ## Might want to set forks for speed up
            if self.getInt('Forks') < 2: self.printLog('#INFO','Consider setting forks=X to speed up multiple BLASTs.')
            ## GABLAM defaults that can be over-ridden by commandline
            gabdefault = ['keepblast=T','fullblast=T','blastdir=%s' % gdir,'dismat=F','distrees=F','disgraph=F','dotplots=F']
            ## GABLAM options that must be set
            gabcmd = gabdefault + self.cmd_list + ['qassemble=T','outstats=GABLAM','qryacc=F','percres=T','localcut=%d' % self.getInt('MinLocLen')]
            fascmd = ['fasout=T','fragfas=T','combinedfas=T','localcut=0']

            ### ~ [1] Perform different GABLAM searches ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            # 1. QAssemble GABLAM of the reference genome against the assembly to get full genome coverage.
            if gtype == 'Assembly':
                gcmd = ['seqin=%s' % self.getStr('RefGenome'),'searchdb=%s' % self.getStr('Assembly'),'dna=T','blastp=blastn','basefile=%s' % gbase,'dotplots=%s' % self.getBool('DotPlots'),'dotlocalmin=%s' % self.getInt('MinLocLen')]
                #gablam.GABLAM(self.log,gabcmd + gcmd).run()
                self.runGABLAM(gabcmd + gcmd)
            # 2. QAssemble GABLAM of the assembly versus reference genome to assess assembly accuracy in terms of excess sequence.
            if gtype == 'Reciprocal':
                gcmd = ['seqin=%s' % self.getStr('Assembly'),'searchdb=%s' % self.getStr('RefGenome'),'dna=T','blastp=blastn','basefile=%s.Reciprocal' % gbase]
                #gablam.GABLAM(self.log,gabcmd + gcmd).run()
                self.runGABLAM(gabcmd + gcmd)
            # 3. QAssemble GABLAM of the reference genes (from Genbank annotation) to assess accuracy in terms of annotated features.
            if gtype == 'Genes':
                gcmd = fascmd + ['seqin=%s.gene.fas' % refbase,'searchdb=%s' % self.getStr('Assembly'),'dna=T','blastp=blastn','basefile=%s.Genes' % ftbase,'fasdir=%s.GeneHits/'% ftbase]
                #gablam.GABLAM(self.log,gabcmd + gcmd).run()
                self.runGABLAM(gabcmd + gcmd)
            # Perform Reciprocal search of hit genes
            if gtype == 'Genes.Reciprocal':
                gcmd = ['searchdb=%s.gene.fas' % refbase,'seqin=%s.Genes.fas' % ftbase,'dna=T','blastp=blastn','basefile=%s.Genes.Reciprocal' % ftbase]
                #gablam.GABLAM(self.log,gabcmd + gcmd).run()
                self.runGABLAM(gabcmd + gcmd)
            # 4. QAssemble GABLAM of the reference proteins (from Genbank annotation) to assess accuracy in terms of proteome coverage.
            if gtype == 'Proteins':
                gcmd = fascmd + ['seqin=%s.prot.fas' % refbase,'searchdb=%s' % self.getStr('Assembly'),'blastp=tblastn','basefile=%s.Proteins' % ftbase,'fasdir=%s.ProtHits/'% ftbase]
                #gablam.GABLAM(self.log,gabcmd + gcmd).run()
                self.runGABLAM(gabcmd + gcmd)
            # Perform Reciprocal search of hit protein-coding sequences versus proteins
            #Q# Should these be translated first?
            if gtype == 'Proteins.Reciprocal':
                gcmd = ['searchdb=%s.prot.fas' % refbase,'seqin=%s.Proteins.fas' % ftbase,'blastp=blastx','basefile=%s.Proteins.Reciprocal' % ftbase]
                #gablam.GABLAM(self.log,gabcmd + gcmd).run()
                self.runGABLAM(gabcmd + gcmd)
        except: self.errorLog('%s.qAssembleGABLAM error' % self.prog())
#########################################################################################################################
    def selfQAssemble(self,genome=None):    ### Runs QAssemble GABLAM against self.
        '''
        Runs QAssemble GABLAM against self.
        >> genome:str = Genome to self QAssemble. Uses self.getStr('RefGenome') if None.
        << selfdb = Database Object with HitSum and Local tables loaded.
        '''
        try:### ~ [0] Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            if not genome: genome = self.getStr('RefGenome')
            genbase = '%s.%d' % (rje.baseFile(genome),self.getInt('MinLocLen'))
            selfdb = rje_db.Database(self.log,self.cmd_list+['basefile=%s' % genbase])
            ## ~ [1] Check for existing run data ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            if not self.force():
                hdb = selfdb.addTable(mainkeys=['Qry'],name='hitsum',expect=False)
                gdb = selfdb.addTable(mainkeys=['Qry','Hit'],name='gablam',expect=False)
                ldb = selfdb.addTable(mainkeys=['Qry','Hit','AlnNum'],name='local',expect=False)
                if hdb and ldb and gdb: return selfdb
            ## ~ [2] Run GABLAM ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            ## Might want to set forks for speed up
            if self.getInt('Forks') < 2: self.printLog('#INFO','Consider setting forks=X to speed up multiple BLASTs.')
            ## Process reference gb file if required and find genome, genes and proteins
            blastdir = rje.makePath(os.path.dirname(genbase))
            gabdefault = ['keepblast=T','fullblast=T','blastdir=%s' % blastdir,'dismat=F','distrees=F','disgraph=F','dotplots=F']
            ## GABLAM options that must be set
            gabcmd = gabdefault + self.cmd_list + ['qassemble=T','outstats=GABLAM','qryacc=F','percres=T']
            gabcmd += ['seqin=%s' % genome,'dna=T','blastp=blastn','basefile=%s' % genbase,'selfhit=T','selfsum=T']
            #gablam.GABLAM(self.log,gabcmd).run()
            self.runGABLAM(gabcmd)
            hdb = selfdb.addTable(mainkeys=['Qry'],name='hitsum',expect=False)
            gdb = selfdb.addTable(mainkeys=['Qry','Hit'],name='gablam',expect=False)
            ldb = selfdb.addTable(mainkeys=['Qry','Hit','AlnNum'],name='local',expect=False)
            if hdb and ldb and gdb: return selfdb
            else: return None
        except: self.errorLog('%s.selfQAssemble error' % self.prog()); return None
#########################################################################################################################
    def disMatrixOut(self,gtables=[]): ### Output BLAST GABLAM distance matrix and Tree.
        '''
        Output BLAST GABLAM distance matrix and Tree.
        >> gtables:list [] = List of GABLAM summary tables to combine into dismatrix and tree.
        '''
        try:### ~ [0] ~ Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            gablam = rje_dismatrix.DisMatrix(self.log,self.cmd_list+['basefile=%s' % self.baseFile()])
            gablam.setStr({'Name':'%s GABLAM' % self.baseFile()})
            diskey = 'Qry_AlnID'

            ### ~ [1] ~ Generate and output DisMatrix ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            for table in gtables:
                #self.debug(self.printLog('#DIS','Adding distances from %s' % table.name()))
                if not table: raise ValueError('Problem with PacBio dismatrix tables: %s' % gtables)
                table.dataFormat({diskey:'float','Hit_AlnID':'float'})
                for entry in table.entries():
                    gablam.addDis(entry['Qry'],entry['Hit'],100.0-entry[diskey])
                    # Ref vs Assembly needs to be added both ways round
                    if not gablam.getDis(entry['Hit'],entry['Qry']): gablam.addDis(entry['Hit'],entry['Qry'],100.0-entry['Hit_AlnID'])
                    #self.debug('%s vs %s (%s & %s)' % (entry['Qry'],entry['Hit'],gablam.getDis(entry['Qry'],entry['Hit']),gablam.getDis(entry['Hit'],entry['Qry'])))
            gablam.saveMatrix(filename='%s.dismatrix.tdt' % self.baseFile())

            ### ~ [2] ~ Make DisMatrix symmetrical on mean difference and generate tree ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            gablam.forceSymmetry(method='mean',missing=100.0)
            #gablam.rename(self.dict['NameMap'])    #!# Make tree-happy names #!#
            ## ~ [2a] ~ Generate tree outputs ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            upgma = rje_tree.Tree(self.log,['savetype=none','treeformats=nwk,text,png']+self.cmd_list+['autoload=F'])
            gablam.savePNG(upgma)
        except: self.errorLog('Major problem with %s.disMatrixOut' % self)
#########################################################################################################################
    ### <4> ### PAGSAT Assessment Methods                                                                               #
#########################################################################################################################
    def assessment(self,qassemble=True):   ### Generate GABLAM analyses and summarise assembly assessment.
        '''Generate GABLAM analyses and summarise assembly assessment.'''
        try:### ~ [0] Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            self.printLog('#~~#','## ~~~~~ PAGSTAT Assessment ~~~~~ ##')
            db = self.db()
            minloclen = self.getInt('MinLocLen')    #!# Add to basefile #!#
            minid = self.getNum('MinLocID') / 100.0
            ## ~ [0a] Load Sequence files ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            # Read in reference and assembly to seqlists
            refseq = rje_seqlist.SeqList(self.log,self.cmd_list+['seqin=%s' % self.getStr('RefGenome'),'autoload=T','seqmode=file'])
            assembly = rje_seqlist.SeqList(self.log,self.cmd_list+['seqin=%s' % self.getStr('Assembly'),'autoload=T','seqmode=file'])
            ## ~ [0b] Reference All-by-all (including self-assessment benchmark) ~~~~~~~~~~~~~~~~~~ ##
            # NOTE: Cannot do a combined reference+assembly self-GABLAM as QAssemble stats would be messed up.
            # >> This is actually better in some ways as reference self-search can be re-used!
            selfdb = self.selfQAssemble()
            if not selfdb: raise ValueError('Reference self-GABLAM failure.')
            for table in ['hitsum','local','gablam']:
                tdb = selfdb.getTable(table)
                tdb.setStr({'Name':'Self.%s' % table})
                tdb.baseFile(self.baseFile())
                db.list['Tables'].append(tdb)
            ## ~ [0c] Assembly All-by-all for dismatrix and tree ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            aselfdb = self.selfQAssemble(self.getStr('Assembly'))
            if not aselfdb: raise ValueError('Assembly self-GABLAM failure.')
            ## ~ [0d] Load/Generate GABLAM Tables ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            gdir = '%s.GABLAM/' % self.baseFile()
            gbase = '%s%s' % (gdir,self.baseFile(strip_path=True))
            db.baseFile(gbase)
            # Look to add QAssemble GABLAM tables: run qAssembleGABLAM() if force/missing.
            self.qAssembleGABLAM('Assembly')
            qrefdb = self.db(table='hitsum',add=True,forcecheck=True,mainkeys=['Qry'])
            if not qrefdb: raise IOError('Failed to generate %s.hitsum.tdt' % self.db().baseFile())
            qrefdb.setStr({'Name':'Reference.hitsum'})
            gdb = self.db(table='gablam',add=True,forcecheck=True,mainkeys=['Qry','Hit'])
            # Read in local genome alignment results
            locdb = self.db(table='local',add=True,forcecheck=True,mainkeys=['Qry','Hit','AlnNum'])
            #if qassemble and not locdb: self.qAssembleGABLAM('Assembly'); return self.assessment(False)
            #if qassemble and not (qrefdb and gdb): self.qAssembleGABLAM('Assembly'); return self.assessment(False)
            self.qAssembleGABLAM('Reciprocal')
            qassdb = self.db(table='Reciprocal.hitsum',add=True,forcecheck=True,mainkeys=['Qry'])
            #if qassemble and not qassdb: self.qAssembleGABLAM('Reciprocal'); return self.assessment(False)
            qassdb.setStr({'Name':'Assembly.hitsum'})
            # Read in gene and protein results
            if gbase.endswith('.%d' % self.getInt('MinLocLen')):
                ftdir = string.join(string.split(self.baseFile(),'.')[:-1],'.')
                ftbase = string.join(string.split(self.baseFile(strip_path=True),'.')[:-1],'.')
                ftbase = '%s.GABLAM/%s' % (ftdir,ftbase)
            else: ftbase = gbase
            db.baseFile(ftbase)
            #i# NOTE: Reciprocal Gene and Protein searches have been disabled for now as not that useful.
            genedb = protdb = grepdb = prepdb = None
            if self.getBool('GeneSummary'):
                self.qAssembleGABLAM('Genes')
                genedb = self.db(table='Genes.hitsum',add=True,forcecheck=True,mainkeys=['Qry'])
                #if qassemble and not genedb: self.qAssembleGABLAM('Genes'); return self.assessment(False)
                #self.qAssembleGABLAM('Genes.Reciprocal')
                #grepdb = self.db(table='Genes.Reciprocal.hitsum',add=True,forcecheck=True,mainkeys=['Qry'])
                #if qassemble and not grepdb: self.qAssembleGABLAM('Genes.Reciprocal'); return self.assessment(False)
            if self.getBool('ProtSummary'):
                self.qAssembleGABLAM('Proteins')
                protdb = self.db(table='Proteins.hitsum',add=True,forcecheck=True,mainkeys=['Qry'])
                #if qassemble and not protdb: self.qAssembleGABLAM('Proteins'); return self.assessment(False)
                #self.qAssembleGABLAM('Proteins.Reciprocal')
                #prepdb = self.db(table='Proteins.Reciprocal.hitsum',add=True,forcecheck=True,mainkeys=['Qry'])
                #if qassemble and not prepdb: self.qAssembleGABLAM('Proteins.Reciprocal'); return self.assessment(False)
            db.baseFile(self.baseFile())
            for table in db.tables(): table.baseFile(self.baseFile())

            # Plot both chr-contig and chr-chr in same table
            # Generate stats on duplication (contigs > self) and fragmentation (no local hits?) for each chromosome
            # ? Can we also map genes and proteins to chromosomes and make the summary per chromosome as well as total?
            # ? Should we also perform the gene/protein searches against both Reference and Assembly for benchmark?

            ### ~ [1] Generate Summary Tables, Charts and Statistics ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            self.printLog('#~~#','## ~~~~~ PAGSTAT Summary Tables ~~~~~ ##')
            ## ~ [1a] Generate Distance Matrix and Tree ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            # Think about how best to make the distance matrix and tree. Add an assembly self-QAssemble and combine?
            self.disMatrixOut([gdb,self.db('Self.gablam'),aselfdb.getTable('gablam')])
            ## ~ [1b] Generate Summary Table ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            # Add summary columns etc.
            sumtab = []
            for table in [self.db('Self.hitsum'),qrefdb,qassdb,genedb,protdb,grepdb,prepdb]:
                if not table: continue
                self.printLog('#TABLE','### ~~~~~~~~ %s ~~~~~~~~ ###' % table.name())
                table.setStr({'Name':string.replace(table.name(),'hitsum','Coverage')})
                table.dataFormat({'HitNum':'int','Positives':'int','EVal':'int','Length':'int','Coverage':'int','Identity':'int'})
                table.makeField('Length-Coverage','Missing',evalue=0)
                table.makeField('Coverage-Identity','Errors',evalue=0)
                table.dataFormat({'Missing':'int','Errors':'int'})
                table.addField('Perfect',evalue=0)
                for entry in table.entries():
                    if not entry['Missing'] and not entry['Errors']: entry['Perfect'] = 1
                table.saveToFile()
                sumtab.append(db.copyTable(table,string.replace(table.name(),'.Coverage','')))
            # Output summary statistics
            covdb = None
            for table in sumtab:
                table.dropFields(['MaxScore','EVal'])
                table.addField('N',evalue=1)
                table.addField('Summary',evalue=table.name())
                table.compress(['Summary'],default='sum')
                table.list['Fields'] = ['Summary'] + table.fields()[:-1]
                table.dropField('Qry')
                if covdb: db.mergeTables(covdb,table)
                else: covdb = table; table.setStr({'Name':'Summary'})
            covdb.saveToFile()
            # Generate Excel file
            if self.dev():
                try:
                    import XlsxWriter
                    #!# Add code here
                except: self.errorLog('XlsxWriter not on system: no Excel output')

            ### ~ [2] Order assembly contigs and reference by matches (based on biggest local alignments) ~~~~~~~~~~~ ###
            locdb.dataFormat({'Length':'int','Identity':'int','QryStart':'int','QryEnd':'int','SbjStart':'int','SbjEnd':'int'})
            locdb.dropField('Positives')
            locdb.makeField('Identity/Length','Local')
            locdb.dropEntries(['Identity<%f' % minid,'Length<%d' % minloclen],inverse=False,log=True,logtxt='Removing poor local hits')
            # Create lists of contigs and chromosomes from seqlists
            chrom = refseq.names()
            contigs = assembly.names()
            mapping = []
            # Work through local alignments in identity (count) order for primary pairings
            for lentry in locdb.sortedEntries('Identity',reverse=True):
                if not contigs: break
                if lentry['Hit'] not in contigs: continue
                # If contig OR chromosome still in list:
                # a. Add to assembly list: (chr,start,end,contig,start,end)
                mapping.append((lentry['Qry'],lentry['QryStart'],lentry['QryEnd'],lentry['Hit'],lentry['SbjStart'],lentry['SbjEnd']))
                # b. Remove chr and contig from lists
                if lentry['Qry'] in chrom: chrom.remove(lentry['Qry'])
                if lentry['Hit'] in contigs: contigs.remove(lentry['Hit'])
            if chrom: self.printLog('#CHROM','%d reference chromosomes without primary contig hits: %s' % (len(chrom),string.join(chrom,', ')))
            else: self.printLog('#CHROM','No reference chromosomes without primary contig hits.')
            if contigs: self.printLog('#CHROM','%d assembly contigs without primary reference hits: %s' % (len(contigs),string.join(contigs,', ')))
            else: self.printLog('#CHROM','No assembly contigs without primary reference hits.')
            # Sort assembly list
            mapping.sort()
            # Cycle through chromosomes in order and output matching contigs to *.ordered.fas
            ordered = []; seqdict = assembly.seqNameDic()
            for chrom in refseq.names():
                for pair in mapping[0:]:
                    if pair[0] != chrom: continue
                    ordered.append(seqdict[pair[3]])
                    mapping.remove(pair)
            # Add (and log) any unmatched contigs to *.ordered.fas
            for seq in contigs: ordered.append(seqdict[seq])
            self.debug(ordered)
            assembly.saveSeq(ordered,seqfile='%s.ordered.fas' % self.baseFile())

            ### ~ [3] Generate coverage plotting data ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            ## ~ [3a] Coverage of Reference Chromosomes ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            chrdb = db.addEmptyTable('covplot.chrom',['Chrom','Pos','HitNum','ContigNum','Contigs','Class','ChromHit','ChromNum','RefChrom'],['Chrom','Pos'])
            chrdict = refseq.seqNameDic()
            selfdb = self.db('Self.local')  # This is the chromosome versus chromosome plot
            selfdb.dataFormat({'Length':'int','Identity':'int','QryStart':'int','QryEnd':'int','SbjStart':'int','SbjEnd':'int'})
            selfdb.dropField('Positives')
            selfdb.makeField('Identity/Length','Local')
            selfdb.dropEntries(['Identity<%f' % minid,'Length<%d' % minloclen],inverse=False,log=True,logtxt='Removing poor (self) local hits')
            for chrom in locdb.index('Qry'):    # Should be the same for both.
                chromlen = refseq.seqLen(chrdict[chrom])
                posdict = {chromlen:{}}    # Dictionary of all local alignment boundaries : {contig:[starts]}
                for pos in locdb.indexDataList('Qry',chrom,'QryStart') + selfdb.indexDataList('Qry',chrom,'QryStart'):
                    if pos not in posdict: posdict[pos] = {}
                    if (pos-1) not in posdict: posdict[pos-1] = {}
                for pos in locdb.indexDataList('Qry',chrom,'QryEnd') + selfdb.indexDataList('Qry',chrom,'QryEnd'):
                    if pos not in posdict: posdict[pos] = {}
                    if pos < chromlen and (pos+1) not in posdict: posdict[pos+1] = {}
                poslist = rje.sortKeys(posdict)
                for lentry in locdb.indexEntries('Qry',chrom) + selfdb.indexEntries('Qry',chrom):
                    hit = lentry['Hit']
                    for pos in poslist:
                        if pos < lentry['QryStart']: continue
                        if pos > lentry['QryEnd']: break    # Next entry
                        if hit not in posdict[pos]: posdict[pos][hit] = []
                        posdict[pos][hit].append(lentry['SbjStart'])
                for pos in poslist:
                    pentry = {'Chrom':chrom,'Pos':pos,
                              'ContigNum':0,'HitNum':0,'Class':'N','Contigs':[],
                              'ChromHit':0,'ChromNum':0,'RefChrom':[]}
                    for contig in posdict[pos]:
                        if contig in seqdict:   # Contig
                            pentry['ContigNum'] += 1
                            pentry['HitNum'] += len(posdict[pos][contig])
                            pentry['Contigs'].append(string.split(contig,'_')[0])
                        else:
                            pentry['ChromNum'] += 1
                            pentry['ChromHit'] += len(posdict[pos][contig])
                            pentry['RefChrom'].append(string.split(contig,'_')[0])
                    pentry['Contigs'].sort()
                    pentry['Contigs'] = string.join(pentry['Contigs'],';')
                    pentry['RefChrom'].sort()
                    pentry['RefChrom'] = string.join(pentry['RefChrom'],';')
                    # Class
                    if pentry['HitNum'] == 1: pentry['Class'] = 'U'
                    elif pentry['ContigNum'] == 1: pentry['Class'] = 'C'
                    elif pentry['ContigNum'] == pentry['HitNum'] == 2: pentry['Class'] = 'D'
                    elif pentry['ContigNum'] > 1: pentry['Class'] = 'M'
                    chrdb.addEntry(pentry)
            chrdb.saveToFile()
            ## ~ [3b] Coverage of Assembled Chromosomes ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            #!# Rationalise titles of these tables?
            # Make sure that SbjStart < SbjEnd. Store direction for 3c below.
            locdb.addField('Dirn',evalue='Fwd')
            for lentry in locdb.entries():
                if lentry['SbjStart'] > lentry['SbjEnd']:
                    (lentry['SbjStart'],lentry['SbjEnd']) = (lentry['SbjEnd'],lentry['SbjStart'])
                    lentry['Dirn'] = 'Rev'
            # This is now basically the same but swapping chromosomes and contigs
            chrdb = db.addEmptyTable('covplot.contig',['Chrom','Pos','HitNum','ContigNum','Contigs','Class','ChromHit','ChromNum','RefChrom'],['Chrom','Pos'])
            chrdict = refseq.seqNameDic()   # Chromosomes to sequences
            ctgdict = seqdict               # Contigs to sequences
            selfdb = aselfdb.getTable('local')  # Assembly versus self
            selfdb.dataFormat({'Length':'int','Identity':'int','QryStart':'int','QryEnd':'int','SbjStart':'int','SbjEnd':'int'})
            selfdb.dropField('Positives')
            selfdb.makeField('Identity/Length','Local')
            selfdb.dropEntries(['Identity<%f' % minid,'Length<%d' % minloclen],inverse=False,log=True,logtxt='Removing poor (self) local hits')
            for chrom in locdb.index('Hit'):    # Should be the same for both.
                posdict = {assembly.seqLen(ctgdict[chrom]):{}}    # Dictionary of all local alignment boundaries : {contig:[starts]}
                for pos in locdb.indexDataList('Hit',chrom,'SbjStart') + selfdb.indexDataList('Qry',chrom,'QryStart'):
                    if pos not in posdict: posdict[pos] = {}
                    if (pos-1) not in posdict: posdict[pos-1] = {}
                for pos in locdb.indexDataList('Hit',chrom,'SbjEnd') + selfdb.indexDataList('Qry',chrom,'QryEnd'):
                    if pos not in posdict: posdict[pos] = {}
                    if (pos+1) not in posdict: posdict[pos+1] = {}
                poslist = rje.sortKeys(posdict)
                for lentry in locdb.indexEntries('Hit',chrom):
                    hit = lentry['Qry']
                    for pos in poslist:
                        if pos < lentry['SbjStart']: continue
                        if pos > lentry['SbjEnd']: break    # Next entry
                        if hit not in posdict[pos]: posdict[pos][hit] = []
                        posdict[pos][hit].append(lentry['QryStart'])
                for lentry in selfdb.indexEntries('Qry',chrom):
                    hit = lentry['Hit']
                    for pos in poslist:
                        if pos < lentry['QryStart']: continue
                        if pos > lentry['QryEnd']: break    # Next entry
                        if hit not in posdict[pos]: posdict[pos][hit] = []
                        posdict[pos][hit].append(lentry['SbjStart'])
                for pos in poslist:
                    pentry = {'Chrom':chrom,'Pos':pos,
                              'ContigNum':0,'HitNum':0,'Class':'N','Contigs':[],
                              'ChromHit':0,'ChromNum':0,'RefChrom':[]}
                    for contig in posdict[pos]:
                        if contig in chrdict:   # Chromosome
                            pentry['ContigNum'] += 1
                            pentry['HitNum'] += len(posdict[pos][contig])
                            pentry['Contigs'].append(string.split(contig,'_')[0])
                        else:
                            pentry['ChromNum'] += 1
                            pentry['ChromHit'] += len(posdict[pos][contig])
                            pentry['RefChrom'].append(string.split(contig,'_')[0])
                    pentry['Contigs'].sort()
                    pentry['Contigs'] = string.join(pentry['Contigs'],';')
                    pentry['RefChrom'].sort()
                    pentry['RefChrom'] = string.join(pentry['RefChrom'],';')
                    # Class
                    if pentry['HitNum'] == 1: pentry['Class'] = 'U'
                    elif pentry['ContigNum'] == 1: pentry['Class'] = 'C'
                    elif pentry['ContigNum'] == pentry['HitNum'] == 2: pentry['Class'] = 'D'
                    elif pentry['ContigNum'] > 1: pentry['Class'] = 'M'
                    chrdb.addEntry(pentry)
            chrdb.saveToFile()
            ## ~ [3c] Directional coverage of Assembly Contigs ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            ctgdb = db.addEmptyTable('dirplot.contig',['Contig','Pos','FwdHit','FwdChrom','RevHit','RevChrom','Chroms','Class'],['Contig','Pos'])
            for chrom in locdb.index('Hit'):
                posdict = {'Fwd':{assembly.seqLen(seqdict[chrom]):{}},'Rev':{assembly.seqLen(seqdict[chrom]):{}}}    # Dictionary of all local alignment boundaries : {contig:[starts]}
                for lentry in locdb.indexEntries('Hit',chrom):
                    for dirn in ['Fwd','Rev']:
                        pos = lentry['SbjStart']
                        if pos not in posdict[dirn]: posdict[dirn][pos] = {}
                        if (pos-1) not in posdict[dirn]: posdict[dirn][pos-1] = {}
                        pos = lentry['SbjEnd']
                        if pos not in posdict[dirn]: posdict[dirn][pos] = {}
                        if (pos+1) not in posdict[dirn]: posdict[dirn][pos+1] = {}
                poslist = rje.sortUnique(rje.sortKeys(posdict['Fwd']) + rje.sortKeys(posdict['Rev']),num=True)
                for lentry in locdb.indexEntries('Hit',chrom):
                    dirn = lentry['Dirn']
                    hit = lentry['Qry']
                    for pos in poslist:
                        if pos < lentry['SbjStart']: continue
                        if pos > lentry['SbjEnd']: break    # Next entry
                        if hit not in posdict[dirn][pos]: posdict[dirn][pos][hit] = []
                        posdict[dirn][pos][hit].append(lentry['QryStart'])
                for pos in poslist:
                    pentry = {'Contig':chrom,'Pos':pos,'Class':'N','Chroms':[]}
                    for dirn in ['Fwd','Rev']:
                        pentry['%sHit' % dirn] = 0; pentry['%sChrom' % dirn] = 0
                        if pos in posdict[dirn]:
                            for contig in posdict[dirn][pos]:
                                pentry['%sHit' % dirn] += len(posdict[dirn][pos][contig])
                                pentry['%sChrom' % dirn] += 1
                                pchrom = string.split(contig,'_')[0]
                                if pchrom not in pentry['Chroms']: pentry['Chroms'].append(pchrom)
                    pentry['Chroms'].sort()
                    # Class
                    if (pentry['FwdHit']+pentry['RevHit']) == 1: pentry['Class'] = 'U'
                    elif len(pentry['Chroms']) == 1: pentry['Class'] = 'C'
                    elif len(pentry['Chroms']) > 1: pentry['Class'] = 'M'
                    pentry['Chroms'] = string.join(pentry['Chroms'],';')
                    ctgdb.addEntry(pentry)
            ctgdb.saveToFile()

            ### ~ [4] Generate detailed chromosome to contig mappings from local alignments ~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            if self.getBool('RGraphics'):
                self.printLog('#~~#','## ~~~~~ PAGSTAT R Graphics ~~~~~ ##')
                rcmd = '%s --no-restore --no-save --args "pagsat" "%s"' % (self.getStr('RPath'),self.baseFile())
                rcmd += ' "refbase=%s"' % rje.baseFile(self.getStr('RefGenome'))
                rcmd += ' "minloclen=%d"' % self.getInt('MinLocLen')
                rdir = '%slibraries/r/' % slimsuitepath
                rcmd += ' "rdir=%s" < "%srje.r" > "%s.r.tmp.txt"' % (rdir,rdir,self.baseFile())
                self.printLog('#RPNG',rcmd)
                problems = os.popen(rcmd).read()
                if problems:
                    for ptxt in problems: self.warnLog(ptxt)
                # Optional cleanup of *.r.tmp.txt ?
        except: self.errorLog('%s.assessment error' % self.prog())
#########################################################################################################################
    ### <5> ### PAGSAT Report Methods                                                                                   #
#########################################################################################################################
    def ftdb(self): ### Returns the Reference Features table, if given
        '''Returns the Reference Features table, if given.'''
        try:### ~ [0] Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            if self.obj['Features']: return self.obj['Features']
            db = self.db()
            ### ~ [1] Load Reference Feature Table (if refgenome given) ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            if self.getStrLC('RefGenome'):
                ftdb = db.addTable('%s.Feature.tdt' % rje.baseFile(self.getStr('RefGenome')),mainkeys=['locus','feature','position'],name='features')
                ftdb.dataFormat({'start':'int','end':'int'})
            else: self.printLog('#REFFT','Cannot load/report/assess features without refgenome=FILE.'); ftdb = None
            self.obj['Features'] = ftdb
            return self.obj['Features']
        except: self.errorLog('%s.ftdb error' % self.prog()); return None
#########################################################################################################################
    def report(self):   ### Generates HTML reports of PAGSAT assessment
        '''Generates HTML reports of PAGSAT assessment.'''
        try:### ~ [0] Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            basename = self.baseFile(strip_path=True)
            wanted = ['Summary.tdt',    # Summary delimited text file
                      'png',            # Summary tree of assembly vs reference chromosomes
                      'Plots/%s.summary.png' % basename] # Summary reference figure.
            for wext in wanted:
                wfile = '%s.%s' % (self.baseFile(),wext)
                if not os.path.exists(wfile):
                    self.printLog('#CHECK','%s: Missing! Will generate.' % wfile)
                    self.assessment(); break
                self.printLog('#CHECK','%s: Found.' % wfile)
            for wext in wanted:
                wfile = '%s.%s' % (self.baseFile(),wext)
                if not os.path.exists(wfile): raise IOError('Cannot find %s!' % wfile)
            self.warnLog('PAGSAT.Report() not yet implemented. Sorry!')
            # Include features overlapping:
            # (a) the missing regions
            # (b) repeated regions (where assembly > reference) in *.covplot.chrom.tdt

            '''
            head MBG8150.SP16481.hcq.sgd.srt.1000.covplot.chrom.tdt
            Chrom	Pos	HitNum	ContigNum	Contigs	Class	ChromHit	ChromNum	RefChrom
            chrIII_S288C__BK006937.2	0	0	0		N	0	0
            chrIII_S288C__BK006937.2	1	2	2	hcq1;hcq11	D	1	1	chrIII
            chrIII_S288C__BK006937.2	10	3	3	hcq1;hcq11;hcq6	M	1	1	chrIII
            chrIII_S288C__BK006937.2	11	4	4	hcq0;hcq1;hcq11;hcq6	M	1	1	chrIII
            chrIII_S288C__BK006937.2	11225	2	2	hcq16;hcq7	D	2	2	chrIII;chrXI
            chrIII_S288C__BK006937.2	11226	1	1	hcq16	U	1	1	chrIII
            chrIII_S288C__BK006937.2	114	6	6	hcq0;hcq1;hcq11;hcq4;hcq5;hcq6	M	2	2	chrIII;chrXIV
            chrIII_S288C__BK006937.2	1149	9	9	hcq0;hcq1;hcq11;hcq16;hcq2;hcq4;hcq5;hcq6;hcq7	M	2	2	chrIII;chrXIV
            chrIII_S288C__BK006937.2	115	7	7	hcq0;hcq1;hcq11;hcq4;hcq5;hcq6;hcq7	M	2	2	chrIII;chrXIV
            '''
        except: self.errorLog('%s.report error' % self.prog())
#########################################################################################################################
    ### <6> ### PAGSAT Comparison Methods                                                                               #
#########################################################################################################################
    def compare(self):  ### Generates summary of statistics across multiple PAGSAT runs.
        '''Generates summary of statistics across multiple PAGSAT runs.'''
        try:### ~ [0] Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            self.printLog('#~~#','## ~~~~~ PAGSTAT Compare mode (%d files) ~~~~~ ##' % len(self.list['Compare']))
            db = self.db()
            # This method essentially wants to read and combine the summary data from several runs, and then extract the
            # most useful information for assessing assessment quality, including:
            # - %coverage and %accuracy for assembly and reference.
            # - no. contigs
            # - optional gene/protein data if present
            ## ~ [0a] Load Reference Feature Table (if refgenome given) ~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            repeatft = ['rRNA','mobile','LTR','centromere','telomere']   # self.list['RepeatFT']
            repeatft.sort()
            if repeatft: ftdb = self.ftdb()
            else: ftdb = None
            if ftdb:
                ftdb.dropEntriesDirect('feature',repeatft,inverse=True)
                self.printLog('#RPTFT','%s repeat features to exclude in "Uniq" outputs.' % rje.iStr(ftdb.entryNum()))
                if not ftdb.entryNum(): ftdb = None
            else:
                if not self.getStrLC('RefGenome'): self.printLog('#RPTFT','Cannot filter repeat features without refgenome=FILE.')
                if not repeatft: self.printLog('#RPTFT','Cannot filter repeat features without repeatft=LIST.')
            loc2chr = {}                # Will be a locus -> chromosome dictionary
            fragcov = self.list['FragCov']   # = [50,90,95,99] List of coverage thresholds to count (local table)
            chromcov = self.list['ChromCov'] # = [95,98,99] No. of chromosomes covered by a single contig (GABLAM table)
            fragcov.sort(); chromcov.sort()

            ### ~ [1] Load Data ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            compfields = ['Assembly','N','%AssCov','%AssAcc','Multiplicity','Parsimony','%RefCov','%RefAcc','Missing','Errors','Extra','Duplicate','TreeLen']
            if ftdb: compfields += ['UniqCov','UniqCtg','UniqDup','RepeatFT']
            for chromx in chromcov: compfields.append('Chrom%d' % chromx)
            for fragx in fragcov:
                compfields.append('Frag%d' % fragx)
                if ftdb: compfields.append('UniqFrag%d' % fragx)
            compdb = db.addEmptyTable('compare',compfields,['Assembly'])   # Table of final comparison data
            if self.getBool('GeneSummary'): compdb.addFields(['%GeneCov','%GeneAcc'])#,'%GeneIntegrity'])
            if self.getBool('ProtSummary'): compdb.addFields(['%ProtCov','%ProtAcc'])#,'%ProtIntegrity'])
            for pfile in self.list['Compare']:
                #!# Can/should this whole process be moved into a function that can be run on a single dataset? #!#
                #!# Can then simply compile the datasets if found with the right headers.
                ## ~ [1a] Load and Process Summary Table ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
                pbase = rje.baseFile(pfile,strip_path=True)
                if pbase.endswith('.Summary'): pbase = string.join(string.split(pbase,'.')[:-1],'.')     # Strip Summary
                try: pdb = db.addTable(pfile,['Summary'],name=pbase,expect=True)
                except: self.errorLog('Cannot load PAGSAT Summary table "%s": check format' % pfile); continue
                pdb.dataFormat({'Length':'int','Coverage':'int','Identity':'int','Missing':'int','Errors':'int'})
                centry = {'Assembly':pbase}
                for entry in pdb.entries():
                    if entry['Summary'] == 'Reference':
                        centry['%RefCov'] = 100.0 * entry['Coverage'] / entry['Length']     # Coverage
                        centry['%RefAcc'] = 100.0 * entry['Identity'] / entry['Coverage']
                        centry['Missing'] = entry['Missing']
                        centry['Errors'] = entry['Errors']
                        centry['Duplicate'] = 0
                    if entry['Summary'] == 'Assembly':
                        centry['%AssCov'] = 100.0 * entry['Coverage'] / entry['Length']     # Validity
                        centry['%AssAcc'] = 100.0 * entry['Identity'] / entry['Coverage']
                        centry['Multiplicity'] = float(entry['Coverage']) / pdb.data('Reference')['Coverage']
                        centry['Parsimony'] = float(entry['Length']) / pdb.data('Reference')['Coverage']
                        centry['Extra'] = entry['Missing']
                        centry['N'] = entry['N']
                    if entry['Summary'] == 'Genes':
                        centry['%GeneCov'] = 100.0 * entry['Coverage'] / entry['Length']
                        centry['%GeneAcc'] = 100.0 * entry['Identity'] / entry['Coverage']
                    if entry['Summary'] == 'Proteins':
                        centry['%ProtCov'] = 100.0 * entry['Coverage'] / entry['Length']
                        centry['%ProtAcc'] = 100.0 * entry['Identity'] / entry['Coverage']
                    #i# The Reciprocal Gene searches do not seem to very useful as summary data.
                    #if entry['Summary'] == 'Genes.Reciprocal':
                    #    centry['%GeneIntegrity'] = 100.0 * entry['Identity'] / entry['Length']
                    #if entry['Summary'] == 'Proteins.Reciprocal':
                    #    centry['%ProtIntegrity'] = 100.0 * entry['Identity'] / entry['Length']
                centry = compdb.addEntry(centry)
                #self.debug(centry)
                #self.debug('%s' % compdb.data(pbase))
                ## ~ [1b] Load and process CovPlot Table ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
                #MBG8150.SP16481.hcq.sgd.srt.1000.covplot.chrom.tdt
                cfile = string.replace(pfile,'Summary','covplot.chrom')
                if not rje.exists(cfile): self.warnLog('Could not locate %s' % cfile); continue
                try: cdb = db.addTable(cfile,['Chrom','Pos'],name='covplot',expect=True)
                except: self.errorLog('Cannot load PAGSAT chromosome coverage table "%s": check format' % cfile); continue
                cdb.dataFormat({'Pos':'int','ContigNum':'int','ChromNum':'int'})
                # ['Chrom','Pos','HitNum','ContigNum','Contigs','Class','ChromHit','ChromNum','RefChrom']
                covdata = {}    # Dict of {chrom:{pos:excess}}
                for entry in cdb.entries():
                    if entry['Chrom'] not in covdata: covdata[entry['Chrom']] = {}
                    covdata[entry['Chrom']][entry['Pos']] = entry['ContigNum'] - entry['ChromNum']
                centry['Duplicate'] = 0
                for chrom in covdata:
                    cpos = rje.sortKeys(covdata[chrom])
                    (x,i) = (0,0)
                    while i < len(cpos):
                        cx = covdata[chrom][cpos[i]]    # Contig hits - chrom hits
                        if cx > 0: centry['Duplicate'] +=  cx * (cpos[i] - x)
                        x = cpos[i]
                        i += 1
                ## ~ [1c] Unique coverage and duplication ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
                if ftdb:        #!# NOTE: Unique stuff is not working!
                    centry['RepeatFT'] = string.join(repeatft,';')
                    # Note: locus=BK006937; Chrom=chrIII_S288C__BK006937.2
                    if not loc2chr:     # Only need to make once
                        for locus in ftdb.index('locus'):
                            for chrom in cdb.index('Chrom'):
                                if string.split(chrom,'__')[1].startswith(locus): loc2chr[locus] = chrom
                    # First, modify cdb to include R entries where Contig hits = Chrom hits = 0
                    for ft in ftdb.entries():
                        chrom = loc2chr[ft['locus']]
                        fmin = ()   # (pos,centry) closest to 5' end of feature (to be at Pos=start-1)
                        fmax = ()   # (pos,centry) closest to 3' end of feature (to be at Pos=end+1)
                        for chrentry in cdb.indexEntries('Chrom',chrom)[0:]:
                            if chrentry['Pos'] < (ft['start']-1):
                                if not fmin or chrentry['Pos'] > fmin[0]: fmin = (chrentry['Pos'],chrentry)
                                continue    # No overlap, so keep
                            if chrentry['Pos'] > (ft['end']+1):
                                if not fmax or chrentry['Pos'] < fmax[0]: fmax = (chrentry['Pos'],chrentry)
                                continue    # No overlap, so keep
                            if not fmin or chrentry['Pos'] < fmin[0]: fmin = (chrentry['Pos'],chrentry)
                            if not fmax or chrentry['Pos'] > fmax[0]: fmax = (chrentry['Pos'],chrentry)
                            cdb.dropEntry(chrentry)
                        chrentry = fmin[1]
                        cdb.addEntry(rje.combineDict({'Chrom':chrom,'Pos':ft['start']-1},chrentry,overwrite=False))
                        cdb.addEntry({'Chrom':chrom,'Pos':ft['start'],'ContigNum':0,'Class':'R','ChromNum':0})
                        cdb.addEntry({'Chrom':chrom,'Pos':ft['end'],'ContigNum':0,'Class':'R','ChromNum':0})
                        chrentry = fmax[1]
                        cdb.addEntry(rje.combineDict({'Chrom':chrom,'Pos':ft['end']+1},chrentry,overwrite=False))
                    # Then calculate UniqDup as before
                    covdata = {}    # Dict of {chrom:{pos:excess}}
                    uniqdata = {}   # Dict of {chrom:{pos:class}}
                    uniqlen = totlen = 0; uniqcov = uniqctg = 0
                    for entry in cdb.entries():
                        if entry['Chrom'] not in covdata: covdata[entry['Chrom']] = {}; uniqdata[entry['Chrom']] = {}
                        try: covdata[entry['Chrom']][entry['Pos']] = entry['ContigNum'] - entry['ChromNum']
                        except: self.debug(entry)
                        uniqdata[entry['Chrom']][entry['Pos']] = entry['Class']
                    centry['UniqDup'] = 0
                    for chrom in covdata:
                        cpos = rje.sortKeys(covdata[chrom])
                        totlen += cpos[-1] - 1
                        uniqlen += cpos[-1] - 1
                        (x,i) = (0,0)
                        while i < len(cpos):
                            if uniqdata[chrom][cpos[i]] == 'R': uniqlen -= cpos[i] - x
                            elif uniqdata[chrom][cpos[i]] != 'N': uniqcov += cpos[i] - x    # Was C/U but I think
                            if uniqdata[chrom][cpos[i]] in ['C','U']: uniqctg += cpos[i] - x    # Was C/U but I think
                            cx = covdata[chrom][cpos[i]]    # Contig hits - chrom hits
                            if cx > 0: centry['UniqDup'] +=  cx * (cpos[i] - x)
                            x = cpos[i]
                            i += 1
                    centry['UniqCov'] = 100.0 * uniqcov / uniqlen
                    centry['UniqCtg'] = 100.0 * uniqctg / uniqlen
                db.deleteTable(cdb)
                ## ~ [1d] Load an process Tree file ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
                tfile = string.replace(pfile,'Summary.tdt','nwk')
                tree = rje_tree.Tree(self.log,self.cmd_list+['autoload=F'])
                tree.loadTree(tfile,postprocess=False)
                centry['TreeLen'] = tree.treeLen()
                ## ~ [1e] FragX and ChrX ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
                #!# NOTE: This needs to be improved with respect to checking options etc. #!#
                lfile = '%s/%s.local.tdt' % (string.replace(pfile,'Summary.tdt','GABLAM'),pbase)
                if not rje.exists(lfile): self.warnLog('Could not locate %s' % lfile); continue
                try: locdb = db.addTable(lfile,['Qry','Hit','AlnNum'],name='local',expect=True)
                except: self.errorLog('Cannot load local hit table "%s": check format' % lfile); continue
                locdb.dataFormat({'Length':'int','Identity':'int','QryStart':'int','QryEnd':'int','SbjStart':'int','SbjEnd':'int'})
                for lentry in locdb.entries():
                    if lentry['SbjStart'] > lentry['SbjEnd']:
                        (lentry['SbjStart'],lentry['SbjEnd']) = (lentry['SbjEnd'],lentry['SbjStart'])
                # Use uniqlen and totlen calculated above to count number of local BLAST hits needed to exceed length thresholds
                #fragcov = [50,90,95,99]     # List of coverage thresholds to count (local table)
                for fragx in fragcov: centry['Frag%d' % fragx] = centry['UniqFrag%d' % fragx] = 0
                # Make lists of coverage (start, end), merging as required, sum up and compare to totlen
                # For uniqlen, start with a list of features before adding local hits
                covdict = {'Frag':{},'UniqFrag':{}}    # Dictionary of {chromosome:[(start,end)]
                covtot = {'Frag':{},'UniqFrag':{}}  # Dictionary of {Chromosome:total coverage}
                covlen = {'Frag':totlen,'UniqFrag':uniqlen}  # Dictionary of {Chromosome:total coverage}
                for qry in locdb.index('Qry'):
                    covdict['Frag'][qry] = []
                    covdict['UniqFrag'][qry] = []
                    covtot['Frag'][qry] = 0
                ucovdict = covdict['UniqFrag']
                for ft in ftdb.entries():
                    qry = loc2chr[ft['locus']]
                    ucovdict[qry].append((ft['start'],ft['end']))
                for qry in locdb.index('Qry'):
                    ucovdict[qry].sort()
                    x = 1
                    while x < len(ucovdict[qry]):
                        if ucovdict[qry][x][0] <= (ucovdict[qry][x-1][1] + 1):    # Merge
                            ucovdict[qry][x-1] = (ucovdict[qry][x-1][0],max(ucovdict[qry][x-1][1],ucovdict[qry][x][1]))
                            ucovdict[qry].pop(x)
                        else: x += 1
                    covtot['UniqFrag'][qry] = 0
                    for (i,j) in ucovdict[qry]: covtot['UniqFrag'][qry] += (j - i + 1)
                    #self.debug(ucovdict[qry])
                    #self.debug(covtot['UniqFrag'][qry])
                uniqlen = sum(covtot['UniqFrag'].values())
                covlen['UniqFrag'] = totlen - uniqlen
                # Add local hits in size order.
                hitx = 0    # Hit counter
                for lentry in locdb.sortedEntries('Identity',reverse=True):
                    hitx += 1
                    qry = lentry['Qry']
                    for c in ['Frag','UniqFrag']:
                        qfrag = covdict[c][qry]
                        qfrag.append((lentry['QryStart'],lentry['QryEnd']))
                        qfrag.sort()
                        x = 1
                        while x < len(qfrag):
                            if qfrag[x][0] <= (qfrag[x-1][1] + 1):    # Merge
                                qfrag[x-1] = (qfrag[x-1][0],max(qfrag[x-1][1],qfrag[x][1]))
                                qfrag.pop(x)
                            else: x += 1
                        covtot[c][qry] = 0
                        for (i,j) in qfrag: covtot[c][qry] += (j - i + 1)
                        # Assess coverage:
                        for fragx in fragcov:
                            if centry['%s%d' % (c,fragx)]: continue
                            if c == 'UniqFrag':
                                if 100.0 * (sum(covtot[c].values()) - uniqlen) / covlen[c] >= fragx: centry['%s%d' % (c,fragx)] = hitx
                            elif 100.0 * sum(covtot[c].values()) / covlen[c] >= fragx: centry['%s%d' % (c,fragx)] = hitx
                    if centry['Frag%d' % fragcov[-1]] and centry['UniqFrag%d' % fragcov[-1]]: break
                db.deleteTable(locdb)

                #chromcov = [50,95,98,99]    # No. of chromosomes covered by a single contig (GABLAM table)
                gfile = string.replace(lfile,'local','gablam')
                if not rje.exists(gfile): self.warnLog('Could not locate %s' % gfile); continue
                try: gdb = db.addTable(gfile,['Qry','Hit'],name='gablam',expect=True)
                except: self.errorLog('Cannot load GABLAM table "%s": check format' % gfile); continue
                gdb.dropEntriesDirect('Rank',['1'],inverse=True)
                gxfield = 'Qry_AlnID'   # Could also use Qry_AlnLen
                gdb.dataFormat({gxfield:'float'})
                for chromx in chromcov:
                    centry['Chrom%d' % chromx] = 0
                    for gentry in gdb.entries():
                        if gentry[gxfield] >= chromx: centry['Chrom%d' % chromx] += 1

                db.deleteTable(gdb)

                self.debug(centry)
            compdb.saveToFile()



            pagfiles = []
            pagbase = []    # List of basefiles for PAGSAT results

            # Load in summary table, add assembly name and then combine with others
            # Reshape wide and then reshape long again!

            #Summary	HitNum	Length	Coverage	Identity	Positives	Missing	Errors	Perfect	N
            #Assembly	1173	13235834	13233590	13232765	13232765	2244	825	28	120
            #Reference	1190	12157104	12124470	12123837	12123837	32634	633	0	17
            #Self	268	12157104	12157104	12157104	12157104	0	0	17	17


            datatypes = ['Genes','Genes.Reciprocal','Proteins','Proteins.Reciprocal','Reference','Self']


        except: self.errorLog('%s.compare error' % self.prog())
#########################################################################################################################
### End of SECTION II: PAGSAT Class                                                                                     #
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
    try: PAGSAT(mainlog,cmd_list).run()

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
