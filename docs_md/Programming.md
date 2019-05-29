Programming with RJESuite
=========================
© Richard J. Edwards 2013: <r.edwards@soton.ac.uk>.<br>
**Last Edit:** 31-JUL-13.

[TOC]

This document is for help for programming with the `rjesuite` set of python programs.

-------------------------------------------------------------------------------------------------------------
The Repository
==============
The main slimsuite repository includes a number of subdirectories, some of which are specific to the servers and/or distribution processing:

`data/` contains example data for testing programs. (Currently under development.)

`defaults/` contains default `*.ini` file settings _for the distributions only_. These are copied into `settings/` for the distributed software.

`dev/` is the development code directory. (Not part of distributions.)

`docs/` contains documentation.

`extras/` contains accessory programs that are not part of the main program suite.

`html/` contains HTML code for incorporation in program documentation. (Should be moved to docs/html?)  (Not part of distributions.)

`legacy/` contains superseded programs that are no longer supported. (Currently under development.)

`libraries/` contains all the python libraries used by the main tools (and extras), some of which have standalone functionality.

`packages/` is where the distributed packages are constructed and tarred/zipped.

`settings/` contains INI files set default options.

`testing/` is a testing directory. (Not part of distributions.)

`tools/` contains the main program suite.


-------------------------------------------------------------------------------------------------------------
How RJE Programs are Initialised and Set up
===========================================
When a python program is run, it will look for `if __name__ == "__main__"` and run this first. In all RJE Programs, this code sits right at the end of the program and has one job, to try and run the `runMain()` method, which contains the program setup code wrapped up in some extra error handling _etc._ (see below): 

	if __name__ == "__main__":      ### Call runMain 
	    try: runMain()
	    except: print 'Cataclysmic run error:', sys.exc_info()[0]
	    sys.exit()

The runMain() method
--------------------
For a simple script with commandline arguments _etc._, all of the code could sit within this method. It is even possible to use some of the `log` object functions _etc._ from within this method. Usually, however, this method performs two tasks: (1) to setup the general RJE Objects based on the template code within the module (explained below) and (2) to initialise and run an object of the main class for the program (if it has standalone function). For `rje_pydocs`, for example:

	def runMain():
	    ### ~ [1] ~ Basic Setup of Program  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
	    try: (info,out,mainlog,cmd_list) = setupProgram()
	    except SystemExit: return  
	    except: print 'Unexpected error during program setup:', sys.exc_info()[0]; return
	    
	    ### ~ [2] ~ Rest of Functionality... ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
	    try: PyDoc(mainlog,cmd_list).run()
	
	    ### ~ [3] ~ End ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
	    except SystemExit: return  # Fork exit etc.
	    except KeyboardInterrupt: mainlog.errorLog('User terminated.')
	    except: mainlog.errorLog('Fatal error in main %s run.' % info.program)
	    mainlog.printLog('#LOG', '%s V:%s End: %s\n' % (info.program,info.version,time.asctime(time.localtime(time.time()))))
 
Program Setup
-------------
General program setup involves three methods found at the beginning of each RJE Program:

### `setupProgram()`
This method takes care of actually setting up a program when this module is run from the commandline (see above). It calls `makeInfo()` to create an `Info` object containing the basic program details, an `rje.Out` object that controls output to screen, an `rje.Log` object that controls output to log files, and a `cmd_list` list object containing all the commandline parameters. `cmd_list` includes options read from ini files - handled by `rje.getCmdList()` - and any entered following help text, which is handled by `cmdHelp()`. The method returns the `Info`, `Out`, `Log` and `cmd_list` objects. The `Info` and `Out` objects are attached to the `Log` object and so only the `Log` and `cmd_list` objects need be passed to modules within the code.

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

### `makeInfo()`

This is used to determine the default ini file and controls what it printed to the screen (and log files) when a run starts. The most important attribute here is `program`, which dictates the default `*.ini` and `*.log` file names.

	def makeInfo(): ### Makes Info object which stores program details, mainly for initial print to screen.
	    '''Makes Info object which stores program details, mainly for initial print to screen.'''
	    (program, version, last_edit, copyright) = ('RJE_PYDOCS', '2.8', 'August 2013', '2011')
	    description = 'Python Module Documentation & Distribution'
	    author = 'Dr Richard J. Edwards.'
	    comments = ['This program is still in development and has not been published.',rje_zen.Zen().wisdom()]
	    return rje.Info(program,version,last_edit,description,author,time.time(),copyright,comments)

