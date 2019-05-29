SLiMSuite and SeqSuite Documentation
====================================

© Richard J. Edwards 2013: <r.edwards@soton.ac.uk>.<br>
**Last Edit:** 22-AUG-13.

[TOC]

-------------------------------------------------------------------------------------------------------------
Introduction
============

Welcome to the new SLiMSuite and SeqSuite documentation. This particular document gives the general structure, features and options that should be common to the programs. This is the information formerly contained within the "PEAT Appendices" and then "RJE_Appendices" PDFs. Commandline options _etc._ can also be found in the documentation within the `rje.py` and `rje_obj.py` modules.

Throughout the documentation, options will be formatted: `parameter=setting [optional_parameter=setting]`. See the section on commandline-options for more details.

Getting Help
------------

Much of the information here is also contained in the documentation of the Python modules themselves. A full list of command-line parameters can be printed to screen using the `help` option, with short descriptions for each one:

    python program.py help
    python program.py -help
    python program.py -h

Details of command-line options specific to each program can also be found in the distributed `readme.txt` and `readme.html` files.

If stuck, or something is unclear, then please e-mail me (`seqsuite@gmail.com`) whatever question you have. If it is the results of an error message, then please send me that and the log file too.

-------------------------------------------------------------------------------------------------------------
Fundamentals
============

Availability, Installation and Setup
------------------------------------ 

SLiMSuite and Seqsuite are currently available from <http://bioware.soton.ac.uk> as three packages: 

1. **SLiMSuite** contains software for Short Linear Motif (SLiM) analysis.
2. **SeqSuite** contains all of the SLiMSuite programs plus some additional sequence analysis programs.
3. **RJESuite** contains SLiMSuite, SeqSuite and a bunch of other miscellaneous utilities and bits and bobs.
 
In future, it is envisaged that a single Git repository will contain all the relevant code and documentation.

All three packages have the same basic installation, directory structure and setup requirements. For basic functionality, no other setup should be necessary beyond downloading and unzipping the package in the desired directory if Python is installed on your system. Some programs will need to use external components or accessory applications, which may need additional installation.

If you do not have Python, you can download it free from www.python.org at <http://www.python.org/download/>. The modules are written in Python 2.x and most have been tested with 2.7. The Python website has good information about how to download and install Python but if you have any problems, please get in touch and I will help if I can.

All the required files should have been provided in the download zip file. The Python Modules are open source and may be changed if desired, although please give me credit for any useful bits you pillage. I cannot accept any responsibility if you make changes and the program stops working, however! If you want some help understanding the way the modules and classes are set up so you can edit them, just contact me.

### Directory Structure

Once unzipped, the download will unpack a top level `seqsuite/`, `slimsuite/` or `rjesuite/` directory with the following subdirectories:

`data/` contains example data for testing programs. (Currently under development.)

`docs/` contains documentation.

`extras/` contains accessory programs that are not part of the main program suite.

`legacy/` contains superseded programs that are no longer supported. (Currently under development.)

`libraries/` contains all the python libraries used by the main tools (and extras), some of which have standalone functionality.

`settings/` contains INI files set default options.

`tools/` contains the main program suite.

>**NOTE:** It is recommended that analyses are performed outside these directories for ease of reinstallation.

### Third party software

Many of the tools make use of third party software. Where possible, instructions will be provided for obtaining these programs but a quick Google is usually sufficient - wherever possible, third party software is free for academic use and (ideally) open source.

When third party software is used, SeqSuite will also need to the path to the program, or suite of programs. This will be covered more in the **Command-line Options** section but **BLAST** and **clustalw** deserve a special mention as examples because many of the programs use these as default programs for certain functions.

