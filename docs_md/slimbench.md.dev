SLiMBench=========

Directory Organisation
----------------------
SLiMBench analyses are performed using the following main directories (which can be renamed):

* `SourceData/` contains the source data for constructing benchmarking datasets etc. Set by `sourcepath=PATH/`.
* `SLiMBenchDatasets/` is the output data for the benchmarking datasets
* `SLiMBench/` is the recommended directory for benchmarking analyses. (These can actually be performed anywhere but a dedicated subdirectory is recommended.)

Under the Bonnet
----------------
SLiMBench initially calls the main `run()` method. This either calls the `generate()` method, which generates the benchmarking datasets, or the `benchmark()` method, which actually performs the benchmarking. If datasets are generated, benchmarking will be switched off, _i.e._ cannot run `generate=T benchmark=T`. If neither is switched on, source data files will be checked (and downloaded if `download=T` but no additional processing or analysis will be performed). If `integrity=T` then the program will quit should any problems be found with the source data.

Source data file information is stored in `self.db('Source')` and includes `ELMClass`, `ELMInstance`, `ELMInteractors`, `ELMMotifs`, `ELMReduced`

Upgrades
--------
	[ ] : Consider adding dombench Domain-based PPI benchmark:
    pfamdata=FILE       : File mapping PFam domains onto genes/proteins (e.g. Parsed UniProt) []

 
Source Data Files
-----------------
    ### ~ SOURCE DATA OPTIONS ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    sourcepath=PATH/    : Will look in this directory for input files if not found ['SourceData/']
	sourcedate=DATE		: Source file date (YYYY-MM-DD) to preferentially use [None]
    elmclass=FILE       : Download from ELM website of ELM classes ['elm_classes.tsv']
    elminstance=FILE    : Download from ELM website of ELM instances ['elm_instances.tsv']
    elminteractors=FILE : Download from ELM website of ELM Pfam domain interactors ['elm_interaction_domains.tsv']
    elmdat=FILE         : File of downloaded UniProt entries (See rje_uniprot for more details) ['ELM.dat']
	ppisource=X			: Source of PPI data. (See documentation for details.) (HINT/FILE) ['HINT']
    ppispec=LIST        : List of PPI files/species/databases to generate PPI datasets from ['HUMAN','YEAST']        
    randsource=FILE     : Source for random/simulated dataset sequences. If species, will extract from UniProt [HUMAN]
    download=T/F        : Whether to download files directly from websites where possible if missing [True]
    integrity=T/F       : Whether to quit by default if source data integrity is breached [True]
    unipath=PATH        : Path to UniProt download. Will query website if "URL" [URL]

The main input files are `elmclass` and `elminstance`, which form the basis for the SLiMs in the benchmarking datasets, in additional to `elminteractors` if PPIBench datasets are to be made (`ppibench=T`). If these files are `True`, `None` or otherwise missing and `download=T` then they will be downloaded from the [ELM website][ELM]. The exception is that if the files are missing but `*.YYYY-MM-DD.tsv` versions exist, the most recent will be used (unless `sourcedate=DATE` specifies a different date). (Set to `True` or `None` to force a new download.) If downloaded, SLiMBench will report a warning if not all downloaded in this session. (May be a contents mismatch.)

Download URLs are:

* `elmclass`       : <http://www.elm.eu.org/elms/browse_elms.html?q=&submit=tsvelms/browse_elms.html?q=&submit=tsv>
* `elminstance`    : <http://www.elm.eu.org/elms/browse_instances.tsv?q=*&taxon=&instance_logic=>
* `elminteractors` : <http://www.elm.eu.org/infos/interactions_as_tsv>

For PPIBench and ELMBench (`elmbench=T`), `elmdat` is also needed and will be extracted using `rje_uniprot.py` settings if missing. To download direct from UniProt, set `download=T unipath=url`. **Note.** Although `unipath=url` is the default, it is possible that `ini` file defaults have over-ridden this setting if you also use UniProt downloads regularly. To extract from a UniProt download, set `unipath=PATH/` to the location of these downloads. 

PPIBench also needs protein-protein interaction data provided by `ppisource=X`. This could be a pairwise PPI file with (at least) four fields: `Hub`, `Spoke`, `HubUni`, `SpokeUni`. The latter two will be used to extract UniProt accession numbers and sequences from corresponding species `*.dat` and `*.fas` files that will be made using `rje_uniprot.py` if missing. Alternatively, `ppisource=X` can point to an external source of PPI data. Currently, only the following are supported:

* `HINT` : The [High-quality INTeractome database][HINT] from the Yu Lab.  

In this case, the `ppispec=LIST` species (if supported) will be downloaded and saved as `X.SPEC.YYYY-MM-DD.ppi.tdt`, where `X` is set by `ppisource=X`, `SPEC` is each species code, `YYYY-MM-DD` is the download date and `.tdt` will be replaced with an alternative extension depending on the downloaded format. These files will then be processed along with the relevant species downloads from UniProt (`uniprot.SPEC.YYYY-MM-DD.dat`) into the pairwise PPI file format described above.

For example, `ppisource=HINT ppispec=HUMAN,YEAST` (the defaults) will:

