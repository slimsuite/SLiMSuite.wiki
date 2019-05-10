# SLiMSuiteWiki
This repo is for development of the [SLiMSuite Git repository wiki](https://github.com/slimsuite/SLiMSuite/wiki). 
Currently, the `master` branch of the local repo (`~/Dropbox/code/SLiMSuite.wiki/`) is set up to track <https://github.com/slimsuite/SLiMSuite.wiki.git> and the `dev` branch is setup to track the `master` branch of <https://github.com/slimsuite/SLiMSuiteWiki>. The basic idea is to work on the dev branch through this repo and then push across the desired changes to the live wiki.

The main Wiki front page is actually [Home](./Home.md).

## Page links
**NOTE:** When using *relative* path links to link between pages in markdown on the git repo, you need to decide whether you want it to work in the main git repo, or the wiki.

The following [Home](./Home.md) link works in the main repo:

    [Home](./Home.md)
    
Whereas the  following [Home](./Home) link works in the wiki:

    [Home](./Home)
