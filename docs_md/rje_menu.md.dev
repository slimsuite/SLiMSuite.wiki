Using RJE_Menu
==============

The menu is called using the following method call:

	rje_menu.menu(callobj,headtext='',menulist=[],choicetext='Please select:',changecase=True,default=False)
	
The key method parameters are:

    >> callobj:Object for which attributes are to be read and altered. Also controls interactivity and log.
    >> headtext:str [''] = Introductory text for menu system.
    >> menulist:list [] = List of menu item tuples (edit code,description,optiontype,optionkey)
        - e.g. ('0','Sequence file','info','Name') would edit callobj.info['Name'])
        - If optiontype == 'return' then menu will return the value given in optionkey
        - If optiontype == '' then description will be printed as a breaker
        - If optiontype == 'infile' then callobj.info['Name'] would be changed using rje.getFileName(mustexist=True)
        - If optiontype == 'outfile' then callobj.info['Name'] would be changed using rje.getFileName(confirm=True)
        - If optiontype == 'showtext' then optionkey should contain text to be printed with verbose
        - If optiontype == 'addcmd' then commands can be added.
    >> choicetext:str ['Please select:'] = Text to display for choice option
    >> changecase:boolean [True] = change all choices and codes to upper text 

This method will return either an `optionkey` value from the `menulist` tuples, or `True`, enabling use of a `while` loop. Note that if the `optiontype` is a recognised `callobj` attribute type, this will be edited in place. If cancelled, it will return the `default` value (`''`). By default, all `optionkey` values will be returned as uppercase. Use `changecase=False` to alter this.

Menu Setup
----------
There are two main elements that need to be set up prior to menu use:

* `headtext` gives the introductory text for the menu. This will be places in a `#` box at the start of each menu round.
* `menulist` contains the actual menu items to provide. This consists of a list of tuples to be given in order of appearance. The elements of these tuples are:
	* `edit code` = What the user will enter.
	* `description` = Text to provide with option.
	* `optiontype` = Either a `callobj` attribute type to change, or:
		- `showtext` = print only - does not do anything if selected.
		- `addcmd` = adds commands to `callobj`.
		- `return` = basic menu option that returns the `optionkey`.
        - `''` then description will be printed as a breaker.
        - `infile` or `outfile` sets `self.str[optionkey]`.
	* `optionkey` = Either the key for the `callobj` attribute, or the value to return if `return`.


Executing the Menu
------------------
The menu is then best executed in the form:

	choice = rje_menu.menu(callobj,headtext='',menulist=[],choicetext='Please select:',changecase=True,default=False)
	while choice:
		<code to process specific choices>
		choice = rje_menu.menu(callobj,headtext='',menulist=[],choicetext='Please select:',changecase=True,default=False)

Submenus could similarly be looped within choices.

