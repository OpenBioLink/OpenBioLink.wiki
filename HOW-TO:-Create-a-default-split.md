The default OpenBioLink dataset split consist of a 90-5-5 training-test-validation set ratio. For each set a set, containing approximately the same number of negative edges, is created. 

#### ***WARNING: Only the precreated dataset can be used for an entry in the leaderboard!***

There are three ways how to get it:

* [Download the precreated dataset (Recommended)](#download-the-precreated-dataset) 
* [Create it using the command line](#create-it-using-the-command-line)
* [Create it using the GUI](#create-it-using-the-gui)


***
## Download the precreated dataset

Download and extract the default split, as well as the default graph files, from [here](https://samwald.info/res/OpenBioLink_2020_final/HQ_DIR.zip)

## Create it using the command line

Run the application with the following command:

`python -m openbiolink -p WORKING_DIR_PATH split openbiolink split rand --edges PATH_TO_EDGES_CSV --tn-edges PATH_TO_TN_EDGES_CSV --nodes PATH_TO_NODES_CSV`

## Create it using the GUI

1. Select the **working directory** to which the output files of split should be written. We recommend to select the directory, containing the graph_files directory.
2. Select the action **Generate Train Test Split**
3. Click on **Next**

![split-graph-1](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/split-graph-1.png)

***

4. Click on **next** after making sure that the following properties are selected
     * **random split**
     * Paths to the **edges.csv**, **TN_edges.csv**, **ALL_nodes.csv** (If your working directory contains the graph_files folder, with these files in it, the paths will be selected for you)
     * **test set fraction 0.05**
     * **validation set fraction 0.05**
     * **Generate negative samples for training set**
     * **Generate negative samples for test set**
     * **Generate negative samples for validation set**

![split-graph-2](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/split-graph-2.png)

***

5. After clicking on start the application will perform the split and generate the negative samples

![split-graph-3](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/split-graph-3.png)

***

6. After recieving the message ***Done splitting!*** you can safely close the application

![split-graph-4](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/split-graph-4.png)

***

7. The working directory now contains the folder **train_test_data**, containing the created dataset. (For a description of the different files see [here](https://github.com/OpenBioLink/OpenBioLink#train-test-split-creation))

![split-graph-5](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/split-graph-5.png)