1. Look for `HINT.HUMAN.YYYY-MM-DD.pairwise.tdt` and use the most recent (as determined by `YYYY-MM-DD`) unless `force=T`. (If not the `sourcedate` date and `i>=0` an option to download a new version will be given.) If found, skip to step 5. (Warnings will be given if intermediates not found.)
2. If missing (or `force=T`), <http://hint.yulab.org/HumanBinaryHQ.txt> will be downloaded as `HINT.HUMAN.YYYY-MM-DD.ppi.tdt`.
3. If missing (or `force=T`), the human UniProt reviewed proteome will be download as `uniprot.HUMAN.YYYY-MM-DD.dat` and UniProt-Gene links extracted.
4. UniProt data will be used to reformat the HINT download (2) into a pairwise PPI file (1). 
5. If missing (or `force=T`), `uniprot.HUMAN.YYYY-MM-DD.fas` will be made from `uniprot.HUMAN.YYYY-MM-DD.dat`. 
6. Repeat 1-5 for YEAST.

SimBench and RanBench (`simbench=T ranbench=T`) need a source of sequences for generating random datasets (`randsource=FILE`). This could be any fasta file although a UniProt proteome is recommended. In this case, give `randsource` a species rather than a file. (The default is `HUMAN` and would use the proteome made in step 5 above.).

DomBench works similarly to PPIBench but rather than linking `ELMInteractors` `interactorDomain` fields to `HubUni`, it links `Domain` field to `Pfam`. The Pairwise PPI table is replaced with a DomPPI table that has `Pfam` and `Spoke` as its primary keys - `SpokeUni` is still used for building datasets but `Pfam -> Hub -> Spoke` links are first used to generate `Pfam`:`Spoke` links.

**Note.** SLiMBench will look for the `YYYY-MM-DD` dates in source files and report any mismatches. Setting `download=T force=T sourcedate=None` will force full downloads of fresh files.

[ELM]: http://www.elm.eu.org/
[HINT]: http://hint.yulab.org/index.html


PPI Benchmarking
----------------
PPI Benchmarking uses tables of:

* ELMs interacting with PFam domains. 
* Proteins containing PFam domains
* Pairwise PPI data - preferably UniProt

For the PPI data, stick to a single species? Or read in all PPI data but restrict analysis to PFam-domain-containing sequences from the species containing an ELM instance?

Can also have option to retrieve PPI directly from web? (STRING?) Some kind of comprehensive PPI database?

	[ ] : Add ppisource=X, which could be a FILE or HINT/etc.

Can retrieve reference human proteome using:

<http://www.uniprot.org/uniprot/?query=organism:9606+AND+keyword:%22Complete+proteome%22&format=txt>

This can be parsed with RJE_UniProt. 

	UniProt._processWholeFile(urlstring,url=True)

Can get PFam domains from `entry.dict['DBLinks']['Pfam']`
	
As long as `memsaver=F`.


HQ Interaction Database (HINT) = table with HGNC gene symbols (human) 

Human:

	Id_A	Id_B	Gene_A	Gene_B	Pubmedid,EvidenceCode,HT
	1	310	A1BG	ANXA7	21900206,0018,HT
	1	1026	A1BG	CDKN1A	21900206,0018,HT
	1	2886	A1BG	GRB7	21900206,0018,HT
	1	6606	A1BG	SMN1	21900206,0018,HT
	1	6622	A1BG	SNCA	21900206,0018,HT
	1	7083	A1BG	TK1	21900206,0018,HT

The Gene_* field maps on to the "Name=X" part of UniProt GN lines. This line is currently stored in `entry.dict['Data']['GN']` and the Gene itself in `entry.obj['Sequence'].info['Gene']` which is now accessed with `entry.gene()`.

Yeast:
	
	ORF_A	ORF_B	Gene_A	Gene_B	Pubmedid,EvidenceCode,HT
	YDR395W	YOL070C	SXM1	NBA1	10688190,0397,HT	10688190,0018,HT
	YDR395W	YDR395W	SXM1	SXM1	10688190,0397,HT	10688190,0018,HT
	YGR129W	YMR213W	SYF2	CEF1	11102353,0018	11842115,0018	11842115,0019	11102353,0019
	YGR129W	YLL036C	SYF2	PRP19	11804584,0025	11842115,0018	11842115,0019
	YGR129W	YGR129W	SYF2	SYF2	11102353,0018	11842115,0019
	YGR129W	YLR117C	SYF2	CLF1	11102353,0018	11842115,0018
	YPR165W	YPR165W	RHO1	RHO1	10688190,0397,HT	11713681,0018	9535835,0018	11994162,0018	10688190,0018,HT	11447600,0018	8602515,0019	11489916,0018,HT	9242378,0019	8662910,0019

For Yeast, the ORF_* field maps onto the UniProt GN line "OrderedLocusNames". Gene_* maps onto "Name". This is currently stored in `entry.dict['Data']['GN']`.

<!-- -->
	[ ] : Need to find UniProt <--> mappings. Maybe directly from UniProt entries?
	[ ] : Can use rje_xref and rje_ppi to map once fields established.
	[ ] : Use nodefields=Gene for rje_ppi to recognise (included in default so OK.) 

