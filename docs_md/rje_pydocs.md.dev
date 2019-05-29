# rje_pydocs

Possibly rename. SLiMSuite Python Documentation and Readme (SPyDAR)???

	Module:       rje_pydocs
	Description:  Python Module Documentation & Distribution
	Version:      2.10
	Last Edit:    08/04/14
	Copyright (C) 2011 Richard J. Edwards - See source code for GNU License Notice

**Function:** 
    This module is designed to aid handling and maintenance of linked Python Modules by creating limited documentation
    for the module, its objects and their methods. Possible interactions between modules and methods can also be
    identified. In addition, this module can be used to make the distribution directory for a python project and form the
    basis of linked webpages.    

**Commandline:**

    ### ~~~ Python Module Input Options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    name=X          : Name for PyDoc run. Used for file naming and within documentation files. ['pydocs']
    pylist=LIST     : List of python modules to upload. Can have * wildcards. Will add '.py' if missing. ['*']
    pypath=PATH     : Path to python modules. Will also look in listed sourcedir subfolders. [../]
    sourcedir=LIST  : List of subdirectories in which to look for modules [tools,extras,libraries,legacy]
    addimports=T/F  : Whether to add identified imported modules to python module list [True]
    docsource=PATH  : Input path for Python Module documentation (manuals etc.) ['../docs/']

    ### ~~~ Python Module Processing and Documentation Options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
    html=T/F        : Whether to make a basic HTML page of module docstrings (will make linked fun later) [False]
    fulldoc=T/F     : Whether to generate full docstring output including Classes and Methods [False]
    methodskip=LIST : List of methods to skip documentation [makeInfo,cmdHelp,setupProgram,Main]
    methodcap=X     : Maximum number of method calls before collapsed to single line [0]
    calls=T/F       : Whether to output Method Calls [False]
    self=T/F        : Whether to include 'self' calls of methods if calls=T [False]
    docdir=PATH     : Output path for Python Module documentation ['../docs/']
    stylesheets=LIST: List of style sheets to use for HTML ['rje_tabber.css','re1u06.css']
    stylepath=PATH  : Path to style sheets and javascript code folder etc. [http://www.southampton.ac.uk/~re1u06/]
    author=X        : Author name to put at bottom of webpages [RJ Edwards]
    keywords=LIST   : List of keywords to add in additon to module names/descriptions []
    modlinks=LIST   : List of rje_ppi formats for module import links (xgmml,tdt,svg,r,png) (dev=T) [xgmml]

    ### ~~~ Distribution and Webpage options ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###    
    distribute=LIST : Names of distributions - gets details from distributions.txt ['SeqSuite','SLiMSuite']
    distdir=PATH    : Output directory for distribution directories ['../packages/']
    webdir=PATH     : Directory containing webpage resources [../html/']
    email=X         : E-Mail address for general contact [seqsuite@gmail.com]
    release=X       : Release for packages [YYYY-MM-DD]
    
See also rje.py generic commandline options.

## Module organisation

Parses and stored module data in three tables:

**File.**  File , SourceDir , Module , Program , Description , Version , Last Edit , Author , Imports , Imported_By , Classes , Methods  , [ File ]
           
**Class.**  File , Class , Methods  , [ File , Class ] 

**Method.**  File , Class , Method , CallAttributes  , [ File , Class , Method ]

## Run method

            if not self.setup(): return False
            
This reads the python modules given by `pylist=FILES` and sets up tables (above). Python modules are stored in `self.list['PyList']`.
            
            self.parseModules()
            
Calls `addModule()`, which reads in Classes, Methods and Imports for each module and `updateImports()`, which updates `Imported_By` data for each module.
            
            ### ~ [2] ~ Add main run code here ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            if self.getBool('FullDoc'):
                self.saveDocs('%s%s.txt' % (self.getStr('DocDir'),self.getStr('Name')))
                
Saves documentation to a plain text file. (For some reason, docstrings are double spaced.)
                
                if self.getBool('HTML'):
                    self.htmlDocs('%s%s.html' % (self.getStr('DocDir'),self.getStr('Name')))
                    self.htmlReadMe(self.getStr('DocDir'),modlist=[],zipfile='',level=0)
                    
Generates HTML format documentation (see below). Not really sure what the difference is. Use the same underlying `pydocHTML()` method. Readme has additional `installation` tab.
                    
            ## ~ [2a] PPI Module import links output ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            if self.list['ModLinks']: self.ppiModLinks()
            
Outputs module links in various formats for network visualisation.
            
            ### ~ [3] ~ Generate distributions ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            for software in self.list['Distribute']: self.distribute(software)
            self.makePackageIndex()
            return


## addModule(pyfile) method

## htmlDocs() generation

## htmlReadMe() generation
This generates an HTML file with an initial set of tabs including general file lists, updates and installation instructions etc. Then calls `pydocHTML()` method to add the HTML for individual documents. For the `dev` mode, these need to be separate files.

## pydocHTML(self,modlist,level=0,onefile=True)
> Returns HTML code for listed modules

        >> modlist:list = List of modules needing to be output
        >> level:int [0] = Tabber tab level
        >> onefile:bool [True] = whether to output full readme as one file (True) or one file per module (False)

Takes each source directory in turn and then each module in directory and generates documentation tabs. The new `dev` option needs to make separate files (`onefile=False`), whereas original pydocs puts all in one file. Each module has either an `<A NAME></A>` reference, or a HTML head/tail wrapping a call of `self.modHTML(pyfile)`.


