How the bioware server works
============================
The server first lands on the `index.php` page, which has the main front page content and links out to the individual servers. There are a number of style pages and additional styles defined. The stylesheets are in `Stylesheets/` and are mostly of a `bootstrap` set. The main bioware palettes _etc._ are controlled by `Stylesheets/bioware.css`, which is the last to be imported.

Links to the Edwards and Shields labs are `pull-right navbar` elements along with a `?` pointing to the `About` page. (More can be added if required.) Note that the server pages use `Server_pages/header.php` and `footer.php` files due to relative file paths and so these will need to be updated in parallel with `index.php`. (Do *not* simply copy header code as the paths will be wrong.
	
The NavBar at the top is using some clever navbar `div class` code and has the following elements:

* `Bioware` & `Home` both return to `index.php`.
* `About` points to [`Server_pages/bioware.php`](http://bioware.ucd.ie/~compass/biowareweb/Server_pages/bioware.php), which contains news, funding and collaborations. Should also prominantly link to Help pages.
* `Publications` points to [`Server_pages/references.php`](http://bioware.ucd.ie/~compass/biowareweb/Server_pages/referencesphp)
* `Software` has a drop-down menu of the bioware tools, grouped into themes:
	- `Motifs` contains the main motif tools (a lot of overlap with SLiMSuite)
	- `Peptides` contains various peptide tools
	- `Other Tools` contains other tools!
	
<!-- To Do/Questions -->
	[ ] : Is index.html used for anything? Can we just delete it or convert to a redirect?
	[ ] : Add the PeptCluster tool to Peptides?
	[ ] : Add SLiMMaker to Motifs
	[ ] : Add QSLiMFinder
	[ ] : Check/update new SLiMFinder output
	[ ] : SLiMSearch 1.5 needs to be replaced with SLiMProb
	[ ] : Need to check whether BLAST+ is up and working on the server.
	[ ] : Should PepBindPred be in Peptides rather than Motifs? (Or moved to be alphabetically listed?)
	
Each of the tools from this dropdown list has a `*.php` file in `Server_pages/`. The main panel on the left of the Home page similarly link to these `*.php` files.

### How the old servers worked:

1. Each `*.php` file passes its options to `cgi-bin/formParser.py`.
2. `cgi-bin/formParser.py` takes the input and server selection _etc._ and passes data to `cgi-bin/runPipeline.py`.
3. `cgi-bin/runPipeline.py` launches the actual run and passes the website to the relevant `cgi-bin/PHP_helper_files/*Info.php` file.
4. PHP handles results visualisation once a job is running.

The `cgi-bin/INIfiles/server.ini` file sets the location of the programs for the servers as used by `cgi-bin/runPipeline.py`. This is currently set to `/home/testing/public_html/slimsuite/tools/` but should be changed to `/home/testing/public_html/slimsuite/servers/` to avoid clashes with standalone versions - will simplify options too. (This is especially important if made availability as a git repository.)
	
### How the new (REST) servers work

The new `*.php` file (formerly `*_new.php`) now has the input form for the server, replacing the `*.php` file, and inlcudes the new `*_results.php` file, which has the code from the `*Info.php` file to manage the results output. (I think.) The important code that is used for these new servers - and the REST webservices, sits in `biowareweb/rest`:

`urls.py` - has a list of urlpatterns that detects the REST service calls. (Where it is listening.) Maps URL to Python code.

`views.py` - Contains methods called by `urls.py` that control the actual process run.

* Sets some paths on the system
* Takes the parameters from the REST query `?arg=var&arg2=val2&…`
* Reconstitutes an INI file.
* Calls the `runPipeline.py` script. (Replaces `formParser.py` up to that point.)
* Waits for it to finish
* Returns a file as specified by `views.py`, _e.g._ `slimfinder.csv`
	- SLiMSearch merges a couple of files in the code
	- Could do this within `views.py` or give the SLiMSuite program a command that produces a concatinated output.
	
Note:	

	[ ] : Should be able to change the basefile=X setting and return more sensibly named files
	[ ] : Doxygen is a possible replacement for pydocs.
	
**!!! Need to clarify EXACTLY:**
	
	[ ] : what REST URL call the server makes and receives.
	[ ] : what other REST calls actually run.
	[ ] : whether we can get the program itself to return the right REST response. (e.g. the *Server.py script.)
		- [ ] : Add a universal rest=X option?
	[ ] : If it is just given ?jobID=X, the REST server should go straight to results. Why is this not working?
	
### Making a new server
To make a new Bioware server, the following steps need to be taken (not necessarily in this order):

1. 

cgi-bin/
--------

### formParser.py
This is the main PHP output parsing script. When it is called, it creates a `formParser` object:

	parser = formParser()
	
	pathbits = os.getcwd().split("/")
	parser.iniOptions = parser.loadIniFile("./INIfiles/server.ini")
	parser.iniOptions["root"] = "/".join(pathbits[:-1])
	parser.iniOptions["url_root"] = "http://bioware.ucd.ie/~" + pathbits[2] + "/biowareweb"
	
	parser.parseForm()

This reads in the options set from the form, creates the run page and calls `runPipeline.py`, giving it the run directory and server. (The job has a `*.ini` file in the job directory.) This command is put in the qsub queue.

### runPipeline.py
This module makes the actual program calls. The `serpentry` setting in the `server.ini` file sets the location of the programs for the servers. Currently, this is set to:

	serpentry=/home/testing/public_html/slimsuite/servers/
	
Some tools copied to this directory.

	[ ] : Replace in time with toolServer.py script that inherits relevant tool class.

### INIfiles/
The `cgi-bin/INIfiles/*Server.ini` file for each server contains the details that are loaded onto the results pages, such as manual URLs and citations. The `cgi-bin/INIfiles/server.ini` file has settings for `runPipeline.py`.

### PHP_helper_files/

Server_pages/
-------------
The `Server_pages/*.php` files make use of `header.php` and `footer.php` to control the top and bottom of the page. For the actual servers, a `*.php` file passes its options to `cgi-bin/formParser.py`.

	[ ] : Are the HTML pages now obsolete in favour of the PHP files? If so, we should replace them with redirects.
	[ ] : Some of these files look like old versions of programs. Can they be tidied?
	
>This section will go through and annotate the files in `Server_pages/`. Unannotated files are listed here until information added. (ls -lrth on 01-AUG-13.)

A set of files have not been edited since 2012 (most almost a year ago) and may now be defunct:

```
-rw-r--r--   1 redwards  staff   3.0K 10 Aug  2012 references.html
-rw-r--r--   1 redwards  staff   1.5K 10 Aug  2012 cyclops.html
-rw-r--r--   1 redwards  staff   3.3K 10 Aug  2012 bioware.html
-rw-r--r--   1 redwards  staff    70K 10 Aug  2012 alignmentdrawer.html
-rw-r--r--   1 redwards  staff    15K 10 Aug  2012 gpl.txt
-rw-r--r--   1 redwards  staff    19K 10 Aug  2012 temp.html
-rw-r--r--   1 redwards  staff   1.5K 10 Aug  2012 slimprints.html
-rw-r--r--   1 redwards  staff   3.4K 10 Aug  2012 slimpred_cons.template
-rw-r--r--   1 redwards  staff    99K 10 Aug  2012 slimfinder_seq.html
-rw-r--r--   1 redwards  staff    18K 10 Aug  2012 slimfinder_cons.template_old
-rw-r--r--@  1 redwards  staff   107K 10 Aug  2012 sfi_logo.jpg
-rw-r--r--   1 redwards  staff   349B 10 Aug  2012 waiting.html
-rw-r--r--   1 redwards  staff   3.0K 10 Aug  2012 slimpred_seq.html
-rw-r--r--   1 redwards  staff    19K 10 Aug  2012 slimfinder_cons.template
-rw-r--r--   1 redwards  staff   4.2K 10 Aug  2012 proteinstats.html
-rw-r--r--   1 redwards  staff   758B 10 Aug  2012 fetchGO.php
-rw-r--r--   1 redwards  staff   3.2K 10 Aug  2012 biopred_seq.html
-rw-r--r--   1 redwards  staff   2.3K 10 Aug  2012 Download.html
drwxr-xr-x   8 redwards  staff   272B 10 Aug  2012 help
drwxr-xr-x   6 redwards  staff   204B 10 Aug  2012 example
-rw-r--r--   1 redwards  staff   8.3K 14 Aug  2012 slimsearch2_old.html
-rw-r--r--   1 redwards  staff    99K 15 Aug  2012 slimfinder_both.html
-rw-r--r--   1 redwards  staff   9.0K 15 Aug  2012 gopher.html
-rw-r--r--   1 redwards  staff   2.1K 30 Aug  2012 biopred_cons.template
-rw-r--r--   1 redwards  staff    16K 26 Nov  2012 slimsearch2.html
-rw-r--r--   1 redwards  staff   7.1K 26 Nov  2012 slimfinder.html
```
Other files/directories needing annotation:

```
-rw-rw-rw-   1 redwards  staff    14K 12 Jun 17:32 slimsearch2.php
-rw-rw-rw-   1 redwards  staff   7.4K 12 Jun 17:32 slimsearch.php
-rw-rw-rw-   1 redwards  staff   3.8K 12 Jun 17:32 slimprints3.html
-rw-rw-rw-   1 redwards  staff   5.6K 12 Jun 17:32 slimfinder.php
-rw-rw-rw-   1 redwards  staff   6.8K 12 Jun 17:32 pepbindpred.php
-rw-rw-rw-   1 redwards  staff    11K 12 Jun 17:32 fetchSeqSLiMSearch.php
-rw-rw-rw-   1 redwards  staff   3.8K 12 Jun 17:32 fetchSeqSLiMPred.php
-rw-rw-rw-   1 redwards  staff   4.2K 12 Jun 17:32 fetchSeqPepBindPred.php
-rw-rw-rw-   1 redwards  staff   3.7K 12 Jun 17:32 fetchSeqBioPred.php
-rw-rw-rw-   1 redwards  staff   3.7K 12 Jun 17:32 fetchSeq.php
-rw-rw-rw-   1 redwards  staff   2.6K 12 Jun 17:32 data.php
-rw-rw-rw-   1 redwards  staff   5.0K 12 Jun 17:32 cpppred.php
-rw-rw-rw-   1 redwards  staff   9.2K 12 Jun 17:32 slimsearch.html
-rw-rw-rw-   1 redwards  staff   2.9K 12 Jun 17:32 slimprints.php
-rw-rw-rw-   1 redwards  staff   4.0K 12 Jun 17:32 slimpred.php
-rw-rw-rw-   1 redwards  staff   730B 12 Jun 17:32 references.php
-rw-rw-rw-   1 redwards  staff   4.8K 12 Jun 17:32 peptideranker.php
-rw-rw-rw-   1 redwards  staff   2.9K 12 Jun 17:32 pepbindpred_seq.html
-rw-rw-rw-   1 redwards  staff   3.9K 12 Jun 17:32 pepbindpred_cons.template
-rw-rw-rw-   1 redwards  staff   3.7K 12 Jun 17:32 meme.html
-rw-rw-rw-   1 redwards  staff   159B 12 Jun 17:32 gophervideo.php
-rw-rw-rw-   1 redwards  staff    12K 12 Jun 17:32 gopher.php
-rw-rw-rw-   1 redwards  staff   4.1K 12 Jun 17:32 biopred.php
-rw-r--r--   1 redwards  staff   4.2K  3 Jul 16:49 pipeline_new.php
drwxr-xr-x  13 redwards  staff   442B  3 Jul 17:50 SLiMScape
-rw-r--r--   1 redwards  staff   1.4K 19 Jul 10:43 tableReader.php
-rw-r--r--   1 redwards  staff    41K 19 Jul 10:43 slimsearch3_results_new.php
-rw-r--r--   1 redwards  staff   8.8K 19 Jul 10:43 slimsearch3_new.php
-rw-r--r--   1 redwards  staff    15K 19 Jul 10:43 slimsearch3.html
-rw-r--r--   1 redwards  staff    19K 19 Jul 10:43 slimfinder_results_new.php
-rw-r--r--   1 redwards  staff    20K 19 Jul 10:43 slimfinder_new.php
-rw-rw-rw-   1 redwards  staff   3.6K 23 Jul 17:26 meme.php
-rw-rw-rw-   1 redwards  staff   5.2K 23 Jul 17:26 comparimotif_results_new.php
-rw-rw-rw-   1 redwards  staff    11K 23 Jul 17:26 comparimotif_new.php
-rw-rw-rw-   1 redwards  staff   8.0K 23 Jul 17:26 api.php
-rw-rw-rw-   1 redwards  staff    15K 29 Jul 16:44 slimpred_new.php
drwxr-xr-x  30 redwards  staff   1.0K 29 Jul 21:21 images
-rw-rw-rw-   1 redwards  staff   7.1K 30 Jul 17:23 gopher_new.php
```

### bioware.php
This page imports `news.php` as the source of news updates. This page also includes general information, funders and collaborators in nice little carousels.
	
### comparimotif.php
This is currently listing **Version 3.6** but the current version is **3.9** so it needs updating, as does the list of databases. The CompariMotif help pages are pretty good but it might be worth having a very brief set of instructions for use on the page too, suggesting sensible default search options.

Process for updating CompariMotif:

1. Update repository.
2. Update the **Version** and **News and Updates** sections of `comparimotif.php`
3. Test. (**How?**) 
4. Update `news.php`
5. Update the main server.
6. Post on blog.

Process for updating databases:

1. Download/create new version.
2. Test on local installation.
3. Add to **[where?]** 
4. Update `comparimotif.php` drop-down list.
5. Update the CompariMotif help pages with new files.
6. **NOTE.** Some of the old databases could be removed from the drop-down list but kept in the help pages (with a link to legacy datasets) - they can just be pasted into the motifs box (or saved as a file and uploaded).

<!-- To Do/Questions -->
	[ ] : Need to improve/clarify the update/testing process
	[ ] : Update the CompariMotif datasets
	[ ] : Check the CompariMotif version used by the website.

### comparimotif_new.php
This looks like it is being setup to replace comparimotif.php. This script contains objects that set up a call to the REST server, which predominantly uses code in `rest/views.py`. Results are then handled by `comparimotif_results_new.php`. This looks like it will have limited functionality and therefore not suitable for a replacement of the above CompariMotif server.

* "Submit job" makes an ajax request -> builds URL -> REST -> jobID -> Results

To do for _new.php:

	 [ ] : Don't want autorun when called from SLiMFinder etc. - want to be able to choose search settings?


### references.php
This currently uses a [Mendeley Group](http://www.mendeley.com/groups/1160411/bioware-server-publications/papers/) but I am not sure quite how the widget is set up and controlled - how many papers (and which ones) are shown?

	[ ] : Can we add a second widget of citations?	
Server setup
============
Issues
------
* Disk space: 2TB on multiple disks + 140GB [?]
	* 10GB partition for OS
	* fills up with log files and errors
* OS is 3-4 months old

Users
-----
* `testing`
* `compass`
* `admin`
* `fergal`
	* SAAMCO server -> source and make files should be in repo (but aren't?)
* `data`

### CM Datasets
Three levels:

* annotated
* predictions
* legacy

NB.

	[ ] : Future is using Django rather than PHP.




