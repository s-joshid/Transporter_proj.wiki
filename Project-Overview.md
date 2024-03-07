# Questions to explore NPac data set 

## Q1: Which type of transporter proteins are the most abundant?

##
Possible Approach/s: <br>
###
Once data is loaded into python, parse the file into the fields. Then parse target name by “.” Which would allow us to get V, w, x, y, & z alone. To get the transporter class abundance we can set 9 int counter (1 for each transporter class) and then iterate through the array of the V values (would have to convert from string to int) and append the corresponding int counter. From here we can make the int counters into an array and plot them. We can also parse on W and do the same int array and iteration process and plot to see the subclasses absence we have and then do the same process again for X but not sure it’s worth graphing X.

##
Expected Results: <br>

[[https://github.com/s-joshid/Transporter_proj/blob/main/projNotes/spring2023/Picture1.png]]

##
Expected Problems: <br>
##
This part I feel like the problems would be figuring out python packages and learning to best visualize this data with bar graphs in python

## Q2: Which substrate has the most transporters specified for it?  

##
Possible approach: <br>
###
Parse the Target name on “.” And then make an int array and iterate through it and append to the corresponding int as we count each z-value. Then graph this array (col 1 is the Z value, col2 is amt of proteins in NPac)

##
Expected Results: <br> 

[[https://github.com/s-joshid/Transporter_proj/blob/main/projNotes/spring2023/Picture2.png]]

##
Expected Problems: <br>
###
Not enough research on transporters, so many will have uncategorized/unknown results. Distinction of substrate group vs substrate might have to be made. Also, different proteins might have different confidence levels for substrate specificity (eg some are experimentally verified while others are speculated) 

## Q3: How does transporter abundance change with depth &/or location?

##
Possible approach: <br>
###
need location or depth stamps for each sample; Then iterate through that file and match sequences that were matched (after parsing and storing query ID and depth/region fields in an array col 1 would be query ID and col 2 would be corresponding data). Then we need to iterate through matched HMMSearch results and add matched targets to a separate array consisting of 3 columns: 1- query ID, 2- loc/depth data, 3- transporter class. we can then plot the transporter classes for a range of locations/depths or plot 

##
Expected Results: <br>

[[https://github.com/s-joshid/Transporter_proj/blob/main/projNotes/spring2023/Picture3.jpg]]

##
Expected Problems: <br>
###
getting the dataset from collection; matching a query ID to HMMSearch; while HHMSearch output does have a query name this might not match dataset of collection’s query ID. Have to research best way to graph in 3D in python or see if another software does it better 

## Q4: How does time of day affect which transporters are activated? 

## 
Possible Approach: <br>
###
Could potentially cross check if we had metabolite and substrate data from the same regions at different times. Then would be the same approach as Q3 but now we would have time of day on X axis instead of location/depth 

##
Expected Results: <Br>

[[https://github.com/s-joshid/Transporter_proj/blob/main/projNotes/spring2023/Picture4.png]]

##
Expected Problems: <br>
###
might not be able to partition data on time of day if collection dataset does not have that; also, the collection is the sequence of ALL proteins so even if they are inactive their DNA will still be there so cannot determine this I believe.

## Q5: what is the size distribution of the transporters? 

##
Possible approach: <br>
###
parse on the domain from and to fields and then create a resulting array where col 1 is domain size and col 2 is protein abundance. 

##
Expected Results: <br>

[[https://github.com/s-joshid/Transporter_proj/blob/main/projNotes/spring2023/Picture5.png]]

##
Expected problems: <br>
###
domain size is not always also the size of the protein; in fact from a quick search, it mostly not. 

# Personal project goals 
## Places of emphasis
### 
want to showcase technical python skills and ability to project plan 
  + Technical python skills would be showcases through graph creation and parts of the pipeline 
    + Eg abundance graphs, substrate graphs... potential for 3D graphs as well 
    + Parts of pipeline are already in python as well as in shell scripts; data analysis is all py so far
  + Ability to project plan 
    + I plan to keep making detailed notes to showcase though process and add these to the git
    + Want to start incorporating the wiki this quarter on; would help me improve documentation and technical communication 
## Areas of pipeline to learn
### 
want to start with going down the pipeline eg mapping and then if time at the end maybe dive a bit into the start with RNA to short reads mapping seqs just to see how that works. For now, not a huge priority for me but it would be interesting to dive a bit into the whole pipeline
## Project potential 
### 
 Once the determination between Interpro & TCdoms has been made, I would like to do some data exploration on the results and create the abundance and potentially substrate graphs (at this point seems most likely with TCDoms rather than GO terms) if there is available data; then I would like to look into joining other datasets to dive deeper into data exploration (data such as depths proteins were found on, gyres, we had also talked about metabolite data which if substrate data exists would be interesting to join and see trends )
## Other directions: 
### 
Could expand deeper on the best method to annotate proteins with DeepFry and conduct the experiment w/ neg/pos controls w/ uniport 

# Abundance graph think through 
## Graph 1
<br>
###
good if we want to highlight a few specific transporters, color-coded ocean map for each transporter class would probably be too hard to read
[[https://github.com/s-joshid/Transporter_proj/blob/main/projNotes/spring2023/graph1.png]]
Pros <br>
* easy to visualize trends and concentrations of certain transporters <br>
* has locational data but not taxonomical unless you filter the data you're making the graph <br>
<br>
Cons
* might not have concrete #s but rather ranges so lose some information there
## Graph 2
###
good for breaking down by each transporter class by the species that comprise them 
[[https://github.com/s-joshid/Transporter_proj/blob/main/projNotes/spring2023/graph2.png]]
Pros 
<br>
* easy visualization <br>
* dont lose too much information
<br> 
Cons 
<br>
* might be hard to read if many families make up big sections of a transporter class <br>
## Graph 3 <br>
Heat map would preserve taxnomoxial and transporter data, much easier breakdown and visualization of the trends but you loose locational data 
[[https://github.com/s-joshid/Transporter_proj/blob/main/projNotes/spring2023/graph3.png]]