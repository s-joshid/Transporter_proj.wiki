# Summer 2023 initial 

| week   | goal |
| -------- | ------- |
| 7/17-7/21 | Overall goal <br> Collect Additional HMMS + metadata <br> Steps: <br> explore the member dbs on Interpro starting w/ pfam  <br> record all HMMs corresponding to transporters + respective download URLs down <br> Note all IDs and Identifiers different db HMMs use |
| 7/24 - 7/28 | Overall goal <br> finalize collection script + decide on standardization method <br> Steps: <br> Run test proteins with a couple HMMS from each diff db to see output file format <br> determine best standardization method to classify proteins  |
| 7/31-8/4 | Overall goal <br> create annotation from new set, understand mapping <br> Steps: <br> run annotations <br> Verify ref/annotations are all unique using decided standardization <br> understand mapping process |
| 8/7 - 8/11 | Overall goal <br> map short reads and start plotting abundances <br> Steps: <br> work on mapping scripts <br> IF possible, utilize previous plotting scripts however as new HMMs will not have TC nomenclature, will have to modify according to standardization from week 2|
|8/14 - 8/16| Overall goal <br> Experiment w/ generating as many diff plots as possible w/ mapped short reads <br> Steps: <br> Explore different questions and python features to learn more about this data |
| 8/21 - 8/25 | off |
| 8/28 - 9/1 | Overall goal <br> investigate 1 other dataset collected (eg: Gyre data) and see how to join w/ mapped short reads <br> Steps: <br> spend some time getting to know other datasets and find a way to join data w/ mapped reads & think through how to start plotting & which questions to answer|
| 9/4 - 9/8 | Overall goal: <br> explore more questions and generate plots w/ these new datasets <br> create questions for other data (eg: depth, metabolite) to have on hand for the school year <br> Steps: <br> Generate needed py scripts to plot the questions to explore <br> Spend some time thinking abt next dataset to explore and develop Qs|
| 9/11-9/15 | Overall goal: <br> verify results so far contextually make sense <br> tie up loose ends in code <br> Steps: <br> Might take couple weeks <br> Conduct lit review to verify trends and data of interest make sense in an Npac context <br> Make sure code is reproducible and clean up git plus scripts|

My thoughts: Standardization of HMMS and figuring out how to classify them all might take a week or so longer than I have down; Currently I’m not familiar with the mapping process so would love to hear if this realistic or too rushed

# Summer 2023 revised 
| week   | goal |
| -------- | ------- |
| 7/31 - 8/4 | Overall goal: <br> To get NPac annotated w/ pfam + get InterproScan set up <br> Steps: <br> download all tc mapped pfams and filter through to get the ones we desire <br> Annotate NPac seqs w/ these pfams <br> Think through abt how to compare HMMer & Interproscan <br> Get Interproscan downloaded|
| 8/7-8/11 | Overall goal: <br> Learn and Interpret InterproScan <br> Steps <br> Run Npac proteins with Interpro scan <br> Spend time getting familiar with results & filtering to draw out transporter proteins <br> compare these results to those when using HMMer |
| 8/14 - 8/18 | Overall goal <br> Finish any remaining HMM vs Interpro Scan comparisons <br> Steps: <br> finish up any lingering steps from annotations, understand mapping process  |
| 8/21 - 8/25 | Overall goal: <br> mapping short reads <Steps> Start developing mapping script, explore results of mapping & maybe spend time evaluating what graphs to create & focus on, start plotting if time |
| 8/28 - 9/1 | Overall goal <br> Finish mapping short reads is needed, explore results <br> Steps <br> finish up / run mapping script, start exploring output format and potentially plotting abundance graphs (try & utilize previous plotting scripts); think through any new plots you want to generate |
| 9/4-9/8 | Overall goal <br> explore another dataset <br> Steps: <Spend time getting to know other dataset & see how to join w/ short reads as well as what plots can be generated; start on said plots|
| 9/11 - 9/15 | Overall goal <br> Keep generating plots, develop a roadmap for next quarter, tie up loose ends <br> Steps: <br> Verify that results so far so far make contextual sense- lit review, fix up loose ends in code, clean up git, plan for upcoming quarter |

# Winter 2024 

| Week | Goal |
| -------- | ------- |
| Week 3 | Start annotations: <br> Script translating DNA -> aa seqs 
| Week 4 | learn about next step's big picture (Tanomonical annotations) <br> * read MARFERRET and part C + read part about combining marferrey_ and other ref, want to look at marimicodb |
| Week 5 | run translating DNA --> aa seq script <br> plan out the figures I want to create by end of quarter|
| Week 6 | Fix any bugs if needed from last step <br> annotate translated aa sequences, and run best annotations <br> get familiar with what scripts are needed for taxonomical annotations <br> * # of scripts needed + purpose of each script <br> * Inputs + outputs of each script|
| Week 7 | Debug + run Taxonomical annotations <br> read tara oceans paper| 
| Week 8 | Analyze results of Taxonomical annotations <br> * Verify they make sense contextually & potentially w/ a test set <br> Solidify pipeline so far| 
| Week 9 |if needed, in further detail plan out what plots I hope to see and what Q s I want to answer <br> start on said plots |
| Week 10 | start some analysis on plot created, figure out good stopping pt |
| finals week | Summarize work done this quarter, start planning spring quarter main goals |


# Spring 2024 

| Week | Goal |
| -------- | ------- |
| Week 1 | get all datasets downloaded and the small subsets pulled out (first 1500 lines) <br>
script progress: have TC classification joined to the HMMSearch output, work through calculating gene expression |
| Week 2 | finish gene expression calculation, explore how to incorporate taxonomic data, make a decision if a segmented bar graph is possible w/ taxonomic data, create the first overarching bargraph|
| Week 3 |finish creating overarching bargraph if needed, identify (through lit research) samples of interest and work through pulling out geneIDs that relate back to said samples of interest |
| Week 4 |make gene expression bar and pie charts for each sample of interest <br>
intro section of Salazar paper (first 2 pages)|
| Week 5 | write up descriptions of each figures and analysis about how they relate to understanding nutrient cycling <br>
results and discussions section + conclusions of Salazar paper (10 pages)|
| Week 6 |FLex week incase of bugs and unexpected roadblocks but continue to write up descriptions of each figures and analysis|
| Week 7 | prep for undergrad research symposium- make sure writing is clean and poster is printed| 
| Week 8 |Undergrad research symposium prep + event | 
| Week 9 | clean up any loose ends, continue synthesizing research and cleaning up documentation|
| Week 10 | make sure Git is user-friendly and easy to read for others |
| finals week ||
* Weeks 1-6/7 Would mainly be outputting analysis and visualization on data
* add reading the salazar paper and be ready to discuss: develop reading schedule by section into timeline
* sketch out poster, all the inputs and outputs of each figure
* add a deadline for each figure for each schedule 
* build a schedule around this and slack
* slack lab hours