This would read `rje_pydocs.ini` and output to `rje_pydocs.log` by default, and the initial output to the screen when running the program looks something like:

```
  ####################################################################################
  #|#> RJE_PYDOCS version 2.8 : Python Module Documentation & Distribution        <#|#
  #|#>~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~<#|#
  #|#> Copyright (c) 2011 Dr Richard J. Edwards. <#~#> Last Modified: August 2013 <#|#
  #|#>~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~<#|#
  #|#> Disclaimer: RJE_PYDOCS comes with ABSOLUTELY NO WARRANTY;                  <#|#
  #|#>   This is free software, and you are welcome to redistribute it;           <#|#
  #|#>   For details see attached license file (gnu_general_public_license.txt)   <#|#
  #|#>   or http://www.gnu.org/copyleft/gpl.html.                                 <#|#
  #|#>~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~<#|#
  #|#> This program is still in development and has not been published.           <#|#
  #|#> It is death to punch the procrastinating butterfly                         <#|#
  ####################################################################################
```
(The last line is the random `rje_zen.Zen().wisdom()` message, which is just there for a bit of fun and should be deleted for anything too serious!)

### `cmdHelp()`
This checks for the help command options and displays the help if required. In interactive mode, it will also give the option of adding parameter settings as standard input.

    help = cmd_list.count('help') + cmd_list.count('-help') + cmd_list.count('-h')
    if help > 0:
        print '\n\nHelp for %s %s: %s\n' % (info.program, info.version, time.asctime(time.localtime(info.start_time)))
        out.verbose(-1,4,text=__doc__)
        if rje.yesNo('Show general commandline options?'): out.verbose(-1,4,text=rje.__doc__)
        if rje.yesNo('Quit?'): sys.exit()           # Option to quit after help
        cmd_list += rje.inputCmds(out,cmd_list)     # Add extra commands interactively.
    elif out.stat['Interactive'] > 1: cmd_list += rje.inputCmds(out,cmd_list)    # Ask for more commands

### Hard-coding defaults
Programs will read defaults from a relevant `*.ini` file (see main documentation) but it is possible to supplement and/or over-ride these with hard-coded defaults. Simply edit the `cmd_list` object before feeding it to the new object. For example, to make a program always run non-interactively:

	cmd_list.append('i=-1')

Or to make the _default_ non-interactive but allow users to over-ride:

	cmd_list.insert(0,'i=-1')

Class Initialisation
--------------------
The main thing when creating a new object from an `RJE_Object` class is to give it `Log` and `cmd_list` objects. In `runMain()`, these are the `mainlog` and `cmd_list` objects created by `setupProgram()`. When one object creates another, it will normally pass on its own `self.log` and `self.cmd_list` objects, thus all objects will use the same log file and commandline options. Of course, it is possible to pass a different set of options and/or extra defaults _etc._, thereby restricting user-control of downstream objects for specific tasks. (Or interference from commands set for another purpose.)




-------------------------------------------------------------------------------------------------------------
-------------------------------------------------------------------------------------------------------------




-------------------------------------------------------------------------------------------------------------
Using BLAST with rje_blast
==========================

Currently (end July 2013), there are three versions of the rje_blast module:

* `rje_blast` is obsolete and should **not** be used in any new programs. It will be phased out ASAP.
* `rje_blast_V1` is the old version of `rje_blast` that uses the old NCBI BLAST program.
* `rje_blast_V2` is the new version of `rje_blast` that uses BLAST+. A `legacy=T` mode will use BLAST. At present, this makes use of `rje_blast_V1` although this may change with time. (Details to be added below.)

## Making a BLAST Object

The `rje_blast_V2` module contains a `blastObj()` method that will return a V1 or V2 BLASTRun object depending on the settings given.

	rje_blast.blastObj(log,cmd_list,type='New')

`log` and `cmd_list` should be those of the calling Object. The `type` parameter will determine which sort of BLASTRun object is returned:

- New/V2/BLAST+ = New Object for BLAST+
- Old/V1/BLAST = Old Object for BLAST
- Dev = Will return V1 if legacy=T or V2 otherwise.
- Legacy = New Object running old BLAST legacy commands. (NB. Old BLAST, *not* BLAST+ legacy options!)

The recommended option is "Dev" unless specific old or new functions are required.

Full code:

	def blastObj(log,cmd_list,type='New'):   ### Returns appropriate BLAST Object                                       #V2.1
    '''
    Returns appropriate BLAST Object.
    - New/V2/BLAST+ = New Object for BLAST+
    - Old/V1/BLAST = Old Object for BLAST
    - Dev = Will return V1 if legacy=T or V2 otherwise.
    - Legacy = New Object running old BLAST legacy commands. (NB. Old BLAST, *not* BLAST+ legacy options!)
    '''
    try:
        if type.lower() in ['new','v2','blast+']: return BLASTRun(log,cmd_list)
        if type.lower() in ['dev']:
            blast = BLASTRun(log,cmd_list)
            #!# For now, return BLAST_V1 Object if legacy=T. Switch at some point to use Legacy within BLAST #!#
            if blast.getBool('Legacy') and not blast.dev(): return rje_blast_V1.BLASTRun(log,cmd_list)
        if type.lower() in ['legacy']: return BLASTRun(log,cmd_list+['legacy=T'])
        if type.lower() in ['old','v1','blast']: return rje_blast_V1.BLASTRun(log,cmd_list)
        raise ValueError('BLAST type not recognised for blastObj()')
    except:
        log.errorLog('Did not recognise BLAST type "%s"' % type)
        return None

## Formatting a database

## Performing a BLAST Search

Reading and accessing the results
---------------------------------

Programs using rje_blast
------------------------

### BUDAPEST

`BUDAPEST` uses BLAST at several points. The big question is whether any of it does (or should) just use FIESTA code.

* `convertESTtoRF()` uses BLAST to find ORFs with hits to a protein database. **Needs updating. Currently uses V1.** This will be quite a major task! (But could probably be improved at the same time.)
* `clusterHits()` uses BLAST for GABLAM-based clustering. This currently uses V1 but should be updated to use V2- maybe even GABLAM itself. (Will need to check ID xref _etc._) Essentially the same as UPC clustering of translations? 
* `fiestaConsensi()` creates a BLAST object and hands it to FIESTA. Currently V1.
* `clusterConsensi()` does another simple BLAST-based clustering. This should definitely be using other code. (UPC again?)

### FIESTA

* `queryESTs()` analysis pipeline to query ESTs for specific proteins. Uses V2 type="dev".
* `convertESTtoRF()` uses BLAST. Currently stuck with V1. **Compare to BUDAPEST version and rationalise?!**
* ... more. Lots of BLAST usage. Will be a pain to upgrade! (Currently just set legacy=T as default.)

### GABLAM

`GABLAM` uses the new BLAST and can be switched to old using `legacy=T/F`. Currently it has two different orthFas and orthBlast methods specific to each BLAST version.

### GFESSA

* Uses BLAST for mapping Tags onto ESTs. This should be OK with V2 and `legacy=T/F`.
* Also used in `processHits()` but only for sequence retrieval from database. (Should also be OK with both BLAST.)

**BUT** `GFESSA` inherits `BUDAPEST`, so it could well be that certain elements are broken becuase of that if `legacy=F`.

### HAQESAC 

`HAQESAC` uses BLAST for initial dataset creation and filtering. Should work OK with BLAST+ and V2 objects.

### PICSI

`PICSI` uses BLAST for clustering. Replaced with `BLASTRun` code clustering method but not tested.

### SeqMapper

