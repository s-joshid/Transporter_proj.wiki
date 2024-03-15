# 2/1 meeting
##
updates <br>
###
worked on script this week to translate DNA into amino acid sequences 
unable to upload due to a previous push that accidently included .sif files: blocking current push 
worked on planning out desired [plots](https://github.com/s-joshid/Transporter_proj/wiki/Project-Overview#abundance-graph-think-through)
## 
Notes <br>
###

# 2/8 meeting
###
need to revise timeline <br>
a couple questions about abstract 

## 
Notes 

# 2/15
###
Currently annotations are running, once they finish I will run best annotation script
working through taxonomical annotations, eight now I am getting marferret downloaded

###
Notes 
start adding more coding details in here, so that you have scratch work and can refer back to it

- 2,200 hmm profiles have ran but there are 21,100 HMMs total so it makes more sense to pull the pfams that are transporters out and then rerun bc we're only 10% through so would take 3 weeks 
- command used to count progress:
`tail -n +4 HMMSearch_taraOceans.domblout.tab | tr -s ' ' | cut -d ' ' -f 5 | sort -u | wc -l`
- Command used to see how many profiles were in combined tc+pfam: 
`singularity exec --no-home --bind .:/proj ./containers/hmmer.sif hmmstat ./data/pfam_tcdoms_hmms | wc -l`
- use checks and count how many pfams you pull out and if that matches the mapping file 
- look into hmmfetch to pull out these pfams
-copy things over in multiple commits 

Undergrad research symposium notes 
- get rid of general statements like "still much left to be discovered" replace with specifics to your use case 
- one step close - replace with actual contribution like how can transcriptomics can inform us of this 
- "These proteins" --> transporters 
- oceanic transcript samples 
- Why transporters and not other types of proteins 
- be specific, allows us to quantify transporter abundances which allows us to infer  

# 2/29 
##
Process
###
Annotating with HMM notes
.ipynb code to create text-file [here](https://colab.research.google.com/drive/1T2r08dvw0dGsv_s5mA_AliPJrXMfifUs)
<br>
code to format key file to include the 2 decimals in the accession ID in the hmm file (indicates version)
<br> 
`grep -wf ./unique_mapped_pfamIDS.csv ./pfams/Pfam-A.hmm | grep -w "^ACC" > formatted_unique_mapped_pfamIDS.txt`
<br>
 `sed 's/ACC\s*//g' ./formatted_unique_mapped_pfamIDS.txt > final_format_mapped_pfamIDS.txt`
- counting lines this file: 1342 <br>
- lines counted in csv from ipynb script: 1354 <br>
- a note, this means there are 1352 unique pfams bc 1st entry is a 0 and last entry in file is TesT
- HMM fetch command used: `singularity exec --no-home --bind .:/npac_transporters ./containers/hmmer.sif hmmfetch -f ./data/pfams/Pfam-A.hmm ./data/final_format_mapped_pfamIDS.txt > ./data/transporterPfams.hmm` <br>
- HMM press command: `singularity exec --no-home --bind .:/npac-transporter ./containers/hmmer.sif hmmpress ./data/transporterPfams.hmm` <br>
- HMMSearch -> changed HMM variable in hmm_annotations.sh to transporterPfams.hmm and ran <br>
- annotations started: 2/27 11:30 PM <br>
- checking at 2/29 12:00 AM, they have finished <br>
Running best annotations script <br>
- have to install py.sif `singularity build --fakeroot py.sif Singularity`
- running into issues here
##
Notes
###
- Pull out the file with the 1342 IDs and compare to the 1352 to see which 10 exactly are missing to make a judgement call 
- once this is made we can press w/ tc HMMS and annotate again
Commands to see which 10 are not pulled out: 
`cut -d . -f 1 ./final_format_mapped_pfamIDS.txt | sort >> found-hmms.txt`
`sort ./unique_mapped_pfamIDS.csv >> wanted-hmms.txt`
`comm -23 wanted-hmms.txt found-hmms.txt`
Findings: <br>
- Pfams removed: <br>
PF04401 <br>
PF04600 <br>
PF08802 <br>
PF09315 <br>
PF09433 <br>
PF10526 <br>
PF10582 <br>
PF12003 <br>
PF12082 <br>
PF12370 <br>
Conclusion: <br>
- These pfams are obsolete which is why they aren't in the Pfam.HMM file so we can proceed with annotations <br>
For next week: <br>
- combine HMMS 
- run annotations
- run best annotations
- use tax annot data from tara and start generating figures

# 3/6 
##
Combining HMMS <br>
`cat ./tcDoms/tcDomsGlobal/tcDoms.hmm transporterPfams.hmm > transporterPfams_tcDoms` 
Hmmpress  <br>
`singularity exec --no-home --bind .:/npac-transporter ./containers/hmmer.sif hmmpress ./data/transporterPfams_tcDoms`
Running annotations <br> 
changed HMM variable in hmm_annotations.sh to transporterPfams_tcDoms.hmm and ran 
using the following command <br>
`tail -n +4 HMMSearch_taraOceans.domblout.tab | tr -s ' ' | cut -d ' ' -f 5 | sort -u | wc -l` <br>
we see that there are 1707 lines, file contains # and .domblout as a line and out limit is 1342 + 364 = 1706 so we are under that <br>
command to run best annotations: <br>
`singularity exec --no-home --bind .:/Transporter_proj ./containers/py.sif ./analyses/4-function/best_annotation.py ./data/HMMSearch_taraOceans.domblout.tab ./data/custom_mapping.csv ./data/Best_Annotations_taraOceans.csv`
annotations ran within the day <br>
`wc -l Best_Annotations_taraOceans.csv` shows there are 6,508,696 genes
`` : 46775155 total non-redundant ref genes from Tara source file
# 3/15
- percentage of proteins annotated using HMMS over summer: 11.5% annotated 
- how that compares to this rate: 13.9% annotated
- in paper on tara find how (if) transcriptomics data was normalized:
The metagenomics and metatranscriptomics profiles were normalized relative to the cell numbers in the sample by dividing the gene abundances by the median abundance of 10 universal single-copy phylogenetic marker genes. These genes were chosen because they represent constitutively expressed housekeeping genes across many conditions. Due to this the normalized metagenomic abundances can be interpreted as the per-cell # of gene copies of a given functional group and the metatranscriptomics normalized abundances can be thought of as the relative per-cell transcripts of a given functional group. These were then converted to integer counts using a pseudo-count and corrected using variance-stabilizing transformation. The resulting values can be interpreted as # of genes/transcripts per cell. The gene expression profiles representing the relative number of transcripts per gene copy correspond to the ratio between metagenomic and metatranscriptomics composition profiles. As these were log-transformed the expression profiles are computed as the difference between the log2-transformed metatranscriptomics profiles and the log2-transformed metagenomics ones.
