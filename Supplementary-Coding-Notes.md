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
    * Columns: Gene_ID, HMM_ID
* TARA Metatranscriptomic gene profiles
    * [OM-RGC_v2_gene_profile_metaT.tsv](https://www.ocean-microbiome.org/)
    * Columns: OM-RGC_ID, SampleID_1, SampleID_2, ... SampleID_N
    * Values are normalized Abundances
* TARA Ocean Microbial Reference Catalog v2
    * [OM-RGC_v2.tsv](https://www.ocean-microbiome.org/)
    * Columns: Gene_ID, OM-RGC_ID, Domain, Phylum, Class, Order, Family, Genus, Species, Strain, sequence

### Output
1. Main Abundance Table with the following headers:

|HMM_ID|OM-RGC_ID|SampleID|Abundance|
|---|---|---|---|

2. Transporter Metadata Table (custom mapping file)

|HMM_ID|class_|subclass|family|subfamily|substrate|
|---|---|---|---|---|---|

3. Taxon Metadata Table

|GeneID|Domain|Phylum|Class|Order|Family|Genus|Species|Strain|
|---|---|---|---|---|---|---|---|---|

4. Sample Metadata Table ([Salazar_et_al_2019_Suppl_Info.xlsx](https://zenodo.org/records/3539258))

|SampleID|Latitude|Longitude|Depth|...|
|---|---|---|---|---|

### Procedure

**Join everything on smallest file: `Best_Annotations_taraOceans.csv`**
1. Join taxonomical annotations onto `transcript-abundance-main-table.tsv`
    1. Filter `OM-RGC_v2.tsv` using Gene_ID values (target_name) in `Best_Annotations_taraOceans.csv`
    1. Join the following columns onto `HMMSearch_taraOceans_tcDoms.domblout.tab`: Gene_ID, OM-RGC_ID
1. Join abundance profiles onto `transcript-abundance-main-table.tsv`
    1. Filter `OM-RGC_v2_gene_profile_metaT.tsv` using OM-RGC_ID in `transcript-abundance-main-table.tsv`
    1. Join all columns of filtered `OM-RGC_v2_gene_profile_metaT.tsv` table onto `transcript-abundance-main-table.tsv` using OM-RGC_ID as key
    1. Melt `transcript-abundance-main-table.tsv` using HMM_ID, OM-RGC_ID, SampleID as indices, and naming values 'Abundance'



