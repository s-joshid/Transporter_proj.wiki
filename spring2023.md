# Questions to explore NPac data set 

## Q1: Which type of transporter proteins are the most abundant?

### Possible Approach/s: 
Once data is loaded into python, parse the file into the fields. Then parse target name by “.” Which would allow us to get V, w, x, y, & z alone. To get the transporter class abundance we can set 9 int counter (1 for each transporter class) and then iterate through the array of the V values (would have to convert from string to int) and append the corresponding int counter. From here we can make the int counters into an array and plot them. We can also parse on W and do the same int array and iteration process and plot to see the subclasses absence we have and then do the same process again for X but not sure it’s worth graphing X.

### Expected Results:

[[https://github.com/s-joshid/Transporter_proj/blob/main/projNotes/spring2023/Picture1.png]]

### Expected Problems:
This part I feel like the problems would be figuring out python packages and learning to best visualize this data with bar graphs in python

## Q2: Which substrate has the most transporters specified for it?  

### Possible approach:
Parse the Target name on “.” And then make an int array and iterate through it and append to the corresponding int as we count each z-value. Then graph this array (col 1 is the Z value, col2 is amt of proteins in NPac)

### Expected Results: 

[[https://github.com/s-joshid/Transporter_proj/blob/main/projNotes/spring2023/Picture2.png]]

### Expected Problems:
Not enough research on transporters, so many will have uncategorized/unknown results. Distinction of substrate group vs substrate might have to be made. Also, different proteins might have different confidence levels for substrate specificity (eg some are experimentally verified while others are speculated) 

## Q3: How does transporter abundance change with depth &/or location?

### Possible approach:
need location or depth stamps for each sample; Then iterate through that file and match sequences that were matched (after parsing and storing query ID and depth/region fields in an array col 1 would be query ID and col 2 would be corresponding data). Then we need to iterate through matched HMMSearch results and add matched targets to a separate array consisting of 3 columns: 1- query ID, 2- loc/depth data, 3- transporter class. we can then plot the transporter classes for a range of locations/depths or plot 
