# Concatenating diff pfam HMM profiles for HMMsearch 
###
1st : <br>
  * download all pfams <br>

2nd : <br>
  * use hmmfetch command to retrieve hmm profiles, then build own profile database w hmmpress 
  * With –f flag you can do the command hmmfetch -f  --index [PfamFileName.hmm] keyfile.txt
  * To create profile dbs can concat them (cat [file 1] [file 2] [file3] > dbName)
  * hmmpress [dbName]
  * hmm search/scan as usual 

# Translating from DNA --> aa seqs
##
HMMER esl --translate
###
seems to be the only way HMMER can translate DNA seqs. They do perform all 6 reading frames and if they result in aa seq of length > 20 the open reading frame is then outputted. The method in slack is also doing 6 but mentioned we would do 1 (bc DNA seqs are preprocessed so we know there is only 1 valid reading frame)
Nhmmr also does not seem viable because we would then be using dfam not pfam
##
best Approach
###
utilizing translate script provided through MarFERRET
this uses [transeq](https://emboss.sourceforge.net/apps/release/6.6/emboss/apps/transeq.html) from the emboss 


## Assembling transporter expression main table

### Inputs
* Output from transporter annotation pipeline: `HMMSearch_taraOceans_tcDoms.domblout.tab`
    * Columns: Gene_ID, HMM_ID, class_, subclass, family, subfamily, substrate, gene_exp

### Output
Table with the following headers:

|Transporter_ID|TaxonID|SampleID|Abundance|
|---|---|---|---|