**BLAST** is actually a suite of programs and the path containing these executables should be provided using `blastpath=PATH/', _e.g._:

	blastpath=/usr/ncbi/bin/

For BLAST, do _not_ give the full path to the program (*e.g.* `blastpath=/usr/ncbi/bin/blastp`). BLAST cannot be replaced easily by other programs. BLAST has now largely been superseded by BLAST+, which needs its own path parameter:

	blast+path=PATH

Some programs are still restricted to BLAST at the moment and other tools can be made to use the BLAST with the `oldblast=T` switch.

**Clustalw** is a useful standalone program that is used as a default for alignments and trees in the absence of newer (better) programs. For this, and other single executables, the full path to the program is given:

	clustalw=/usr/bioware/clustalw1.83/clustalw

In these situations, a different program with the same input and output can be substituted.

>**NOTE:** Remember to set the relevant paths in an appropriate `*.ini` file in `settings/`. Where possible, error messages will identify issues with third party software but due to a lack of testing on a diversity of systems, this is not always possible. If a program crashes, please check the `*.log` file for signs that there may be a problem with the installation and/or path given for third party programs, such as BLAST.  

### Upgrading

At present, each upgrade is distributed as a separate package. You can check the current version by the date in the name of the distribution file (in [ISO 8601](http://xkcd.com/1179/) standard, `YYYY-MM-DD` format). Plans are afoot to switch to a Git repository, which will make upgrades easier.


Command-line Options
--------------------
The behaviour of all of the programs is subject to modification via the setting of command-line options. Some of these are generic and apply to most/all SLiMSuite programs - see the `rje.py` documentation for these, or the section below - whereas others are program specific.

### Setting commandline options
Commandline options have two parts: the _argument_ and the _value_. These can be fed to programs in one of two formats:

	argument=value
	-argument value

These two lines have equivalent functions. The two styles can be mixed within a program call, _e.g._

	python program.py arg1=val1 -arg2 val2

Options can also be supplied within `*.ini` files (see below).

### Option Types
There are essentially three types of command-line option:

1. Those that require a value (numerical or text), `option=X`. Those that require a filename as the value will be witten: `option=FILE`. Those that require a directory path as the value will be witten: `option=PATH`. Those that lead to an accessory application (rather than just its path) may also be listed as `option=COMMAND`. Paths and filenames should always use forward slash (`/`) separators, whatever the operating system.
2. True/False (On/Off) options, `option=T/F`. For these options:
	- `option=F` and `option=False` are the same and turn the option off.
	- `option` (or `-option`), `option=T` and `option=True` are the same and turn the option on.
3. List options. These are like the value options but have multiple values, separated by commas: `option=X,Y`. Where `..` is used, the number elements is optional, e.g. `option=X,Y,..,Z` could take `option=X` or `option=A,B,C,D`. Where `option=LIST` is used, the number of elements is optional and `LIST` could actually be the name of a file containing the list of elements.

### Long option values, whitespace and special characters
Some characters, such as whitespace, commas, pipes (“|”) and ampersands, will be interpreted by UNIX in particular ways from the commandline. If you have such characters within the option value, then either place the settings in an INI file (see below) or enclose the option value in quotes. If the value contains whitespace, double quotes will be needed even within an INI file, as whitespace is used to delimit commandline options, _e.g._

	python program.py option="Two words" limits="2,3"

NB. For PATH variables, directories should be separated by a forward slash (`/`). If paths contain spaces, they **must** be enclosed in double quotes: 

	path="example path".

It is recommended that paths do not contain spaces as function cannot be guaranteed if they do.

### INI Files
As well as feeding commands in on the command-line, any options listed can also be save in a plain text file and called using the option `ini=FILE`. The precedence of loading default run settings from `ini` files is slightly complex but (hopefully) makes sense once it is clear that there is two kinds of precedence being invoked:

1. For each **`ini` file** there is a directory precedence determining where to look for that file. Once the file is found, commands from that file will be read in and the program will *stop looking for other versions of the file*. Each `ini` file is looked for:
	- in the current directory from which the run command is being executed
	- the directory containing the program being run. (Under usual circumstances, it is not recommended to put `ini` files in these directories, using instead:
	- the `settings/` directory of the distribution. This is the recommended location for default `ini` files and universal default values for all runs should be put here.
2. For each `ini` file that _is_ read in, each **command** has a setting precedence as described below, such that later values will over-rule earlier values for the same argument. Default `ini` files (*if present*) are read in the following order:
	- Global defaults are read from a `defaults.ini` file. (This is recommended.)
	- System defaults are read from an `rje.ini` file. (This file is not recommended and is largely for development reasons.)
	- Program defaults are read from the file named after the program (*e.g.* `haqesac.ini` for HAQESAC). (This will be the same root filename as the default `*.log` file if you are not sure.)

For example, if you are running `haqesac.py` in a directory containing `haqesac.ini`, the full list of commandline arguments will be any in `PATH/settings/defaults.ini` (if it exists) plus any in `PATH/settings/rje.ini` (if it exists) plus the contents of `./haqesac.ini` plus the options given on the commandline. If, on the other hand, there is no `./haqesac.ini` file, options will instead be read from `PATH/settings/haqesac.ini` (if it exists). (The `PATH/` is determined using the path given to the `haqesac.py`.) If any of these files have been placed in `tools/` instead (*not* recommended), these will be used in place of those from `settings/`.   

It is recommended that a `defaults.ini` file is made and placed in the `settings/` directory. This file should contain the paths to the External Programs used by RJE programs:

	blastpath=PATH
	blast+path=PATH
	fastapath=PATH
	clustalw=COMMAND
	muscle=COMMAND

Note that the first three are just paths to the programs, while for ClustalW and MUSCLE the actual program commands themselves must be included. This is to make it easier to replace these programs with alternatives. <!--[Help section link to be added.]-->

If running in windows, it is also advisable to add the `win32=T` command to the `defaults.ini` file.

#### INI File formatting
INI files are simple plain text files. Several commands can be put on a single line, although it is generally clearer to stick to one command per line. Any text on a line following a hash (`#`) will be treated as a comment and ignored unless it is part of an option value in double quotes. This allows INI files to be documented.

