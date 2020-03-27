The default OpenBioLink dataset split consist of a 90/5/5 training-test-validation set ratio. For each set a there is a set with approximately the same number of negative edges (Known negatives from the true negative graph file and randomly generated). There are three ways how to get it:

* [Download the precreated dataset](#download-the-precreated-dataset) 
* [Create it using the command line](#create-it-using-the-command-line)
* [Create it using the GUI](#create-it-using-the-gui)


***
## Download the precreated dataset

Download and extract the default split, as well as the default graph files, from [here](https://samwald.info/res/OpenBioLink_2020_final/HQ_DIR.zip)

## Create it using the command line

Run the application with the following command:

`python -m openbiolink -p WORKING_DIR_PATH split openbiolink split rand --edges PATH_TO_EDGES_CSV --tn-edges PATH_TO_TN_EDGES_CSV --nodes PATH_TO_NODES_CSV`

## Create it using the GUI

![split-graph-1](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/split-graph-1.png)

![split-graph-2](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/split-graph-2.png)

![split-graph-3](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/split-graph-3.png)

![split-graph-4](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/split-graph-4.png)

![split-graph-5](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/split-graph-5.png)