SLiMMutant
==========

SLiMMutant is a Short Linear Motif Mutation Analysis Tool, designed to identify and assess mutations that create and/or destroy SLiMs. There are three main run modes:

- Mode 1. Generating mutant datasets for analysis [`generate=T`]

The main input is: (1) a file of protein sequence mutations [`mutfile=FILE`] in a delimited text format with aa substitution [`mutfield=X`] and protein accession number [`protfield=X`] data; (2) a corresponding sequence file [`seqin=FILE`]; (3) a file of SLiMs to analyse [`motifs=FILE`]. This will process the data and generate two sequence files: `*.wildtype.fas` and `*.mutant.fas`. These files will be named after the input `mutfile` unless `basefile=X` is used.

- Mode 2. Run SLiMProb on datasets [`slimprob=T`]

This will run SLiMProb on the two datasets, once per `*.ini` file given by `slimini=LIST`. These runs should have distinct `runid=X` settings. If no `*.ini` files are given, as single run will be made using commandline settings.

- Mode 3. Compile results of SLiMProb runs. [`analyse=T`]

This will compare the `*.wildtype.fas` and `*.mutant.fas` results from the `*.occ.csv` file produced by SLiMProb. All mutations analysed will be identified from `*.mutant.fas`. SLiM occurrences are then matched up between wildtype and mutant versions of the same sequence. If none of the mutations have effected the SLiM prediction, then the wildtype and all mutant sequences will return the motif. If, on the other hand, mutations have created/destroyed motifs, occurrences will be missing from the wildtype and/or 1+ mutant sequences. All unaffected SLiM instances are first removed and altered SLiM instances  output to `*.MutOcc.csv`. Differences between mutants and wildtypes are calculated for each `RunID`-`Motif` combination and summary results output to `*.Mut_vs_WT.csv`. If `motlist=LIST` is given, analysis is restricted to a subset of motifs.

Unless `basefile=FILE` is given, output files will be named after `mutfile=FILE` but output into the current run directory.

```
    ### ~ Sequence Generation Methods ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    generate=T/F	: Whether to run sequence generation pipeline [False]
    mutfile=FILE	: Delimited text file with sequence mutation info []
    mutfield=X		: Field in mutfile corresponding to AA subsitution data ['AAChange']
    protfield=X		: Field in mutfile correspoding to protein accession number ['UniProt']
    seqin=FILE		: Input file with protein sequences []
    mutflanks=X		: Generate for casemask=Upper of X aa flanking mutation (None if < 1) [0]

    ### ~ SLiMProb Run Methods ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    slimprob=T/F	: Whether to run SLiMProb on *.wildtype.fas and *.mutant.fas (*=basefile) [False]
    motifs=FILE		: Input file of SLiMs []
    slimini=LIST	: Lists of INI file with settings for SLiMProb run. Should include runid=X. []

    ### ~ SLiMProb Results Analysis ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    analyse=T/F		: Whether to analyse the results of a SLiMProb run [False]
    resfile=FILE   	: Main SLiMProb results table (*.csv and *.occ.csv) [slimprob.csv]
    motlist=LIST	: List of input SLiMs to restrict analysis to []
    runid=X			: Limit analysis to SLiMProb RunID (blank = analyse all) []
    resdir=PATH   	: Location of additional SLiMProb output files [SLiMProb/]
    buildpath=PATH 	: Alternative path to look for existing intermediate files (e.g. *.upc) [SLiMProb/]

```

Output File Naming
------------------
Unless `basefile=FILE` is given, output files will be named after `mutfile=FILE` but output into the current run directory.

Generate
--------
> `generate=T mutfile=FILE seqin=FILE`

