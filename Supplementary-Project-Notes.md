# Notes on formatting of HMMSearch w/ TcDoms results 
 - HMMSearch has target name first and then query name 
 - HMMER doc recommends parsing based on space-delimited fields 
 - See pg 70/227 on HMMER user guide for more information
 - Dombtblout: each line is a domain  NOT A PROTEIN... rather a functional/structural unit within a protein; can be proteins but usually are not  does this mean we have domain sequences that correspond to a certain protein but not necessarily proteins? Feel like that would affect abundance… 
 - Target name is in TC format 
     *  As per tcDoms site TC# is normally in V.W.X.Y.Z. format
	 * V: # corresponding to transporter class (eg channel, carrier, etc)
	 * W: letter corresponding to transporter subclass  more specific than transporter class (Eg: 1: Channel/pore  1.I: membrane-bounded channel) 
	 * X: # corresponding to transporter family (sometimes superfamily) (eg 1.I: membrane bounded  1.I.1 : Nuclear pore complex family)
	 * Y: # corresponding to subfamily of transporter 
	 * Z: # corresponding to substate or substrate range 
- Tlen: length of target profile residues 
- Qlen: length of query sequence residues 
- #: domains number (1…n dom)
- Of: total num of domains reported in sequence (ndom)

# Notes on additional HMM models 

## InterPro HMMS
###
* Currently could not find a way to get profile HMMs for a specific InterPro entry 
* I could find 55 HMMS by searching transporter HMMS -> good place to start 

## To expand further 
###
  * Instead of doing HMMscan, we can instead use InterPro scan, unfortunately this would be all proteins not just transporters
     * could do post filtering with the downloaded list of proteins from interpro
    * https://www.biostars.org/p/308228/  they say you can access all the HMMS when downloaded but again, unless they’re named perfectly, I doubt I can pull out transporter HMMS 
    *  Another option is to do directly to member databases and download the ones we want from there

## Classifying proteins
###
      * TSV for searched proteins includes Accession, Name, Source, DB, Type, Integrated, GO terms 
      * Site also has InterPro mapping to GO terms, mapping to UniPro, and PBD

## Matching to TcDoms in some way

1. Go Terms 
     * a. Possible bc TSV file includes all go terms of all the TcDoms protein 
     * b. Not unique so not sure if this is something we want to use to connect tcdoms and 
      interpro

2. PBD
     * a. Not plausible to use for a unique DB of references, if going off TSV downloaded 
      file from InterPro, same as GO, it’s not unique 
     * b. Used for visualizing structure, but we want to focus on function

3. PFAM 
     * a. Would not include interPro proteins from other sources
     * b. Possible bc TSV file included PFAM ID if any 

4. TcDoms -> Unipro 
     might be best option as it’s a one-to-one match and Interpro also maps to unipro

## Possible approaches 

  * 1st part would be to use uniport to ensure that we have a references database that has no repeats 

  * Use GO terms to classify what proteins do -> as it’s hierarchical, hopefully there is a level that can give us the type of transporter protein -> this level could be used to classify and create graphs 

### Potential Challenges 
  * Levels don’t seem defined well
  * Many proteins don’t have GO terms or have extremely broad ones (eg membrane)
  * Some go terms are too specific and to get to the higher level must go to quick go and go up the ancestor chart   
    * * GO subsets go exist
    * * Could also load in the unipro IDs and then use GO subsets to filter the proteins if that's easier 

# Additional Notes on Interpro
###
big database that combine member databases into one

### Member DB sources 
(https://www.ebi.ac.uk/interpro/) 
* CATH-Gene3D :  protein fams + domain architectures in complete genomes; based at University College, London, UK
* CDD: collection of multiple annotated sequence alignment models for ancient domains and full-length proteins; includes NCBI mod4els, and domain models from several external source databases
* HAMAP: profiles manually created by expert curators; based at Swiss institute of bioinformatics (SIB)
* NCBIfam: collection of protein families including multiple sequence alignment, HMMS, and annotation; includes TIGRFAM models; maintained at NCBI (national center for bioinfo)
* PANTHER: protein fam collection subdivided into functionally related subfamilies; using human experts; HMMs built for each fam + subfam; based at USC
* Pfam: large collection of multiple sequence alignments + HMMS covering many common protein domains; at EMBL-EBI, UK
* PIRSF: protein classification system w multiple sequence diversity levels form super to sub-families; at Protein Information Resource, Georgetown University med center
* Prints: compendium of protein fingerprints, U of Manchester 
* PROSITE profiles & patterns: db of protein families and domains that help reliably identify a new sequence to a known protein family; at SIB 
* SFLD: hierarchical classification of enzymes that relates specific sequence-structure features to specific chemical capabilities 
* SMART: allows identification & annotation of genetically mobile domains and analysis of domain architecture; at EMBL Germany 
* SUPERFAMILY: library of profile hidden HMMS representing proteins of known structure, library based on SCOP classification; based on university of Bristol 

### Possible Issues
* Each db seems to have a diff protein classification nomenclature 
* Tcdoms standard not applicable here

# Which software is best for accurately drawing out transporter proteins?
## How we define best 
###
They accurately return the greatest number of transporter proteins
## how do we ensure accuracy 
###
Both have e-scores in their outputs but interpro does have a disclaimer that e-values are specific to each member db so cannot be compared directly (might be an issue in our annotation process) and other output it as a part of their results but there are using other measures to filter so in Interpro’s eyes a match in the output is a match
##
My plan 
###
standardize the e-vals in Interproscan outputs and then use these values to pick the best annotation for each protein. From here we can annotate as normal and see which one gives us the bigger reference db

## How to ensure only Transporters

###
HMMer: We limit the HMMS models used to only transporters eg: pfams mapped to tcdoms, and tcDoms HMMS
Interpro: We would have to filter the results obtained As of how that’s looking like it would be through GO terms (need to switch on with apropate flag) (eg transmembrane  transporter)


## Short-term plan for Interpro Vs TcDoms 
+ Have go terms and abundances on a csv; could cut abundances off at 100 or more and research those GO terms to see what information and specificity we’re obtaining, compare this to the tcDoms where we know we have at least down to the subclass for most 
+ Compare # proteins annotated by GO terms and ballpark # w useful go terms 
+ Compare these to # annotated w TCDoms 
##
TCdoms vs Pfams? 
+ Did start on this but ended up switching to Interpro analysis. 
+ The mapping got us back to family and subclass but any more specific is a bit complicated 
+ Left off graphing these abundances w/ poetry 


