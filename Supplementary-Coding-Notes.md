# Concatinating diff pfam HMM profiles for HMMsearch 
###
1st : download all pfams
2nd : * use hmmfetch command to retrieve hmm profiles, then build own profile database w hmmpress 
      * With –f flag you can do the command hmmfetch -f  --index [PfamFileName.hmm] keyfile.txt
      * To create profile dbs can concat them (cat [file 1] [file 2] [file3] > dbName)
      * hmmpress [dbName]
      * hmm search/scan as usual 