The `generate` mode loads in the mutant table (`mutfile=FILE`) into a database table `Mutations` using `protfield=X` [default="UniProt"] and `mutfield=X` [default="AAChange"] as keys to determine unique entries. Protein sequences are loaded from `seqin=FILE` and used to construct a sequence dictionary linking protein names to sequences. The sequence names or accession numbers in `seqin` must therefore match those in `protfield`. All other input fields will be ignored. (**Note:** `rje_xref.py` can be used to map between identifiers.)

Each mutation entry is read in turn and the single amino acid substitutions identified. Each mutation is assigned a status based on the mutation type and whether the sequence could be found:

* **NoMatch.** Mutation is not a protein-coding base substitution. (**Note:** indels are currently not supported.)
* **Nonsense.** Mutation is a nonsense mutation causing a truncation. (**Note:** nonsense mutations are currently not supported.)
* **NoSeq.** No matching sequence for the `protfield` entry was found in `seqin`. (**Note:** currently no matching of secondary accessions etc.)
* **OK.** Nonsynonymous substitution with matching sequence entry.
* **Synonymous.** Synonymous substitution.
* **WrongSeq.** `seqin` has a matching sequence identifier but the replaced aa is different: possible splice isoform.

The **OK** subset are used for further analysis and form the basis of `*.wildtype.fas` and `*.mutant.fas`. Each protein sequence is output once to `*.wildtype.fas` and each _mutation_ has a sequence output to `*.mutant.fas`. In the case of the latter, the sequence has the mutation (in the form `.XPOSY`) append to the sequence name and the substitution made within the output sequence.

If `mutflanks=X` is used then _all_ sequences for a given protein (wildtype and mutants) are output in lower case with only the sites of the mutations +/- x amino acids in upper case. Note that the same protein regions are in upper case for all sequences of the same protein. (_i.e._ each mutant sequence will also have the other mutation sites in upper case, even though they will be wildtype at these locations. This is to make the numbers match for analysis (below)).

SLiMProb
--------
> `slimprob=T slimini=LIST motifs=FILE`

`SLiMProb` is called and used to identify all sites of the given SLiMs (`motifs=FILE`) in `*.wildtype.fas` and `*.mutant.fas`. If `mutflanks=X` is used then lower case masking is invoked. A number of different runs are possible by giving each a unique `*.ini` file and passing them to `SLiMMutant` using `slimini=LIST`. Each run should have a unique `RunID` to make sure that results are processed correctly. If no `*.ini` files are given then a single `SLiMProb` run will be performed using commandline arguments and a default `RunID` of `SLiMMutant` unless `runid=X` is invoked.

By default: `efilter=F maxsize=0 walltime=0 extras=0`. (These can be over-ruled with commandline options.) If no `resfile=FILE` is given, results will be output to `*.slimmutant.csv` and `*.slimmutant.occ.csv`. These form the input for the `analyse` mode.

Analyse
-------
> `analyse=T resfile=FILE` (will use defaults from `SLiMProb` run if no `resfile` given.)

This will compare the `*.wildtype.fas` and `*.mutant.fas` results from the `*.occ.csv` file produced by SLiMProb. All mutations analysed will be identified from `*.mutant.fas`. SLiM occurrences are then matched up between wildtype and mutant versions of the same sequence. If none of the mutations have effected the SLiM prediction, then the wildtype and all mutant sequences will return the motif. If, on the other hand, mutations have created/destroyed motifs, occurrences will be missing from the wildtype and/or 1+ mutant sequences. All unaffected SLiM instances are first removed before differences between mutants and wildtypes are calculated for each `RunID`-`Motif` combination. If `motlist=LIST` is given, analysis is restricted to a subset of motifs.

Results for each mutant sequence that effects a SLiM instance are output to `*.MutOcc.csv`. Summary results for each `RunID`-`Motif` combination are output to `*.Mut_vs_WT.csv`.

Note that instances will be the result of `SLiMProb` predictions incorporating any additional masking options _etc._ of that run. If a mutation has altered the masking rather than the SLiM sequence itself, it will still be reported as a gain/loss.