###  Option Precedence
Later options will supersede earlier ones if they are mutually exclusive. Options from an INI file will be inserted into the list at the point the `ini=FILE` command is called. (Default `*.ini` files are read in the order listed above, _i.e._ options from the `defaults.ini` file are read first, followed by the `program.ini` file.) This means that ini file options can be over-ruled, e.g. `program.py ini=eg.ini i=1` will supersede any interactivity setting in `eg.ini` with `i=1`, whereas `program.py i=1 ini=eg.ini` will use any interactivity setting in `eg.ini` and over-rule `i=1`.

### Interactivity and Verbosity settings
By default, the programs are generally setup to run through to completion without any user-interaction if given all the options it needs. For more interaction with the program as it runs, use the argument `i=1`.

	python xxx.py commandlist i=1

Both the level of interactivity and the amount printed to screen can be altered, using the interactivity `i=X` and verbosity `v=X` command-line options, respectively, where `X` is the level from none (-1) to lots (2+). Although in theory `i=-1` and `v=-1` will ask for nothing and show nothing, there is a chance that some print statements will have escaped in these early versions of the program. There is also the possibility that accessory programs may print things to the screen beyond the control of the calling program. Please report any that you spot!

Please report any irritations and suggestions for changes to what is printed at different verbosity levels.

###  General Command-line Options
Along with the some of the options listed above, there are a number of core options that are used in many or all of the SLiMSuite programs. Defaults are given in square brackets. 

> **NOTE:** Default settings might vary between programs. To set global defaults, it is recommended to put these options in the `defaults.ini` file.

#### Help and Program Logs
	help			: Prints help documentation to screen.
	v=X				: Sets screen verbosity (-1 for silent) [0]
	i=X				: Sets interactivity (-1 for full auto) [0]
	silent=T/F		: If set to True will not write to screen or log. [False]
	log=FILE		: Redirect log to FILE [program.log]
	newlog=T/F		: Create new log file. [False]
	errorlog=FILE	: If given, will write errors to an additional error file. [None]

#### General Input/Output Options
	outfile=FILE	: This will set the 'root' filename for (non-log) output files in most programs (FILE.*) [None]
	basefile=FILE	: Equivalent of log=FILE outfile=FILE. [None]
	force=T/F		: Force to regenerate data rather than keep old results. [False]
	append=T/F		: Append to results files rather than overwrite. [False]
	backups=T/F		: If True, option given to backup certain files if append=F. [True]
	delimit=X		: Sets standard delimiter for results output files. [varies]
	mysql=T/F		: “MySQL output” with lowercase headers that lack spacers. (Not all programs) [False]

#### System settings
	win32=T/F		: Run in Win32 Mode for Windows operation. [False]
	memsaver=T/F	: Run in “Memory Saver” mode. Varies with program. [False]
	runpath=PATH	: Run program as if in given path (log files and some programs only) [PATH called from]
	rpath=COMMAND	: Path to installation of R. ['R']
	maxbin=X		: Maximum number of trials for using binomial (else use Poisson) [∞]

#### Forking Options
	forks=X			: Number of forks. (Some programs only.) [0]
	killforks=X		: Number of seconds of inactivity before killing forks. [3600]
	noforks=T/F		: Over-ride and cancel forking if True. [False]

