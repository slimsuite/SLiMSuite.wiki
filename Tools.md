# Main SLiMSuite tools

* **CompariMotif.** A unique motif-motif comparison tool for identifying similar SLiMs. Used for clustering results of predictions and identifying known motifs.
* **GABLAM.** BLAST-based protein similarity scoring and clustering. Used for (Q)SLiMFinder and SLiMProb adjustments for evolutionary relationships.
* **GOPHER.** Automated orthologue prediction and alignment algorithm. Used for conservation-based masking ((Q)SLiMFinder/SLiMProb) and prediction (SLiMPrints).
* **QSLiMFinder.** Query-based variant of SLiMFinder with increased sensitivity and specificity, ideal for SLiM discovery from host-pathogen interactions or where at least one interaction is established experimentally.
* **SLiMFarmer.** SLiMSuite wrapper for multi-threaded batch processing.
* **SLiMFinder.** The first de novo SLiM prediction based on a statistical model of over-represented motifs in unrelated proteins. Repeatedly achieves the greatest specificity in benchmarking.
* **SLiMMaker.** A simple tool for converting aligned peptides or SLiM occurrences into a regular expression motif.
* **SLiMParser.** SLiMSuite wrapper for generating and retrieving SLiMSuite REST server jobs.
* **SLiMProb.** Unique tool providing biological context (disorder & conservation) for searches of pre-defined SLiMs along with under- and over-representation statistics, correcting for evolutionary relationships. Formerly called SLiMSearch 1.x but renamed to avoid confusion with SLiMSearch2.

NB. This list is currently incomplete.
