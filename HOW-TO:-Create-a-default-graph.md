The default OpenBioLink is a graph containing **directed high quality** edges. 

#### ***WARNING: Only the precreated dataset can be used for an entry in the leaderboard!***


There are three ways how to get it:

* [Download the precreated dataset (Recommended)](#download-the-precreated-dataset) 
* [Create it using the command line](#create-it-using-the-command-line)
* [Create it using the GUI](#create-it-using-the-gui)


***
## Download the precreated dataset

Download and extract the default graph, as well as a default split, from [here](https://samwald.info/res/OpenBioLink_2020_final/HQ_DIR.zip)

## Create it using the command line

Run the application with the following command:

`python -m openbiolink -p WORKING_DIR_PATH generate`

## Create it using the GUI

1. Select the **working directory** to which the graph should be written. We recommend to create an empty folder for this.
2. Select the action **Generate Graph**
3. Click on **Next**

![create-graph-1](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/create-graph-1.png)


***


4. Click on **next** after making sure that the following actions and properties are selected
     * **Perform download** if the working directory doesn't already contain the database files (folder "o_files")
     * **Create infiles** if the working directory doesn't already contain the preprocessed database files (folder "in_files")
     * **Create graph**
     * Graph properties: **high quality** and **directed**
     * Format: **TSV** and **single file**
   

![create-graph-2](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/create-graph-2.png)


***

5. After clicking on **Start** the application starts downloading, preprocessing the database files and creating the graph.

![create-graph-3](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/create-graph-3.png)

***

6. After the message **Graph creation done!** appears you can safely close the application.

![create-graph-4](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/create-graph-4.png)

***

7. The working directory now contains the following directories:
     * o_files: Containing the raw files from the various databases
     * in_files: Contains preprocessed files of the raw database files
     * graph_files: Contains the created graph (For a description of the different files see [here](https://github.com/OpenBioLink/OpenBioLink#graph-generation))

![create-graph-5](https://github.com/OpenBioLink/OpenBioLink/blob/master/wiki-resources/create-graph-5.png)