This information is also available by printing the `__doc__` attribute of the `rje.py` module at a Python prompt (`print rje.__doc__`), or using the help option: `python rje.py help`. Please contact me if you want any further details of a specific option and/or advice as to when (not) to use it.



External Components of SeqSuite
-------------------------------
In addition to the python modules included in the [main downloads](http://seqsuite.blogspot.com/2013/07/availability-installation-and-setup.html), some of the programs make use of the additional published programs. Wherever possible, these are freely available for downloading and installing. It is recommended that the user downloads and installs these programs according to the instructions given on the appropriate website. 

### Common programs 
Some of the more common programs are listed below. The websites and instructions listed are subject to change, so it is advisable to Google for updated information if in doubt.   

**ALIGN:** This is part of the Fasta package (Pearson, 1994; Pearson, 2000) and can be downloaded from the [University of Virginia](http://fasta.bioch.virginia.edu/). Make sure that align is part of the download. For some reason it seems to have been dropped from later packages. You may need to install an earlier package first (e.g. 2.1) and then a later package. _ALIGN is **not** a core component of any SeqSuite program and need not be installed._

**BLAST(+):** BLAST (Altschul, et al., 1990) and BLAST+ are freely available for [download from NCBI](http://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=Download). BLAST has now largely been superseded by BLAST+ but some programs are still restricted to BLAST at the moment. Other tools can be made to use BLAST using `oldblast=T`.

**CLUSTALW:** ClustalW (Higgins and Sharp, 1988; Thompson, et al., 1994) is an old stalwart for bioinformatics and is freely available from EMBL: <ftp://ftp-igbmc.u-strasbg.fr/pub/ClustalW/>. Note that CLUSTALW is used as a backup for ClustalO (below) and to draw trees. See *Replacing Components with Other Programs* (below) for details of how to incorporate other tree-drawing packages.

**CLUSTAL Omega:** CLUSTALO is a newer multiple alignment program from the Clustal team, available from [clustal.org](http://www.clustal.org/omega/). (See below for more multiple alignment options.)

> "The last alignment program you'll ever need."

**R:** The statistical programming language, R, is used for PNG visualisation by some SeqSuite programs. R is freely available from: <http://cran.r-project.org/>. Note that some installations of R can require a bit of tweaking of the R scripts provided (in `libraries/r/`). Please email `seqsuite@gmail.com` if you require some help with this and/or have problems with the R-coded PNG visualisations.

It is recommended that paths to these programs are placed into an INI file (see [Command-line Options](http://seqsuite.blogspot.co.uk/2013/08/command-line-options.html)). These can usually be replaced with different programs if desired (*Replacing Components with Other Programs*).

### Replacing Components with Other Programs

The most important functions performed by the external programs alignment and tree-drawing. This section lists some ways to incorporate alternative programs for these functions into RJE programs. I am always interested to add more functionality, so if there is a program you would like to use instead of those listed, then please contact me and I may be able to add them in a more controlled fashion than below.

#### Alignment programs
By default, Clustal Omega is used for alignments as I have found this to be both fast and accurate. There can be problems with memory allocation for larger datasets and so and ClustalW (Higgins and Sharp, 1988; Thompson, et al., 1994) is used for large datasets above a certain total number of residues (as determined by the `cwcut=X` parameter). Either of these programs can be replaced, however, by another program that uses the same command-line format call the programs.

For ClustalW, the system call is:

	clustalw INFILE

where INFILE is in fasta format (`*.fas`) and the output file (`*.aln`) is in ClustalW align format. The path to ClustalW can be changed to redirect to another program using the `clustalw=COMMAND` option. (This maybe written as `clustalw=PATH` in places but the full path including the clustalw program should be given.)

The following alignment program options can currently be used with SeqSuite programs:

    clustalw=COMMAND : Path to CLUSTALW program ['clustalw']
    clustalo=COMMAND : Path to CLUSTAL Omega program ['clustalo']
    mafft=COMMAND    : Path to MAFFT alignment program ['mafft']
    muscle=COMMAND   : Path to MUSCLE ['muscle']            
    fsa=COMMAND      : Path to FSA alignment program ['fsa']            
    pagan=COMMAND    : Path to PAGAN alignment program ['pagan']            
    alnprog=X        : Choice of alignment program to use (clustalw/clustalo/muscle/mafft/fsa/pagan) [clustalo]

Any of these could be replaced with another script or program with the same input/output. For example, `muscle=PATH` could be used to redirect to any program using the system: `program -in INFILE -out OUTFILE`, where INFILE and OUTFILE are both fasta format. (Remember to set `alnprog=muscle`.)


#### Tree-drawing programs
The default for SeqSuite programs is to use the Neighbour-joining method implemented in ClustalW for drawing trees. Although this is not the most accurate phylogeny construction algorithm around, it is fast and efficient and reasonable for trees of closely-related sequences with high bootstrap support,
such as those HAQESAC was designed to build and work with. 

Again, this program can be replaced with another using the `maketree=PATH` option. The system call used is:

	clustalw -infile=INFILE -bootstrap=X -seed=X [-kimura]

for UNIX, or

	clustalw INFILE -bootstrap=X -seed=X [-kimura]

for Windows, where `INFILE` is in fasta format (`*.fas`) and the output file (`*.phb`) is in bootstrapped Phylip format (I think).

It should work to have a program output a Newick Standard Format tree as `*.nsf` but I have not tested that.
Phylip tree-drawing is also implemented. See `rje_tree` module documentation for details. Other phylogenetics programs can be added on request - anything able to generate Phylip or Newick format trees should be easy to add.

#### Wrapper scripts
If the chosen program does not accept the same input/output commands/formats then a wrapper script should be written. It is suggested to use Perl or Python for this. Although I cannot promise help in every suggestion, you are welcome to e-mail me for help with this and I will see what I can do.

#### Incorporating Other Programs into the Python Code
If you are feeling brave, you can actually edit the Python modules themselves. The key methods for this are `rje_seq.muscleAln()`, `rje_seq.clustalAln()` and `rje_tree.makeTree()`. Obviously, I cannot promise to give technical support for any changes that are made but, if you know what you are doing, you should be OK and I will help where I can.

### References
_This reference list needs completing but references for the older software listed include:_

* Altschul SF, Gish W, Miller W, Myers EW and Lipman DJ (1990). Basic local alignment search tool. J Mol Biol, 215: 403-410.
* Edgar RC (2004). MUSCLE: a multiple sequence alignment method with reduced time and space complexity. BMC Bioinformatics, 5: 113.
* Higgins DG and Sharp PM (1988). CLUSTAL: a package for performing multiple sequence alignment on a microcomputer. Gene, 73: 237-244.
* Pearson WR (1994). Using the FASTA program to search protein and DNA sequence databases. Methods Mol Biol, 24: 307-331.
* Pearson WR (2000). Flexible sequence similarity searching with the FASTA3 program package. Methods Mol Biol, 132: 185-219.
* Thompson JD, Higgins DG and Gibson TJ (1994). CLUSTAL W: improving the sensitivity of progressive multiple sequence alignment through sequence weighting, position-specific gap penalties and weight matrix choice. Nucleic Acids Res, 22: 4673-4680.


Log Files
---------

Every program generates a log file when it is run. By default, this file will be named after the calling program (_e.g._ `gasp.py` will produce a log called `gasp.log`) but this can be changed with the `log=FILE` option. The `basefile=X` option will also set the base name of the log file, as well as the main results files (for most programs). Logs will be appended unless the `newlog` (or `newlog=T`) option is used.

The log file records information that may help subsequent interpretation of results or identify problems. Each line is tab delimited in the form:

	#XXX	HH:MM:SS	Log Message.
	
Where `#XXX` is an identifier that can be used to parse out specific types of information, `HH:MM:SS` is the runtime in hours, minutes and seconds, and `Log Message` will be something (hopefully) informative.

All log files start with the same few lines: 

	#~~#	#~~#	#~~#
	#LOG	00:00:00	Activity Log for PROGRAM X.X: DATE TIME YEAR
	#DIR	00:00:00	Run from directory: RUNPATH
	#ARG	00:00:00	Commandline arguments: ARGLIST
	#CMD	00:00:00	Full Command List: [FULL ARGLIST]

This should contain all the information required to repeat the analysis:

* `PROGRAM X.X: DATE TIME YEAR` will have the program name, version number and the date/time of the run.
* `RUNPATH` is the directory from which the program was run.
* `ARGLIST` is the list of command-line arguments given to the program.
* `FULL ARGLIST` is the full list of command-line arguments including any arguments read in from ini files.

The last line can help identify the source of any unexpected behaviour due to default settings _etc._ 

(The `#~~#   #~~#   #~~#` line is simply to act as a separator if appending an existing log file.)

If the program runs to completion successfully, it will end with another `#LOG` line:

	#LOG	HH:MM:SS	PROGRAM V:X.X End: DATE TIME YEAR

If this line is not present then something went wrong during the run (see Error Messages, below - or it is still in progress. Other information is also recorded along with the runtime (`HH:MM:SS` since the program started). For help interpreting log files, please check the relevant software manual or contact me if the information is missing. (Hopefully, the log content is mostly self-explanatory but I shall add any explanations I have to send people to the relevant manual’s appendix.)

### Error Messages

One of the most important aspects of the log file is to register any error messages. These are marked by an `#ERR` line header. Hopefully, there will not be any but if there was a problem with the run then these lines should contain the details. To catch these lines separately, `errorlog=FILE` will output error messages to an _additional_ file.


Troubleshooting
--------------- 
If things are not behaving as expected, first check the log file for error messages (lines that begin `#ERR`. With any luck, this will indicate the source of the problem - usually a missing file or incorrect path setting. If you are still stuck, please email the log file to `seqsuite@gmail.com` along with a short description of what you were trying to do. 

There is currently no FAQ as such but here is a list of things that I think _may_ cause problems to the unwary:

* Giving file names with spaces without enclosing in double quotes “”. (Only the first word will be taken as the filename.) It is not recommended to have spaces in filenames as some programs (and accessory programs) may go wrong if you do.
* Including spaces in paths to programs _etc._ without double quotes “”. Likewise, a lack of spaces altogether is favourable.
* Incorrect formatting of input files. Check instructions in relevant manual. If things are still not working, check that the line breaks are \n and not \r or some other odd format.
* I’m not sure when but there is a possibility of problems if running in Windows without the `win32=T` option.
* Using out-of-date modules. Sometimes changes to a program will actually be made in one of the modules they import: if upgrading, upgrade all modules and not just the program being called.
* Forgetting to set paths to external applications, such as ClustalO and BLAST+.
* Using bespoke sequence naming conventions that look superficially similar to but actually differ from standard databases _etc._ If in doubt, stick to a single unique identifier for each sequence without any special characters (`|` is particularly troublesome). For maximum functionality, name your sequences `gene_SPECIES__AccNum`.

### Bugs!
Unfortunately, due to limited resources, the amount of program testing that can be performed is limited. This means that, despite best intentions, upgrades can occasionally introduce bugs that are not caught prior to a new distribution being compiled. Please report any unclear error messages or unusual activity - such things can normally be fixed quite quickly. 

---
	<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< EDIT >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>

---

Abbreviations and Glossary
-------------------------- 
> Replace this with an rje_glossary glossary
 
The following terms and abbreviations are used commonly used in the SLiMSuite and SeqSuite documentation:

* GO. Gene Ontology. (See www.geneontology.org.)
* PPI. Protein-protein interaction.



---



Testing
-------
The following programs and tasks should be routinely tested:

* APHID: No testing.
* BADASP: Simple protein family. (Maybe from HAQESAC)
* BUDAPEST: No testing. Add sample data?
* CompariMotif: SF results versus ELM?
* FIESTA: Simple EST annotation.
* GABLAM: Simple all v all self (use SF input)
* GASP: Simple protein family. (Same as BADASP/HAQESAC?)
* GFESSA: No testing.
* GOPHER: Generate alignments for SLiMFinder test input _versus_ reference proteomes.
* HAPPI: No testing.
* HAQESAC: Simple family analysis. (Use for BADASP)
* MultiHAQ: Run on SLiMFinder input.
* PeptCluster: Example set of peptides - SF output? ELM instances?
* PICSI: No testing.
* PINGU: No testing.
* PRESTO: No testing.
* QSLiMFinder: SLiMFinder test plus query.
* SeqMapper: No testing.
* SLiMBench: Generation of full SLiMBench datasets. Example benchmarking?
* SLiMFinder: Example ELM dataset.
* SLiMMaker: Example set of peptides - SF output? ELM instances?
* SLiMProb: Search ELM against ELM dataset.
* SLiMSuite: No testing.
* UniFake: No testing. (Yet!)

There should also be a log of more detailed test runs for each program, checking the options. Make a directory for each program within `testing/` and a `*.bat` file for testing the main functions. Tests should include external applications if possible. 






        


