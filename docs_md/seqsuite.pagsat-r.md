# PAGSAT R Summary

> Based of V2.0.1

## pagsat.R

The main PAGSAT R script:

1. Calls `pagsat-setup`.
2. Calls `rje_genomics.r`.
3. Calls `pagsat-methods.R`.
4. Generates the following plots
	* Ref `covplot.CHR.png`
		- chromPlot(covplotdb[["Reference"]],chrname,minlablen=settings$minloclen)
		- featurePlot(covplotdb[["Reference"]],ftdb,chrname)
		- mapdb[mapdb$Chrom==chrid,]
  		- localChromPlot(locdb,chrname,hitlist[1:hitx],ctype=paste("top",settings$topcontigs))
		- chromDifPlot(covplotdb[["Reference"]],chrname)
	* Ref `assembly.CHR.png`
		- mapdb[mapdb$Chrom==chrid,]
		- chromPlot(covplotdb[["RefSnap"]],chrname,minlablen=settings$minloclen,recdata=FALSE)
		- featurePlot(covplotdb[["Reference"]],ftdb,chrname)
		- chromosomeMap(rseqdb,uniqdb,ftdb,chromlist=c(chrname),pureplot = TRUE)
		- localChromPlot(uniqdb,chrname,hitlist,ctype=paste("top",settings$topcontigs))
	* Assembly `assembly.CTG.png`.
		- chromPlot(covplotdb[["Assembly"]],chrname,minlablen=settings$minloclen,recdata=FALSE)
		- chromDepthPlot(depthdb[["Assembly"]],chrname,medianx)
		- as.character(mapdb[mapdb$Qry==chrname,]$Chrom))
		- locdata = asslocdb  #-># locdb[["RecAss"]]
		- locAlnDepthPlot(chrname,hitlist,locdata,ctype="Assembly")
		- localChromPlot(locdata,chrname,hitlist,ctype="Assembly")



## pagsat-setup.R

Data tables loaded:






---
# More pagsat.R

### ~ Generate multipanel plots of top gene/protein hits for each reference chromosome ~~~~~~~~~~~~~ ###
if(settings$genesummary){
  for(chrname in levels(covplotdb[["Reference"]]$Qry)){
    pngfile=paste(settings$pngbase,"genehits",chrname,"png",sep=".")
    #CairoPNG(filename=pngfile, width=pwidth, height=pheight, pointsize=12)
    png(filename=pngfile, width=settings$pngwidth, height=settings$pngheight, units = "px", pointsize=settings$pointsize)
    panels = c(rep(1,7),rep(2,4),rep(3,6))
    layout(matrix(panels,byrow=TRUE,nrow=length(panels)))
    par(mar=c(2,6,2,1))
    chromGenesPlot(covplotdb[["Reference"]],genedb,protdb,chrname,ctype="Chromosome")
    featurePlot(covplotdb[["Reference"]],ftdb,chrname)
    chrid = strsplit(chrname,"_")[[1]][1]
    hitlist = levels(as.factor(as.vector(genedb[genedb$Chrom==chrid & genedb$Synteny != "Orphan",]$Hit)))
    par(mar=c(5,6,2,1))
    localChromPlot(locdb,chrname,hitlist,ctype="GeneHit")
    dev.off()
  }
}
  