`SeqMapper` uses the new BLAST for BLAST-based sequence mapping. It does not use V1 at all and so any `legacy=T` operation will be using the `legacy=T` options _within_ V2, _not_ the code from V1. (By default, legacy code is using V1 at the moment because the whole data structure is different. The idea of the `legacy=T` option is ultimately to use the old NCBI BLAST but the new V2 data structure.

### rje_seq

`RJE_SEQ` uses rje_blast for a number of activities:

* Checking/formatting database if seqin filetype is `fastacmd`. This uses the `legacy=True` options of `rje_blast_V2.checkForDB()` and `formatDB()`.
* Self-BLASTing during redundancy removal. This currently uses a V1 object. (Old code that needs general tidying and improvement! Possibly move to GABLAM?)
* Uses `rje_blast_V1` for a PWAln object for pairwise alignment using ALIGN. (Pretty obsolete?)
* `BLAST2Fas(seqlist)` generates a fasta file per query sequence using the settings within `seqlist`:
	- `seqlist.list['Blast2Fas']` = list of databases to BLAST against
	- `seqlist.opt['Append']` = whether to append files

### rje_slimcore

`SLiMCore` uses `rje_blast` for UPC generation. Use `legacy=T/F` to switch between New/Old BLAST. Now uses new BLAST clustering for the UPC generation itself.


-------------------------------------------------------------------------------------------------------------
rje_dismatrix DisMatrix functions
=================================

* Convert a distance matrix into lists of clusters using `DisMatrix.cluster(maxdis=1.0,singletons=True)`.





-------------------------------------------------------------------------------------------------------------
Creating a Python Program using the RJE Module collection
=========================================================
This section aims to serve as a template for using the RJE set of Python modules for quickly generating functional Python programs. Hopefully, it will also serve as a place for making notes and suggested improvements.

Overview
--------
Generally speaking, modules beginning `rje_` are not intended to be used as main standalone programs, although some do have inherent commandline run functions. The `rje` is intended as an indicator of the author, so name any new modules with your own initials for ease of identification. Anything with enough functionality to be potentially publishable (or useful to be made available as a standalone open source program) should have a “proper” name.

### Getting Started
To begin, you should have a general idea of:

1. The name for the program/module.
2. The general functions to be performed.
3. Key input files and parameters.
4. Key output.

Implementing these will be described in more detail below.
### Key Modules
####rje.py
This contains a number of general use methods as well as the core Class templates for programs and log objects.
####rje_obj.py
This contains an updated version of the `RJE_Object` class template with slightly more informative attribute dictionaries. With time, it is hoped to migrate all programs over to use this Class template. For now, programs will be written with a mixture, using methods to (hopefully!) maintain some backwards compatibility. (Migration to Python 3 might be done at the same time.)
####rje_program.py
Previously, the `generic.py` module formed a blank template for new programs and classes. The `rje_program.py` module has replaced this. To create a new program, this module should be opened and saved under a new name, as described below.

The rje_program Module
----------------------
* **`Header.`** This contains the GNU license agreement and author contact details.
* **`Docstring.`** This is used for help pages and readme files. It should contain the main program details, a brief decription of function and the main commandline options. Preferably, it will also list the other modules used by the program.
* **`Import lists.`** Next, the general Python modules and other RJE modules needed by the program are imported. Generally, avoid `import X from Y` statements, as these can make it quite difficult to trace methods. **Avoid `import * from X` at all costs!**
* **`history().`** This is the history of the main changes made at each version update. This is only a method so that pywin can collapse it if it gets long!
* **`todo().`** This can be used to list the major additions or updates to be performed in the future. This is only a method so that pywin can collapse it if it gets long!
* **`makeInfo().`** This is used to determine the default ini file and controls what it printed to the screen (and log files) when a run starts.
* **`cmdHelp().`** This checks for the help command options and displays the help if required. In interactive mode, it will also give the option of adding parameter settings as standard input.
* **`setupProgram().`** This method takes care of actually setting up a program when this module is run from the commandline. It creates an `Info` object containing the basic program details (from `makeInfo()`), an `Out` object that controls output to screen, a `Log` object that contains output to log files, and a `cmd_list` list object containing all the commandline parameters, including those read from ini files and entered following help text. The `Out` object is attached to the `Log` object and so only the `Log` and `cmd_list` objects need be passed to modules within the code.
* **`Section II: New Class.`** This is the main functional class for the program. It will be renamed and all the main code placed here. It is based on `rje_obj.RJE_Object`.
* **`runMain().`** This is called if the program is run from the commandline. By default, it will do nothing. Usually, the line declaring “No standalone functionality” will be deleted in favour of a line that creates a new instance of the class defined in Section II, passing the `Log` and `cmd_list` objects. The `run()` method for the new object is usually called, depending on the object itself.

Creating a new Python Program
-----------------------------
### 1. Create the new module file
Decide what to call the new program. Open the `rje_program.py` module and then save it under the new name, _e.g._ `example.py`.

### 2. Edit file header data and docstring
The header of the file contains the GNU license information including author contact details. Please update these to reflect your own contact details.

The document string is used for generating help text and, when making distributions using `rje_pydocs`, for making readme files. With time, this should contain a reasonable description of what the program does, in addition to all the commandline options. (Note that “generic” commandline options can be left out here if desired - when the help mode is run, the program will offer to show general commandline options after the program-specific ones.)

For now, the important bit are:

1. **Module.** Replace `rje_program` with the name of the new program. Usually, this will be identical to the file name (w/o the `.py`).
2. **Description.** This short be a short “caption” for the program, e.g. “Example python program”. (If the name is an acronym, for example, this will be the expanded version.)
3. **Last Edit.** Modify the date to be today’s date. Each time the file is edited, try to remember to update this date. This makes it easier to keep track of different versions in different places. If a major change is made, the version number should also be updated. (This is covered later.)
4. **Copyright.** Change the name if appropriate.
5. 
### 3. Edit makeInfo() data
Each program has an `rje.Info` object that contains the program details, partly for use during setup but mainly to print them to the screen when the program is run. These data should also be edited in line with the docstring edit:

1. **Program.** Match this to the module name. Note that this is used to determine the default ini file that is read in.
2. **Version.** Match this to the version number in the docstring.
3. **Last edit.** Update to reflect current month and year.
4. **Description.** Match this to the docstring description.
5. **Author.** Change this if necessary.
6. **Comments.** These appear after the other details when the program is run. For now they can be left as is but useful warnings or other information can be added in list form if desired.

The output to the screen of this section looks something like:

```
  ####################################################################################
  #|#> RJE_PYDOCS version 2.8 : Python Module Documentation & Distribution        <#|#
  #|#>~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~<#|#
  #|#> Copyright (c) 2011 Dr Richard J. Edwards. <#~#> Last Modified: August 2013 <#|#
  #|#>~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~<#|#
  #|#> Disclaimer: RJE_PYDOCS comes with ABSOLUTELY NO WARRANTY;                  <#|#
  #|#>   This is free software, and you are welcome to redistribute it;           <#|#
  #|#>   For details see attached license file (gnu_general_public_license.txt)   <#|#
  #|#>   or http://www.gnu.org/copyleft/gpl.html.                                 <#|#
  #|#>~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~<#|#
  #|#> This program is still in development and has not been published.           <#|#
  #|#> It is death to punch the procrastinating butterfly                         <#|#
  ####################################################################################
```
(The last line is the random `rje_zen.Zen().wisdom()` message, which is just there for a bit of fun and should be deleted for anything too serious!)

### 4. Edit cmdHelp()
Usually, this will not be edited but if the program uses other RJE modules and classes, the relevant modules can be added to the help options. Simply add the relevant modules before the general commandline options, _e.g._ for `rje_seq.py`:

	if rje.yesNo('Show RJE_SEQ commandline options?'): out.verbose(-1,4,text=rje_seq.__doc__)

### 5. Edit Section II
The main program function is performed by one or more class types. These are declared next. Initially, the basic details need to be updated: the module name and author. Attributes and methods then need to be added. These are dealt with in later sections.

### 6. Edit the runMain() method
This is the method that is called when the module is run from the commandline. To make the program function, this method will need to create an object of the desired class and call the appropriate method, _e.g._ `run()`. 

**Note.** If desired, this could just contain a procedural program and call only module-level methods. For maximum versatility, however, it is better to create an object as this then benefits from all the built-in functions for handling commandline parameters, errors _etc._

Creating the New Class
----------------------
The next, and most important, step is to create the new class. Generally, this will inherit the `RJE_Object` class and thus have access to a variety of built-in methods. It is useful to have a look at the `rje_obj.RJE_Object` class to see how initiation _etc._ are actually done, although these details can largely be ignored for subsequent programming and program generation.

### Class Initiation
This sets the Log object and commandline list for the new object as well as its initial attributes. By default, it will also process the commandline arguments (including those from ini files and any added by calling modules _etc._) and update attributes accordingly. This is largely taken care of by the `RJE_Object` template, so that only two things need to be edited:

#### 1. _setAttributes()
This defines the names and types of the different attributes and can also be used to set default values. Any attributes added to these lists should also be added to the class docstring under the relevant type, _e.g._:

	self.strlist = [‘InFile’]
	self.setInfo({‘InFile’:‘input.txt’})

This will add a string attribute, `InFile`, and give it a default value of `input.txt`. This should have a line added to the docstring:

	Str:str
	- InFile = Name of the input data file [input.txt]    

The `_setAttributes()` method should include all class attributes used, whether they are set by the commandline or not. Other objects can be created at this stage too. Usually, for RJE objects, these will be passed the same `Log` and `cmd_list` so that parameter settings _etc._ are cascaded appropriately:

	self.obj[‘SeqList’] = rje_seq.SeqList(self.log,self.cmd_list)

#### 2. _cmdList()
If any of the parameters … _to be continued!_




-------------------------------------------------------------------------------------------------------------
Using UniProt with rje_uniprot
==============================
**Note.** RJE_UniProt needs a major reworking. Might even be worth creating a new tool to do some of the functions. In the meantime, this will (begin to) document how the existing `V3.x` versions work.

-------------------------------------------------------------------------------------------------------------
Forking with rje_forker
=======================
Forking is the method by which some SLiMSuite programs can try to speed up run times by having multiple processes running in parallel. Currently, forking is largely handled in a program-specific fashion but the new (August 2013) `rje_forker.Forker` Class represents an effort to get activities standardised. 

 The primary function of this module is to provide a generic Forker class that can be used by other objects. This is loosely based on the IRIDIS Class of rje_iridis but with the difference that it does not fork out processes to other host nodes.
    
    
The main Class is the `Forker` Class, which has the following key attributes:

* `list['ToFork']` = list of job data given by parent program. Elements of this will be given to 
* `list['Forked']` = list of jobs that are already running. This will be a list of dictionaries, containing:
	- `ID` = Text identifier for messages etc.
	- `PID` = The process ID of the forked process.
	- `Log` = The name of the log file. Usually `FID.log`. Only if `rjepy=T`.
	- `FID` = The random string used for output files _etc._ of the fork.
	- `cmd` = The system command to call as fork in `startFork()`. Custom forker objects may not use this.
	- `ResFile` = list of results files such that `BASEFILE.X` is an expected output to transfer. 
* `str['ForkDir']` = Alternative directory for forking output. [`./`] 
* `bool['RjePy']` = Whether the forked processes are rje Python processes and need log output added.
* `bool['PIDCheck']` = Whether to generate a `*.pid` file to check PID status. (Also switched on if `dev=T`)
* `num['MemFree']` = This is retained at present in case `IRIDIS` imports this class in future. At some point a memory checking process needs to be added. If `memfree=X` is given, new forks will only be spawned when enough system memory is free.

Forking is controlled by the following key methods, which may be replaced by custom Forker objects for specific tasks:

* `run()` will call `setup()` and set `forking()` running.* `forking()` will continue spawning out new forks until `list['ToFork']` is empty.
* `setup()` will populate the initial `list['Forked']` from `list['ToFork']` using `nextFork()`.
* `nextFork()` checks the status of `list['ToFork']` and free memory and  (or replacement) methods and populated forking dictionary to send to `startFork()`.
* `startFork(fdict)` will pop the next fork data from `list['ToFork']` and set the process running. The default `Forker` object will fork out a system call of `fdict['cmd']`. **This is the main method to replace for custom forkers.**
* `endFork(fdict)` ends and cleans up the results of a given fork. Then calls `nextFork()` to set the next fork going. By default, this will process `Log` and `ResFile` content - anything extra will need a custom method.
 


-------------------------------------------------------------------------------------------------------------
Making an XGMML
===============

Use `rje_ppi.py` and populate `ppi.dict['NodeAtt']` and `ppi.dict['EdgeAtt']` then:

	#- Edge = Dictionary of edges between nodes {Type:{(source,target):Attributes}}
    #- EdgeAtt = Dictionary of edge attributes {Att:Type}
    #- Node = Dictionary of Nodes to be output {Node:Attributes}
    #- NodeAtt = Dictionary of node attributes {Att:Type}
    xgmml = self.ppiToXGMML(G,self.info['Basefile'])
    xgmml.saveXGMML(xfile)
    

