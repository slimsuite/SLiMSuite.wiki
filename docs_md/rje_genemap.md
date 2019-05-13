rje_genemap
===========

**Note.** `rje_genemap.py` has been superceded by `rje_xref.py`. Not all functions have currently been transferred (as of 6/1/14) and code still uses `GeneMap` objects but these should be switched to `XRef` and any missing functions added here in place of `rje_genemap.py`.

## Old Text....

`rje_genemap.py` is the main gene/protein identifier mapping module at present. In time, it's special functions should be incorporated into `rje_xref.py`. These two modules should replace all the mapping code from `rje_hprd.py` and `rje_genecards.py`.

Whereas `XRef` is based on `rje_db` tables, `GeneMap` is based on special dictionaries and lists to enable processing of complex many-to-many mappings:

```
    List:list
    - Approved = Full list of Approved HGNC gene symbols (from HGNC) to avoid over-zealous alias mapping
    - KeyID = List of KeyIDs from original data, i.e. not promoted from TempData []

    Dict:dictionary
    - Alias = Dictionary of {Alias:["Better" Aliases]}
    - BestMap = Dictionary of {id:self.bestMap(id)} to save time during many bestMap() calls
    - Data = Main data dictionary for KeyIDs
    - GeneMap = Dictionary of successful gene mappings to accelerate Alias mapping {Alias:[KeyIDs]}
    - Redundancy = Dictionary of {BestID:[AltIDs]} generated from bestMap() method
    - TempData = Temporary dictionary during data processing. Uses best Alias at time for key.
```

!!! THIS IS REALLY MESSY AND HEAD-WRECKING. START AGAIN WITH `XREF` !!!




```
    def addData(self,id,data,overwrite=False):  ### Adds data to self.dict
        '''
        Adds data to self.dict.
        >> id:str = ID to be used for dictionary key. If missing, will try to extract from data using self.list['XRef']
        >> data:dict = Data read in as dictionary for ID
        >> overwrite:bool [False] = Whether to overwrite existing data.
        '''
        try:### ~ [0] ~ Setup ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            if self.info['KeyID'] in data and data[self.info['KeyID']].upper() in badalias: data.pop(self.info['KeyID'])
            if id and id in self.dict['Alias']:
                klist = self.getKeyID(id)
                #x#self.deBug('%s already mapped to %s' % (id,klist))
            elif self.info['KeyID'] in data: klist = [data[self.info['KeyID']].upper()]
            else: klist = []
            for appkey in ['Symbol','Approved Symbol']:
                if appkey in data and data[appkey] not in self.list['Approved']: self.list['Approved'].append(data[appkey])
            ## ~ [0a] ~ Get ID ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            if not id:
                for x in self.list['XRef']:
                    if x in data and data[x]:
                        id = data[x]
                        break
            #!# Add looking for id in known aliases mapping to KeyID and getting k #!#
            if not klist:
                if id in self.dict['Data']: klist = [id]
                elif id not in self.dict['TempData']: klist = self.getKeyID(id)     # Speed things up at his stage
            
            ### ~ [1] ~ Look for KeyID and update Data dictionary ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            for k in klist:
                ## ~ [1a] ~ Add aliases ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##                
                if id and k != id.upper(): self.addAlias(k,id)
                try: 
                    if data['Entrez']: self.addAlias(k,'LOC%s' % (data['Entrez']))
                except: pass
                for x in self.list['XRef']:
                    if x in data and data[x]:
                        if x in ['Entrez','OMIM','HGNC','HPRD','MGI']: self.addAlias(k,'%s%s' % (x,data[x]))
                        elif ',' in data[x]:
                            for alias in string.split(data[x],','): self.addAlias(id,alias)
                        else: self.addAlias(k,data[x])
                ## ~ [1b] ~ Update data ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
                if k not in self.list['KeyID']: self.list['KeyID'].append(k)
                if k not in self.dict['Data']:
                    if k in self.dict['TempData']: self.dict['Data'][k] = self.dict['TempData'].pop(k)
                    else: self.dict['Data'][k] = {}
                self.dict['Data'][k] = rje.combineDict(self.dict['Data'][k],data,overwrite=overwrite)
            if klist: return

            ### ~ [2] ~ Update Temporary Dictionary ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ###
            if not id: return self.log.errorLog('Failure to get gene identifier from data dictionary: %s' % (data),printerror=False)
            id = id.upper()
            ## ~ [2a] ~ Add aliases ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            try:
                if data['Entrez']: self.addAlias('LOC%s' % (data['Entrez']),id)
            except: pass
            for x in self.list['XRef']:
                if x in data and data[x]:
                    if x in ['Entrez','OMIM','HGNC','HPRD','MGI']: self.addAlias(id,'%s%s' % (x,data[x]))
                    elif ',' in data[x]:
                        for alias in string.split(data[x],','): self.addAlias(id,alias)
                    else: self.addAlias(id,data[x])
            ## ~ [2b] ~ Update data ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##
            if id not in self.dict['TempData']: self.dict['TempData'][id] = {}
            self.dict['TempData'][id] = rje.combineDict(self.dict['TempData'][id],data,overwrite=overwrite)
        except: self.log.errorLog(rje_zen.Zen().wisdom())
```