### ~ Generate multipanel plots for each assembled contig ~~~~~~~~~~~~~ ###
for(contig in levels(covplotdb[["Assembly"]]$Qry)){
  pngfile=paste(settings$pngbase,"covplot",contig,"png",sep=".")
  #CairoPNG(filename=pngfile, width=pwidth, height=pheight, pointsize=12)
  png(filename=pngfile, width=settings$pngwidth, height=settings$pngheight, units = "px", pointsize=settings$pointsize)
  par(mar=c(2,6,2,1))
  #panels = c(1,1,1,2,2,2,3,3,1,1,1,2,2,2,4,4,1,1,1,2,2,2,5,5,1,1,1,2,2,2,6,6)
  #layout(matrix(panels,byrow=FALSE,nrow=8))
  panels = c(1,2,3,1,2,4,1,2,5,1,2,6)
  layout(matrix(panels,byrow=FALSE,nrow=3))
  chromPlot(covplotdb[["Assembly"]],contig,ctype="Contig")
  localContigPlot(covplotdb[["Assembly"]],locdb,contig)
  # Generate dotplots versus best matching chromosomes.
  #!# Might want to re-output and use the dircov table from PAGSAT to sort by Unique coverage, not total?
  #i# By sorting rest by total coverage, get good sense of repeats but not necessarily translocations.
  covsum = c()
  for(chrname in levels(locdb$Qry)){
    sdata = locdb[locdb$Qry==chrname & locdb$Hit==contig,]
    covsum = c(covsum,sum(sdata$Length))
  }
  (covsum)
  (covlist = levels(locdb$Qry)[order(covsum,decreasing=TRUE)])
  if(length(covlist)>4){ covlist = covlist[1:4] }

  # Make sure mapped csome is in here
  mapcontigs = mapdb[mapdb$Qry==contig,]
  (chridlist = as.character(mapcontigs$Chrom[order(mapcontigs$Unique,decreasing=TRUE)]))
  hitlist = c()
  for(chrid in chridlist){ hitlist = c(hitlist,seqData(chrid,"Name","Chrom","Reference")) }
  (hitlist)
      
  if(length(hitlist)>4){ hitlist = hitlist[1:4] }
  if(length(hitlist)<1){ hitlist = covlist[1:4] }
  i = 0
  while(length(hitlist)<length(covlist)){
    i = i + 1
    addme = TRUE
    for(j in 1:length(hitlist)){
      if(hitlist[j] == covlist[i]){ addme = FALSE }
    }
    if(addme){ hitlist = c(hitlist,covlist[i]) } 
  }
  
  par(mar=c(5,6,1,1))
  for(chrname in hitlist){  # Have chrom as Query otherwise need to reverse Qry/Hit(Sbj) data - also allows alignments of contig
    if(dim(locdb[locdb$Qry==chrname & locdb$Hit==contig,])[1] > 0){
      dotplot(locdb,chrname,contig,qlen=max(covplotdb[["Reference"]][covplotdb[["Reference"]]$Qry==chrname,]$Pos),hlen=max(covplotdb[["Assembly"]][covplotdb[["Assembly"]]$Qry==contig,]$Pos),pcol=pcol,minfrag=settings$minloclen)      
    }else{
      plot(c(1,2),c(1,2),type="n",xlab="-",ylab="-",axes=TRUE,ann=TRUE,mar=c(0,1,4,1))      
    }    
  }
  dev.off()
}

############# ::: SUMMARY DATA CODE ::: ##################

## ~ SUMMARY DATA ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ ##

## ~ Two-panel plot of overal summary and chromosome coverage and contig coverage ~ ##
pngfile=paste(settings$pngbase,"summary","png",sep=".")
#CairoPNG(filename=pngfile, width=pwidth, height=pheight, pointsize=12)
png(filename=pngfile, width=settings$pngwidth, height=settings$pngheight, units = "px", pointsize=settings$pointsize)
panels = c(rep(1,3),rep(2,5))
layout(matrix(panels,byrow=TRUE,nrow=length(panels)))
par(mar=c(5,6,1,1))
summGraph(summdb)
chromosomeMap(rseqdb,locdb,ftdb,gtype="Reference")
dev.off()


## ~ Plot contig coverage ~ ##
apngheight = settings$pngheight
apointsize = settings$pointsize
cnum = dim(aseqdb)[1]
if(as.integer(cnum/25) > as.integer(cnum/30)){
  cnum = min(dim(aseqdb)[1],30)
}else{
  cnum = min(dim(aseqdb)[1],25)
}
if(cnum > 50){
  apngheight = 2 * apngheight 
  apointsize = 0.5 * apointsize * cnum / 50
}else{
  if(cnum > 25){
    apngheight = cnum * apngheight / 25  
    apointsize = apointsize * 0.8
  }
}

## Will need multiple plots if too many contigs
if(cnum < dim(aseqdb)[1]){
  nplot = as.integer(dim(aseqdb)[1]/cnum) + 1
  (chrnames = aseqdb[order(aseqdb$Length,decreasing=TRUE),]$Qry)
  for(i in 1:nplot){
    cx = 1 + (cnum * (i - 1))
    cy = min(cnum * i,dim(aseqdb)[1])
    pngfile=paste(settings$pngbase,"assembly",i,"png",sep=".")
    png(filename=pngfile, width=settings$pngwidth, height=apngheight, units = "px", pointsize=apointsize)
    par(mar=c(5,6,1,1))
    chromosomeMap(aseqdb,locdb,ftdb,gtype="Assembly",chromlist=chrnames[cx:cy])
    dev.off()
  }    
}else{  
  pngfile=paste(settings$pngbase,"assembly","png",sep=".")
  png(filename=pngfile, width=settings$pngwidth, height=apngheight, units = "px", pointsize=apointsize)
  par(mar=c(5,6,1,1))
  chromosomeMap(aseqdb,locdb,ftdb,gtype="Assembly")
  dev.off()
}
```
