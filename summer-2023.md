#Notes on additional HMM models 

##InterPro HMMS
* Currently could not find a way to get profile HMMs for a specific InterPro entry 
* I could find 55 HMMS by searching transporter HMMS -> good place to start 

###To expand further 
* Instead of doing HMMscan, we can instead use InterPro scan  unfortunately this would be all proteins not just transporters; could do post filtering with the downloaded list of proteins from interpro
      * https://www.biostars.org/p/308228/  they say you can access all the HMMS when downloaded but again, unless they’re named perfectly, I doubt I can pull out transporter HMMS 
      *  Another option is to do directly to member databases and download the ones we want from there

## Classifying proteins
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

##Possible approaches 

 * 1st part would be to use uniport to ensure that we have a references database that has no repeats 

  * Use GO terms to classify what proteins do -> as it’s hierarchical, hopefully there is a level that can give us the type of transporter protein -> this level could be used to classify and create graphs 

### Potential Challenges 
  * Levels don’t seem defined well
  * Many proteins don’t have GO terms or have extremely broad ones (eg membrane)
  * Some go terms are too specific and to get to the higher level must go to quick go and go up the ancestor chart   
    * * GO subsets go exist
    * * Could also load in the unipro IDs and then use GO subsets to filter the proteins if that's easier 

