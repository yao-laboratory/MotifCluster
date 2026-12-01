# Motif-Cluster
### (Motif Driven Prioritization of Transcription Factor Binding Clusters)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![DOI:10.1371/journal.pcbi.1014639](https://zenodo.org/badge/DOI/10.1371/journal.pcbi.1014639.svg)](https://doi.org/10.1371/journal.pcbi.1014639)

See the Motif-Cluster [paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1014639) here.

---

 
## About
**Motif-Cluster** is an open-source tool for identifying and prioritizing significant transcription factor regulatory regions based on local motif clusters, without requiring experimental data. Its algorithm filters noise from weak binding sites by balancing region size and binding instances, enabling effective clustering of local binding sites and identification of crucial regulatory areas. Motif-Cluster provides an intuitive interface for analyzing densely packed binding sites and visualizing prioritized regulatory regions, offering researchers a more efficient and comprehensive solution for genome-wide TFBS analysis.

This repository includes a [`Demo/`](Demo/) folder containing all results for all commands described in the instructions below. Corresponding input files are located in [`MotifCluster/input_files`](MotifCluster/input_files) , and all commands are documented in [`Demo/Demo_Commands_Manual.md`](Demo/Demo_Commands_Manual.md).

For further reference, in addition to the instructions below, please also refer to: https://zenodo.org/records/20075667 , which provides the main results analyzed in this paper, along with the analysis code and corresponding data.

## Table of Contents
- [About](#about)
- [Requirements](#requirements)
- [Installation Instructions](#installation-instructions)
   - [Quick Installation](#quick-installation-recommended)
   - [Manual Installation](#manual-installation)
- [Getting Started: Quick Demo](#getting-started-quick-demo)
    - [Verify Installation and Commands](#verify-installation-and-commands)
    - [Running the Demo](#running-the-demo)
- [Motif-Cluster Pipeline Introduction](#motif-cluster-pipeline-introduction)
    - [Motif-Cluster Method Functions (Main)](#motif-cluster-method-functions-main)
        - [Step 1: Cluster and Merge (`cluster_and_merge`)](#first-step-cluster-and-merge)
        - [Step 2: Score and Rank (`calculate_score`)](#second-step-score-and-rank)
    - [Preprocessing Functions (Optional)](#preprocessing-optional)
        - [Convert FIMO into Sorted BED File Function (`pre_process`)](#convert-fimo-into-sorted-bed-file-function)
    - [Plotting Figures Functions (Optional)](#plotting-figures-functions-optional)
        - [Plotting Function (`draw`)](#plotting-function)
        - [Plotting Rank Function (`draw_rank`)](#plotting-rank-function)
        - [Plotting Score Size Function (`draw_score_size`)](#plotting-score-size-function)
        - [Plotting Cluster Weight Function (`draw_cluster_weight`)](#plotting-cluster-weight-function)
        - [Plotting GMM Function (`draw_GMM`)](#plotting-gmm-function)
    - [Additional Methods Functions (Optional)](#additional-methods-functions-optional)
        - [Method a: Direct DBSCAN Without Groups](#method-a--direct-dbscan-without-groups)
        - [Method b1 & Method b2 & Method c Overview](#method-b1--method-b2--method-c-overview)
        - [Method b1: No Peak Intensity, No Cluster Merge](#method-b1-no-peak-intensity-no-cluster-merge)
        - [Method b2: No Peak Intensity, With Cluster Merge](#method-b2-no-peak-intensity-with-cluster-merge)
        - [Method c: With Peak Intensity, No Cluster Merge](#method-c-with-peak-intensity-no-cluster-merge)
    - [Utility Functions (Optional)](#utility-functions-optional)
        - [Sorting and Filtering BED File Function (`sort_and_filter_bedfile`)](#sorting-and-filtering-bed-file-function)
        - [Bed File Simulation Function (`simulation`)](#bed-file-simulation-function)
        - [Genome File Simulation Function (`simulation_for_compare`)](#genome-file-simulation-function)
---

## Requirements

- Linux environment
- Conda + Mamba setup, or Conda + Pip
- Approximately 1GB RAM for standard execution
---

## Installation Instructions
### Quick Installation (Recommended):
#### (Dependency: need to install in Linux environment)
Run the automated installation script:
```bash
git clone https://github.com/yao-laboratory/MotifCluster.git 
cd MotifCluster/installation_packages
chmod +x install.sh
./install.sh
```
This script automatically installs all dependencies using mamba (or conda).
Default environment name is motifcluster.

---


### Manual Installation:
#### (Dependency: need to install in Linux environment)
#### 1. Download code and create a new conda environment

    git clone https://github.com/yao-laboratory/MotifCluster.git 
    cd MotifCluster
    conda create -n motifcluster

#### 2. Check channels:
    conda config --show channels
 #### If not have either of them: defaults, bioconda, conda-forge;
 #### please use the following instructions to add channels.

    conda activate motifcluster
    conda config --add channels defaults 
    conda config --add channels bioconda 
    conda config --add channels conda-forge

#### 3. Install packages 

    conda install python="3.9.10"
    pip install -r installation_packages/requirements_pip.txt
    conda install --file installation_packages/requirements_conda.txt

---

## Getting Started: Quick Demo
### Verify Installation and Commands:
Make sure to activate the environment first (e.g.conda activate motifcluster) , then directly type:
```
conda activate motifcluster
python3 MotifCluster/MotifCluster.py --h
```
Then you can get all the sub commamd shown as below,which means you installed the package succesfully, or else you need to check the installation.
```
usage: MotifCluster [-h]
                    {cluster_and_merge_simple_dbscan,cluster_and_merge,pre_process,calculate_score,draw,draw_GMM,draw_cluster_weight,draw_rank,draw_score_size,sort_and_filter_bedfile,simulation,simulation_for_compare}
                    ...

positional arguments:
  {cluster_and_merge_simple_dbscan,cluster_and_merge,pre_process,calculate_score,draw,draw_GMM,draw_cluster_weight,draw_rank,draw_score_size,sort_and_filter_bedfile,simulation,simulation_for_compare}
                        Sub Commands Help
    cluster_and_merge_simple_dbscan
                        Using direct DBSCAN method to identify local motif clusters
    cluster_and_merge   Identify local motif clusters
    pre_process         Convert fimo.tsv file into the sorted bed file
    calculate_score     conduct scores and give ranks for all clusters
    draw                Draw a region of interest and it shows the distinctively colored clusters view.
    draw_GMM            Draw all Gaussian components' GMM distributions.
    draw_cluster_weight
                        drawing the distribution of peaks' weights in every Gausssion component
    draw_rank           Draw the performance(ranks) of top 100 clusters in without-noise data alongside their corresponding ranks in the noise data
    draw_score_size     Draw the corresponding cluster score and cluster size for the top 100 clusters in specific genome.
    sort_and_filter_bedfile
                        sorted bed file or filtered by p_value
    simulation          simulate a bed file
    simulation_for_compare
                        simulate for tools comparison

optional arguments:
  -h, --help            show this help message and exit
```

---

### Running the Demo:

#### Overview:

The standard Motif-Cluster Method workflow consists of two sequential steps executed from the command line:

1. Step 1 — Cluster and Merge: Groups motif binding sites into local clusters using Gaussian Mixture Models (GMM) and optionally merges adjacent clusters.
2. Step 2 — Score and Rank: Scores each identified cluster based on peak density, peak weight, and spatial compactness, then ranks clusters by their final score.

#### General Usage:

Replace `<your_input_bed_file>` and `<your_output_folder_name>` with your file and folder name, remember this input bed file shoud

```sh
python3 MotifCluster/MotifCluster.py cluster_and_merge -input <your_input_bed_file> -merge_switch on  -weight_switch on -output_folder <your_output_folder_name>
python3 MotifCluster/MotifCluster.py  calculate_score -step1_folder <your_output_folder_name> -input_bed <your_input_bed_file> -input_result result.csv -input_middle result_middle.csv -weight_switch on -output_folder <your_output_folder_name>
```
#### Demo Example:

The following example uses a motif BED file containing ZNF410 binding sites mapped across human chromosome 12 (hg19) as the sole input data.

##### Step 1 — Full chromosome run:

```bash
python3 MotifCluster/MotifCluster.py cluster_and_merge -input human_chr12_origin.bed -merge_switch on  -weight_switch on -output_folder example_output_step1_1
```

##### Step 2 — Score and rank clusters:

```bash
python3 MotifCluster/MotifCluster.py  calculate_score -step1_folder example_output_step1_1 -input_bed human_chr12_origin.bed -input_result result.csv -input_middle result_middle.csv -weight_switch on -output_folder example_output_step1_1
```

We also provide this Demo running command in shell for you: [github_demo_command.sh](Demo/github_demo_command.sh) .

Other optional commands in the [`Demo/`](Demo/) directory are listed in [`Demo/Demo_Commands_Manual.md`](Demo/Demo_Commands_Manual.md), all output results and figures also in the [`Demo/`](Demo/) directory.

#### Resource Requirements:

Peak memory usage scales for Running this demo is around **307MB of RAM**, memory consumption is moderate and suitable for a standard workstation. For genome-wide runs with large input files, we recommend **1 GB of RAM** or more. 

And running time for this demo, Step 1 takes approximately **1889 seconds** (~32 min) and Step 2 takes approximately **395 seconds** (~7 min), for a total of approximately **2284 seconds** (~38 min).



---

# Motif-Cluster Pipeline Introduction

## Motif-Cluster Method Functions (Main):
### First Step: Cluster And Merge
### Description:
This cluster and merge command utilized our Motif-Cluster Method which employs both groupings and merging functions to identify local motif clusters.
### Overview:

     usage: python3 MotifCluster/MotifCluster.py cluster_and_merge
                    -input -merge_switch -weight_switch -output_folder [-start -end]
    
     required arguments:
     -input         FILENAME,  FILENAME: your input file name (Note: must be a sorted BED file);
                                         the file must be placed in the input_files folder.
                                         (located: MotifCluster/input_files)
     -merge_switch  STATUS,    STATUS:   on or off,
                                         on: run the program including merge step,
                                         off: run the program without including merge step    
     -weight_switch STATUS,    STATUS:   on or off,
                                         on: run the program including weight information,
                                         off: run the program without weight information    
     -output_folder FOLDER,    FOLDER:   your customized output folder name
    
     optional arguments:
     -start         NUM        NUM: the start coordinate for processing this input BED file
     -end           NUM        NUM: the end coordinate for processing this input BED file
     -min_samples   NUM        NUM: the minimum threshold for total weight; default is 8.
                                    It is generally not recommended to modify this value.

### Input:
#### (Note: BED files must be placed in the input_files folder)
    Sorted BED file
* Example description:
   * Input requirement: a sorted BED file. If the input is a fimo.tsv file, use the "Preprocessing functions" described above to convert it first.
   * Input parameters: `-merge_switch`, `-weight_switch`, and `-output_folder` (described in the Overview). You can specify the folder where the output results will be saved.


* e.g. human_chr12_origin.bed as below:     
```
    chr12	60025	60042	TCCATTCCCTAGAAGGC	-1421	+	MA0752.1	P-value=5.29e-04  
    chr12	60063	60080	TCCATTCCCTAGAAGGC	-1421	+	MA0752.1	P-value=5.29e-04  
    ...
```
### Command example:

    python3 MotifCluster/MotifCluster.py cluster_and_merge -input human_chr12_origin.bed -merge_switch on  -weight_switch on -output_folder example_output_step1_1
    python3 MotifCluster/MotifCluster.py cluster_and_merge -input human_chr12_origin.bed -merge_switch on  -weight_switch on -output_folder example_output_step1_2 -start 6716000 -end 6724000 
    
Use one of the commands at a time.
The difference between the two commands: the second command uses `-start` and `-end` to process only a specified region of the BED file.

### Output:       

#### 1. Intermediate Processing Files:
#### Note: Do not modify these files. They are used in the second step (Score and Rank) and for drawing, and will be updated automatically.

* located: example_output_step1_1/tmp_output
* Including files: 

     1,2,...,n.bdg, total.bdg, ( n is class number).
     GMM_covariances.npy, GMM_means.npy, GMM_weights.npy
    
#### 2. Final files:
    result.csv:    (NOTE: In the paper, called cluster-union.csv instead)
 * Example description:
   * `result.csv` is located in the example_output_step1_1 folder.
   * Each line corresponds to a peak from the original BED file. Each line contains `center_pos`, `start_pos`, and `end_pos`, representing the center, start, and end coordinates of the peak, respectively. The `weight` column indicates the peak's weight. The `class_id` column indicates the group to which the peak belongs. If consecutive peaks share the same `class_id` (e.g., 4), they belong to the same group and can be aggregated into a single cluster.
* result.csv shown as below:
```
    id,center_pos,start_pos,end_pos,class_id,weight
    
    1,60033,60025,60042,4,3.2765443279648143
    
    2,60071,60063,60080,4,3.2765443279648143
    
    3,60109,60101,60118,4,3.2765443279648143
    ...
 ```
    result_middle.csv:
* example description:
  * `result_middle.csv` is located in the example_output_step1_1 folder.
  * Each line presents information for the nth cluster, including `data_count_new` (the number of peaks from the original BED file) and `cluster_belong_new` (the group the cluster belongs to). The `data_count_sum` column is used internally by the code.
* result_middle.csv shown as below:
```
id,data_count_new,cluster_belong_new,data_count_sum

1,3,4,3

2,1,-1,4

3,1,-1,5
...
```

    result_draw.csv:
 * Example description:
   * `result_draw.csv` is located in the example_output_step1_1 folder.
   * Each line represents a peak and its assigned group. The columns from `draw_input0` to `arr_final_draw` store the color of the peak in each subfigure, along with weight information for visualization. Since the Motif-Cluster method generates 12 subfigures, there are 12 corresponding columns per peak, ranging from `draw_input0` to `arr_final_draw`.
* result_draw.csv shown as below:
```
    id,center_pos,weight,draw_input0,draw_input1,draw_input2,draw_input3,draw_input4,draw_input5,draw_input6,draw_input7,draw_input8,draw_input9,arr_final,arr_final_draw
    
    0,60033,3.2765443279648143,0,0,0,0,0,0,0,0,0,0,0,0
    
    1,60071,3.2765443279648143,0,0,0,0,0,0,0,0,0,0,0,0
    
    2,60109,3.2765443279648143,0,0,0,0,0,0,0,0,0,0,0,0
    ...
```  

---
### Second Step: Score And Rank
### Description:
This score and rank command is designed to conduct score for each cluster and give them rank based on their final score.
### Overview:

     usage: python3 MotifCluster/MotifCluster.py  calculate_score
                    -input_bed -input_result -input_middle -weight_switch -step1_folder -output_folder 
    
     required arguments:
     -input_bed     FILENAME,  FILENAME:  your input file name (Note: the same sorted BED file used in Step 1);
                                          the file must be placed in the input_files folder.
                                          (located: MotifCluster/input_files)
     -input_result  FILENAME,  FILENAME:  your input file name(Note: result*.csv),
                                          the file generated from step 1's output folder
                                          (located: example_output_step1_1/result*.csv)
     -input_middle  FILENAME,  FILENAME:  your input file name(Note: result_middle*.csv),
                                          the file generated from step 1's output folder
                                          (located: example_output_step1_1/result_middle*.csv)
     -weight_switch STATUS,    STATUS:    on or off,
                                          on: run the program including weight information,
                                          off: run the program without weight information  
     -step1_folder  FOLDER,    FOLDER:    This folder is the output folder name from step 1. It is 
                                          necessary to utilize every file within it, as well as
                                          the files in the tmp_output folder.  
     -output_folder FOLDER,    FOLDER:    your customized output folder name


### Input:
    Sorted BED file
* Example description:
   * Input requirement: use the same sorted BED file from Step 1, which is already in the input_files folder. `result.csv` and `result_middle.csv` are produced by Step 1 and located in Step 1's output folder.
   * Input parameter: `-weight_switch`. You can also specify the folder where the output results will be saved.
### Command example:
```
python3 MotifCluster/MotifCluster.py  calculate_score -step1_folder example_output_step1_1 -input_bed human_chr12_origin.bed -input_result result.csv -input_middle result_middle.csv -weight_switch on -output_folder example_output_step1_1
```
### Output: 

    result_score.csv (NOTE: In the paper, called cluster-score.csv instead)
 * Example description:
   * In the "result_score.csv" file, located: MotifCluster/example_output_step1_1
   * Each line contains information about the nth highest-scoring cluster. This includes 'start_pos_head_axis' and 'end_pos_head_axis' to denote the start and end coordinates of the cluster, respectively. 'Cluster_size' indicates the number of peaks within the cluster, 'belong_which_class' specifies the group to which the cluster is assigned, 'max_weight' identifies the highest weight of the peaks in the cluster,'average_gap' calculates the average gap of each cluster, and 'score' represents the final score of the cluster.
* result_score.csv shown as below:
```
    rank_id,start_pos,start_pos_head_axis,end_pos,end_pos_tail_axis,cluster_size,belong_which_class,max_weight,average_gap,score
    
    1,96048706,96048698,96049258,96049267,18,4,5.10902,32.470588,80.03299
    
    2,6717043,6717035,6717299,6717308,8,4,8.218245,36.571429,60.059913
    
    3,82498733,82498725,82499113,82499122,15,4,4.416801,27.142857,45.105223
 ```   
    result_cluster_weight.csv
 * Example description:
   * `result_cluster_weight.csv` is located in MotifCluster/example_output_step1_1.
   * The first line contains the number of peaks in each group. This example has 10 groups, with total cluster counts labeled `cluster_length0` through `cluster_length9`. Information beyond these columns is not relevant to the user.
   * Starting from the second line, the `cluster0` column lists the weights of all peaks in the first group, continuing through `cluster9`. Information beyond these columns is not relevant to the user.
* result_cluster_weight.csv shown as below:
```
    ,cluster0,cluster1,cluster2,cluster3,cluster4,cluster5,cluster6,cluster7,cluster8,cluster9,cluster_length0,cluster_length1,cluster_length2,cluster_length3,cluster_length4,cluster_length5,cluster_length6,cluster_length7,cluster_length8,cluster_length9
    0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,18152,17751,15467,19329,20885,20475,17415,18307,19820,20939
    1,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
    2,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,3.0,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1
```

---

## Preprocessing (Optional)
### Convert FIMO into Sorted BED File Function:
### Description:
This pre_process command can convert fimo.tsv file into the sorted bed file which is an essential input for main commands.
### Overview:  

     usage: python3 MotifCluster/MotifCluster.py pre_process -input_name -output_name -chrome
    
     required arguments: 
     -input_name FILENAME,   FILENAME: your input file name, the file should be put into the input_files folder.    
                                      (located: MotifCluster/input_files)    
     -output_name FILENAME,  FILENAME: your customized output file name, the file automatically 
                                       put into the input_files folder.
     -chrome CHROME,         CHROME:   chrome name in the bed file, e.g.chr16

### Input: 
    fimo.tsv
* Example description:
   * Input parameter: 1.chrome name. 2.You can define which folder you want to put the output results in.
* e.g. chr16 's fimo.tsv shown as below:
 ```
    motif		NC_000016.9	61384	61394	-	12.5333	1.83e-06	0.153	GGCCCCAGCCC
    motif		NC_000016.9	67532	67542	+	12.5333	1.83e-06	0.153	GGCCCCGGCTC
    motif		NC_000016.9	73072	73082	-	12.5333	1.83e-06	0.153	GGCCTCGGCCC
 ```
### Command example:
    python3 MotifCluster/MotifCluster.py pre_process -input_name fimo_chr16.tsv -output_name sorted_chr16.bed -chrome chr16
### Output: 
    sorted bed file
* e.g. sorted_chr16.bed stored directly in the input_files folder:
 ```
    chr16	61383	61394	GGCCCCAGCCC		-		P-value=1.83e-06
    chr16	62063	62074	GGCTTTGGCCC		+		P-value=1.77e-05
    chr16	62659	62670	GGCCTGGGCTC		-		P-value=1e-05
 ```

---

## Plotting Figures Functions (Optional)
### Plotting Function:


### Description:
This command is designed to generate a pdf picture about a region of interest and it shows the distinctively colored clusters view.
### Overview:

     usage: python3 MotifCluster/MotifCluster.py draw
                    -inputbed -inputcsv -method -step1_folder -output_folder [-start] [-end]
    
     required arguments:
     -inputbed      FILENAME,  FILENAME:  your input file name(Note: step 1's sorted bed file)
                                          the file should be put into the input_files folder.
                                          (located: MotifCluster/input_files)   
     -inputcsv      FILENAME,  FILENAME:  your input file name(Note: result_draw*.csv),
                                          the file generated in the output file in step1
                                          (located: example_output_step1_1/result_draw*.csv)
     -method        NUM,       NUM:       The method you use:
                                          NUM = 1: Motif-Cluster: with peak intensity, with cluster merge (method d)
                                          NUM = 2: direct DBSCAN without groups (method a)
                                          NUM = 3: No peak intensity, no cluster merge (method b1)
                                          NUM = 4: No peak intensity, with cluster merge (method b2)
                                          NUM = 5: with peak intensity, no cluster merge (method c)
    -step1_folder   FOLDER,    FOLDER:    This folder is the output folder name from step 1. It is 
                                          necessary to utilize every file within it, as well as
                                          the files in the tmp_output folder.                                    
     -output_folder FOLDER,    FOLDER:    your customized output folder name

     optional arguments:
     -start NUM                NUM:       the start coordinate of drawing this input bed file 
     -end   NUM                NUM:       the end coordinate of drawing this input bed file


### Input:
    sorted bed file 
* Example description:
   * Input requirement: In step1 still need here, result_draw file generated in the output file in step1
   * Input parameter:'-method', You can define which folder you want to put the output results in,'-start','-end'
### Command example:
```
python3 MotifCluster/MotifCluster.py draw -step1_folder example_output_step1_1 -inputbed human_chr12_origin.bed -inputcsv result_draw.csv -method 1 -output_folder drawing_f1 -start 6716500 -end 6724000
```
### Output:  
    draw_figure.pdf 
 * Example description:
   * draw_figure.pdf's output folder you can defined , e.g.located: drawing_f1
   * This figure below shows using MotifCluster Method, the area in Human genome chr12:6,716,600-6,724,000 which is the ZNF410 binding clusters on the CHD4 promoter region.The x-axis is the coordinate from `6.717*10^6` to `6.724*10^6` in the chr12, and y-axis is the weight of each peak.12 line's figure. The diagram consists of 12 lines with weight information and illustrates data grouped into 10 Gassian components, one union-split and a single merge.
  
<p align="center">
<img src="./README_images/draw_figure-0.png" width=60% height=60%>
</p>


---

### Plotting Rank Function:
### Description:
This command is designed to generate a pdf picture about the performance(ranks) of top 100 clusters in without-noise data alongside their corresponding ranks in the noise data.
### Overview:

     usage: python3 MotifCluster/MotifCluster.py draw_rank
                    -input1 -input2 -output_folder
    
     required arguments:
     -input1       FILENAME,  FILENAME:  your input file name(result_score.csv without noise)
                                        the file should be put into the input_files folder.
                                        (located: MotifCluster/input_files)   
     -input2       FILENAME,  FILENAME:  your input file name(result_score.csv with noise),
                                        the file generated in the output file in step1
                                        (located: example_output_step1_1)
     -output_folder FOLDER,   FOLDER:    your customized output folder name

### Input:
    result_score_without_noise.csv, result_score_noise.csv
* Example description:
   * Input parameters: located: MotifCluster/input_files, and You can define which folder you want to put the output results in,'-start','-end'
### Command example:
```
python3 MotifCluster/MotifCluster.py draw_rank -input1 result_score_chr12.csv -input2 result_score_chr12_half_noise-0.005.csv -output_folder drawing_f2
python3 MotifCluster/MotifCluster.py draw_rank -input1 result_score_chr12.csv -input2 result_score_chr12_whole_noise-0.01.csv -output_folder drawing_f2
```
### Output:  
    normal_vs_noise_rank.pdf 
 * Example description:
    * output folder you can defined (e.g.drawing_f2), located: drawing_f2   
    * In this figure, x-axis is the rank in the without noise chr12, y-axis is its' corresponding rank in the noise chr12. And the purple dots means both rank <=100, light blue dots means rank <= 100 in chr12 p-value < 0.001 but its' corresponding rank > 100 in p-value < 0.01, and deep blue dots means rank <= 100 in chr12 p-value < 0.01 but its' corresponding rank > 100 in p-value < 0.001.  

<p align="center">
<img src="./README_images/normal_vs_noise_rank-1.png" width=40% height=40%>
</p>

---

### Plotting Score Size Function:
### Description:
This command is designed to generate a pdf picture about corresponding cluster score and cluster size for the top 100 clusters in specific genome. 
### Overview:

     usage:  python3 MotifCluster/MotifCluster.py  draw_score_size
                    -input -output_folder
    
     required arguments:
     -input       FILENAME,  FILENAME: your input file name(result_score.csv)
                                        the file generated in the output file in step2
                                        (located: example_output_step1_1)  
     -output_folder FOLDER,   FOLDER:   your customized output folder name

### Input:
    result_score.csv
* Example description:
   * Input parameters: located in example_output_step1_1, and you can define which folder you want to put the output results in
### Command example:
```
   python3 MotifCluster/MotifCluster.py  draw_score_size -input example_output_step1_1/result_score.csv -output_folder drawing_f3
``` 
### Output:  
    score_size.pdf 

### Example description:
   * output folder you can defined (e.g.drawing_f3), located: drawing_f3 
   * In this figure, x-axis is the rank id, left y-axis is their corresponding score, right y-axis is their corresponding cluster size.         

<p align="center">
<img src="./README_images/score_size-1.png" width=60% height=60%> 
</p>

---

### Plotting Cluster Weight Function:
### Description:
This function can visualize: In every Gaussian component which those peaks best fitted separately, it shows the distribution of peaks' weights in every Gausssion component (It displays the number of clusters within ten weight intervals, ranging from 0-1 to 9-10 for weights between 0 and 10.).
### Overview:

     usage:  python3 MotifCluster/MotifCluster.py  draw_cluster_weight
                    -input -output_folder
    
     required arguments:
     -input       FILENAME,  FILENAME: your input file folder and name(result_cluster_weight.csv)
                                        the file generated in the output file in step2
                                        (located: example_output_step1_1)  
     -output_folder FOLDER,   FOLDER:   your customized output folder name

### Input:
    result_cluster_weight.csv 
* Example description:
   * Input parameters: located in example_output_step1_1, and you can define which folder you want to put the output results in
### Command example:
 
    python3 MotifCluster/MotifCluster.py  draw_cluster_weight -input example_output_step1_1/result_cluster_weight.csv -output_folder drawing_f4
 
### Output:  
    cluster_weight_draw.pdf 
### Example description:
   * output folder you can defined (e.g.drawing_f4), located: drawing_f4
   * The figure consists of 10 subfigures, each illustrating the weight distribution of peaks that best fit the corresponding nth Gaussian component. Within each subfigure, the x-axis represents the weight value, and the y-axis shows the count of clusters.

 
<p align="center">        
<img src="./README_images/cluster_weight_draw-1.png" width=80% height=80%>
</p>

---

### Plotting GMM Function:
### Description:
This function can visualize all Gaussian components' GMM distributions. 
### Overview:

     usage: python3 MotifCluster/MotifCluster.py draw_GMM
                    -input -step1_folder -output_folder
    
     required arguments:
     -step1_folder  FOLDER,    FOLDER:    This folder is the output folder name from step 1. It is 
                                          necessary to utilize every file within it, as well as
                                          the files in the tmp_output folder.
     -output_folder FOLDER,    FOLDER:    your customized output folder name

### Input:
    GMM_covariances.npy, GMM_means.npy, GMM_weights.npy
* Example description:
   * Input parameters: folder located: example_output_step1_1/tmp_output. So this command will use the recent running result.
### Command example:
```
python3 MotifCluster/MotifCluster.py draw_GMM  -step1_folder example_output_step1_1 -output_folder drawing_f5
```
### Output:
    GMM_drawing.pdf   
###  Example description:
   * output folder you defined (e.g.drawing_f5), located: drawing_f5   
   * The figure represents the findings of the 10 most probable Gaussian components within human chr12. The x-axis displays the variables that are being measured, while the y-axis indicates the probability density for each variable.
<!-- <img src="./README_images/GMM_drawing-1.png" width=80% height=80%>  <br> -->

<p align="center">
<img src="./README_images/GMM_drawing-1.png" width=40% height=40%>  
</p>

---

Additional Methods Functions (Optional)
---

### Method a :  Direct DBSCAN Without Groups
### Description:
* This displays the results for the direct DBSCAN method.
### Step 1:

     usage:  python3 MotifCluster/MotifCluster.py cluster_and_merge_simple_dbscan
                    -input -output_folder [-start] [-end]
    
     required arguments: 
     -input         FILENAME, FILENAME: your input file name(Note: sorted bed file),
                                        the file should be put into the input_files folder.
                                        (located: MotifCluster/input_files)   
     -output_folder FOLDER,   FOLDER:   your customized output folder name
    
     optional arguments:
     -start         NUM       NUM: the start coordinate  of processing this input bed file 
     -end           NUM       NUM: the end coordinate  of  processing this input bed file
     -min_samples   NUM       NUM: the minimum threshold for total weight, default is 8. 
                                   It is generally not recommended to modify min_samples value.

### Input & Output:
* Input file: The bed file: sorted bed file, if fimo.tsv, can use above "Preprocessing functions" to change.
   * Input parameters: output_folder' (explained in overview). You can define which folder you want to put the output results in.	
* Output: produces three output files same format as Motif-Cluster method step1, only names different: result_simple_DBSCAN.csv,  result_middle_simple_DBSCAN.csv, result_draw_simple_DBSCAN.csv  
### Command example:
```
python3 MotifCluster/MotifCluster.py cluster_and_merge_simple_dbscan -input human_chr12_origin.bed  -output_folder other_method1 
python3 MotifCluster/MotifCluster.py cluster_and_merge_simple_dbscan -input human_chr12_origin.bed  -output_folder other_method1  -start 6716000 -end 6724000
```
Use either of the commands one time	
Difference between two commands: command the -start -end can only process part of the chr12.bed files.
### Step 2:
### Input & Output:
* Same as Motif-Cluster method's step 2 command, input only change -weight_switch: off, output files format same.
### Command example:
``` 
python3 MotifCluster/MotifCluster.py calculate_score -step1_folder other_method1 -input_bed human_chr12_origin.bed -input_result result_simple_DBSCAN.csv -input_middle result_middle_simple_DBSCAN.csv -output_folder other_method1 -weight_switch off
``` 	 
### Drawing:
#### Input & Output:
same as 'draw' command above, input only change -method 2, output format same
#### command example:
```	 
python3 MotifCluster/MotifCluster.py draw -step1_folder other_method1 -inputbed human_chr12_origin.bed -inputcsv result_draw_simple_DBSCAN.csv -method 2 -output_folder drawing_m2 -start 6716500 -end 6724000
```	
#### Example description:
   * This figure below shows using Method a : direct DBSCAN without groups, the area in the human genome region chr12:6,716,600-6,724,000 which are the ZNF410 binding clusters on the CHD4 promoter region. The x-axis is the coordinate from `6.717*10^6` to `6.724*10^6` in the chr12, and y-axis is the weight of each peak. Only 1 line figure, cause only itself as one group, no union, no merge.

<p align="center">
<img src="./README_images/draw_figure-1.png" width=75% height=75%>
</p>

---

### Method b1 & Method b2 & Method c Overview
Step 1 (cluster and merge):

     usage: python3 MotifCluster/MotifCluster.py cluster_and_merge
                    -input -merge_switch -weight_switch -output_folder [-start -end]

Step 2 (score and rank):

     usage: python3 MotifCluster/MotifCluster.py  calculate_score
                    -input_bed -input_result -input_middle -weight_switch -step1_folder -output_folder 


draw:

     usage: python3 MotifCluster/MotifCluster.py draw
                    -inputbed -inputcsv -method -step1_folder -output_folder [-start] [-end]

---


### Method b1: No Peak Intensity, No Cluster Merge

### Description:
This displays the results for Method b1: only union-split without merge and also no weight information used.
### Step 1：
#### Input & Output:
* Input: Input files same as Motif-Cluster method's step 1 command.Input parameters:-merge_switch off  -weight_switch on.    
* Ouput: same format as Motif-Cluster method's step 1 command, only file name different, now is result_union.csv, result_draw_union, result_middle_union.csv (compared with Motif-Cluster method step 1's result.csv, result_draw.csv, result_middle.csv)
#### Command example:
 
	python3 MotifCluster/MotifCluster.py cluster_and_merge -input human_chr12_origin.bed -merge_switch off  -weight_switch off -output_folder other_method2
	python3 MotifCluster/MotifCluster.py cluster_and_merge -input human_chr12_origin.bed -merge_switch off  -weight_switch off -output_folder other_method2 -start 6716500 -end 6724000

Use either of the commands one time	
Difference between two commands: command the -start -end can only process part of the chr12.bed files.
### Step 2：
#### Input & Output:
* Same as Motif-Cluster method's step 2 command, input only change -weight_switch: off, output files same.
#### command example:
``` 
python3 MotifCluster/MotifCluster.py  calculate_score -step1_folder other_method2 -input_bed human_chr12_origin.bed -input_result result_union.csv -input_middle result_middle_union.csv -weight_switch off -output_folder other_method2
```
### Drawing:
#### Input & Output:
* Same as Motif-Cluster method's step 2 command, input only change -method 3.


#### command example:
```
python3 MotifCluster/MotifCluster.py draw -step1_folder other_method2 -inputbed human_chr12_origin.bed -inputcsv result_draw_union.csv -method 3 -output_folder drawing_m2 -start 6716500 -end 6724000
```
#### Example description:
   * The figure below depicts Method b1: There are no weight information and no cluster merging in the human genome region chr12:6,716,600-6,724,000 which are the ZNF410 binding clusters on the CHD4 promoter region.  The x-axis reflects the chromosome 12 coordinates from 6,717,000 to 6,724,000, and the y-axis represents the weight of each peak. This visualization is composed of 11 lines, indicating data categorized into 10 groups with one union-split, and no merging of clusters is depicted.	

<p align="center">
<img src="./README_images/draw_figure-2.png" width=60% height=60%>
</p>

---



### Method b2:  No Peak Intensity, With Cluster Merge
### Description:
This displays the results for Method b2: have union-split with merging clusters but without using weight information.
### Step 1：
#### Input & Output:
* Input: Input files same as Motif-Cluster method's step 1 command.Input parameters:-merge_switch on  -weight_switch off.    
* Ouput: Same format as Motif-Cluster method's step 1 command.
#### Command example:
 
	python3 MotifCluster/MotifCluster.py cluster_and_merge -input human_chr12_origin.bed -merge_switch on  -weight_switch off -output_folder other_method3
	python3 MotifCluster/MotifCluster.py cluster_and_merge -input human_chr12_origin.bed -merge_switch on  -weight_switch off -output_folder other_method3 -start 6716500 -end 6724000

Use either of the commands one time	
Difference between two commands: command the -start -end can only process part of the chr12.bed files.
### Step 2：
#### Input & Output:
* Same as Motif-Cluster method's step 2 command, input only change -weight_switch: off, output files same.
#### command example:
```
python3 MotifCluster/MotifCluster.py calculate_score -step1_folder other_method3 -input_bed human_chr12_origin.bed -input_result result.csv -input_middle result_middle.csv -weight_switch off -output_folder other_method3
```
 
### Drawing:
#### Input & Output:
same as 'draw' command , input only change -method 4
#### command example:
```
python3 MotifCluster/MotifCluster.py draw -step1_folder other_method3 -inputbed human_chr12_origin.bed -inputcsv result_draw.csv -method 4 -output_folder drawing_m3 -start 6716500 -end 6724000
```
#### Example description:
* The figure below shows Method b2, characterized by the without weights but including cluster merging within the human genome region chr12:6,716,600-6,724,000 which are the ZNF410 binding clusters on the CHD4 promoter region. The x-axis denotes coordinates ranging from 6,717,000 to 6,724,000 on chromosome 12, and the y-axis quantifies the weight of each peak. The diagram consists of 12 lines and illustrates data grouped into ten Gassian components with one union-split and a merge, although no weights information.	

<p align="center">
<img src="./README_images/draw_figure-3.png" width=60% height=60%>
</p>


---


### Method c:  With Peak Intensity, No Cluster Merge
### Description:
This displays the results for Method c: has union-split with utilizing weight information but without merge clusters.
### Step 1：
#### Input & Output:
* Input files: same as Motif-Cluster method's step 1 command.    
   * Input parameters:-merge_switch off  -weight_switch on.    
* Output: Same format as Motif-Cluster method's step 1 command, only file name different, now is result_union.csv, result_draw_union result_middle_union.csv (compared with Motif-Cluster method step 1's result.csv, result_draw.csv, result_middle.csv)
#### Command example:
 
	python3 MotifCluster/MotifCluster.py cluster_and_merge -input human_chr12_origin.bed -merge_switch off  -weight_switch on -output_folder other_method4
	python3 MotifCluster/MotifCluster.py cluster_and_merge -input human_chr12_origin.bed -merge_switch off  -weight_switch on -output_folder other_method4 -start 6716500 -end 6724000

Use either of the commands one time	
Difference between two commands: command the -start -end can only process part of the chr12.bed files.
### Step 2：
#### Input & Output:
* Same as Motif-Cluster method's step 2 command, input -weight_switch: on, output files same format.
#### command example:
``` 
python3 MotifCluster/MotifCluster.py  calculate_score -step1_folder other_method4 -input_bed human_chr12_origin.bed -input_result result_union.csv -input_middle result_middle_union.csv -weight_switch on -output_folder other_method4
``` 
### Drawing:
#### Input & Output:
* same as 'draw' command , input only change -method 5
#### command example:
```
python3 MotifCluster/MotifCluster.py draw -step1_folder other_method4 -inputbed human_chr12_origin.bed -inputcsv result_draw_union.csv -method 5 -output_folder drawing_m4 -start 6716500 -end 6724000
```
#### Example description:
* The figure below illustrates Method c, which displays weights' information without cluster merging in the human genome region chr12:6,716,600-6,724,000, corresponding to the ZNF410 binding clusters on the CHD4 promoter region. The x-axis represents coordinates from 6,717,000 to 6,724,000 on chromosome 12, while the y-axis measures the weight of each peak. This 11-line graph depicts the data as weighted groups, with ten distinct groups and one union-split, yet no clusters are merged.


<p align="center">
<img src="./README_images/draw_figure-4.png" width=60% height=60%>
</p>


---

Utility Functions (Optional)
---
### Sorting And Filtering Bed File Function:
### Description:
This sort_and_filter_bedfile command include two sub functions, you can decide sorting bed file and/or filtering by p-value.
### Overview:  

     usage: python3 MotifCluster/MotifCluster.py sort_and_filter_bedfile -input_name -output_name [-sort_bed] [-filter_pvalue]
    
     required arguments: 
     -input_name    FILENAME,   FILENAME: your input file name, the file should be put into the input_files folder.    
                                      (located: MotifCluster/input_files)    
     -output_name   FILENAME,   FILENAME: your customized output file name, the file automatically 
                                      put into the MotifCluster/utility/utility_output folder.
     -sort_bed      BOOL,       BOOL: True means sort bed file, False means do not sort bed file
     -filter_pvalue PVALUE,     PVALUE:  None means no need process filtering, others means filter only keep pvalue <= PVALUE

### Input:
    bed file
* Example description
   * Input parameter: bed file which needs the following ordered columns: chrom, chromStart,chromEnd, sequence,,strand,,P-value. (Note: P-value column is 8th column)
* test.bed shown as below:
 ```
chr16	62877	62887	AGCCTTAGCCT		+		P-value=0.02
chr16	65789	65799	TGCCCGGGCCC		-		P-value=0.000201
chr16	61384	61394	GGCCCCAGCCC		-		P-value=1.83e-06
chr16	62064	62074	GGCTTTGGCCC		+		P-value=1.77e-05
chr16	62660	62670	GGCCTGGGCTC		-		P-value=1e-05
 ```
### Command example:
    python3 MotifCluster/MotifCluster.py sort_and_filter_bedfile -input_name test.bed -output_name test_sort_filter.bed -sort_bed -filter_pvalue 0.01
    python3 MotifCluster/MotifCluster.py sort_and_filter_bedfile -input_name sorted_chr16.bed -output_name test_filter.bed -filter_pvalue 0.01
    python3 MotifCluster/MotifCluster.py sort_and_filter_bedfile -input_name test.bed -output_name test_sort.bed -sort_bed
### Output: 
Using only sorting function:  
 ```
chr16	61384	61394	GGCCCCAGCCC		-		P-value=1.83e-06
chr16	62064	62074	GGCTTTGGCCC		+		P-value=1.77e-05
chr16	62660	62670	GGCCTGGGCTC		-		P-value=1e-05
chr16	62877	62887	AGCCTTAGCCT		+		P-value=0.02
chr16	65789	65799	TGCCCGGGCCC		-		P-value=0.000201
 ```
Using only filtering function:  
 ```
chr16	65789	65799	TGCCCGGGCCC		-		P-value=0.000201
chr16	61384	61394	GGCCCCAGCCC		-		P-value=1.83e-06
chr16	62064	62074	GGCTTTGGCCC		+		P-value=1.77e-05
chr16	62660	62670	GGCCTGGGCTC		-		P-value=1e-05
 ```
Using sorting function and fitering function together:
 ```
chr16	61384	61394	GGCCCCAGCCC		-		P-value=1.83e-06
chr16	62064	62074	GGCTTTGGCCC		+		P-value=1.77e-05
chr16	62660	62670	GGCCTGGGCTC		-		P-value=1e-05
chr16	65789	65799	TGCCCGGGCCC		-		P-value=0.000201
 ```


---

### Bed File Simulation Function: 
### Description:
This simulation command generates a BED file using configurable parameters.The resulted cluster number and cluster size in each cluster will be summarized in a simulation statistic file  (simulation_stat.txt). Users do not need to directly control the expected cluster distribution; instead, they can adjust the parameters in utility/simulation_parameters.json.

### Overview:  

     usage: python3 MotifCluster/MotifCluster.py MotifCluster simulation -output_name

     required arguments:  
     -output_name FILENAME,  FILENAME: your customized output file name; the file is automatically
                                       saved to the utility_output folder.


### Input:
    Configuration JSON file
* Example description:
   * Input parameter: a JSON file with all parameters pre-configured. You also can modify the values and generate the BED file directly.

   * This `simulation_parameters.json` file shown below was used for our ZNF410 simulation benchmarking experiments.
 ```
    "MU_SIGMA": [
        [33,  9.9],
        [66,  12.9],
        [100, 14.5],
        [138, 15.6],
        [183, 18.3],
        [233, 19.9],
        [287, 20.9],
        [343, 22.5],
        [404, 22.6],
        [465, 21.3]
    ],
    "CHROME": "chr12",
    "MAX_AXIS": 300000,
    "MAX_CLUSTER_SIZE": 20,
    "INIT_MIDDLE_AXIS": 8,
    "MIN_PVALUE": 3e-10,
    "MAX_PVALUE": 1e-3,
    "FILTERING_OUT_MIN_GAP": 501,
    "FILTERING_OUT_MAX_GAP": 700,
    "MIDDLE_AXIS_TO_START_AXIS_DISTANCE": 8,
    "MIDDLE_AXIS_TO_END_AXIS_DISTANCE": 9
 ```
Below is the JSON parameters explanation table of this Bed File Simulation Function for your understanding.
| JSON Parameter | Description |
| --- | --- |
| `MU_SIGMA` | Gaussian components (mean, standard deviation pairs) |
| `CHROME` | Chromosome name; used only for BED file labeling |
| `MAX_AXIS` | Maximum genome coordinate (starts from 0). Note: The actual genome length may slightly exceed this value, as the last cluster is allowed to end naturally beyond the boundary. |
| `MAX_CLUSTER_SIZE` | Maximum allowed cluster size |
| `INIT_MIDDLE_AXIS` | Center position index of each motif. this example above shows a motif of length 17 with 8 flanking bases on each side, set to 8 |
| `MIN_PVALUE` | Minimum p-value threshold |
| `MAX_PVALUE` | Maximum p-value threshold |
| `FILTERING_OUT_MIN_GAP` | Minimum distance to represent non-clustered regions |
| `FILTERING_OUT_MAX_GAP` | Maximum distance to represent non-clustered regions |
| `MIDDLE_AXIS_TO_START_AXIS_DISTANCE` | Distance from the center axis to the motif start position. Calculated as `(end - start) // 2`. For a motif of length 17 (e.g. start=0, end=17): `17 // 2 = 8` |
| `MIDDLE_AXIS_TO_END_AXIS_DISTANCE` | Distance from the center axis to the motif end position. Calculated as `(end - start) // 2 + (end - start) % 2`. For a motif of length 17: `8 + 1 = 9` |


### Command example:
    python3 MotifCluster/MotifCluster.py simulation -output_name simulation.bed

### Output: 
Produced a simulated BED file, a simulation statistics file: stored in the MotifCluster/utility/utility_output folder.
* e.g. simulation_example.bed: 
 ```
chr6	0	17					P-value=0.0003417885733312685
chr6	345	362					P-value=0.0009453865844609411
chr6	673	690					P-value=0.00016734120267639522
...
 ```
* e.g. simulation_stat.txt shown as below:
 ```
# binding site: 1177
# cluster: 126
cluster_size cluster_count
1 9
2 6
3 8
4 8
5 9
6 5
...
 ```

---

### Genome File Simulation Function: 
#### (Outputs: genome file, corresponding BED file, and CSV file)
### Description:
This simulation command generates a genome file (including a BED file) of a defined length (maximum coordinates), based on a provided real BED file. The resulting cluster count and cluster sizes are summarized in a simulation statistics file (simulation_stat.txt). Users do not need to directly control the expected cluster distribution; instead, they configure the genomic size and gap parameters directly in utility/simulation_parameters_for_compare.json. The provided BED file can be short and contain only a few binding site examples.

### Overview:  

     usage: python3 MotifCluster/MotifCluster.py MotifCluster simulation_for_compare -output_name -bed_file

     required arguments:  
     -output_name FILENAME,  FILENAME: your customized output .fa file; the file is automatically
                                       saved to the utility_output folder.
     -bed_file    FILENAME,  FILENAME: your input BED file; the file must be placed in the input_files folder
                                      (located: MotifCluster/input_files).


### Input:
    BED file:
    Provide a BED file containing the motifs you want to simulate.

    Configuration JSON file:
* Example description:
   * Input parameter: a JSON file with all parameters pre-configured. You also can modify the values and generate the genome file directly.
   `INIT_MIDDLE_AXIS`, `MIDDLE_AXIS_TO_START_AXIS_DISTANCE`, `MIDDLE_AXIS_TO_END_AXIS_DISTANCE`,
   `MIN_PVALUE`,`MAX_PVALUE` are derived automatically from the input BED file and do not need to be specified. `MU_SIGMA` entries follow the format `[Mu[i], Sigma[i]]`, representing the mean and standard deviation.


  * This `simulation_parameters_for_compare.json` file shown below was used for our PHB1 simulation benchmarking experiments.
    ```
    {
        "MU_SIGMA": [
            [2,  2.3],
            [35,  16.4],
            [85, 17.1],
            [130, 18.9],
            [180, 19.1],
            [238, 21.1],
            [298, 21.3],
            [353, 20.3],
            [410, 21.6],
            [468, 19.1]
        ],
        "CHROME": "chr16",
        "MAX_AXIS": 300000,
        "MAX_CLUSTER_SIZE": 20,
        "INIT_MIDDLE_AXIS": "none",
        "MIN_PVALUE": "none",
        "MAX_PVALUE": "none",
        "FILTERING_OUT_MIN_GAP": 501,
        "FILTERING_OUT_MAX_GAP": 2000,
        "MIDDLE_AXIS_TO_START_AXIS_DISTANCE": "none",
        "MIDDLE_AXIS_TO_END_AXIS_DISTANCE": "none"
    }

    ```
Below is the JSON parameters explanation table of this Genome File Simulation Function for your understanding.
| JSON Parameter | Description |
| --- | --- |
| `MU_SIGMA` | Gaussian components (mean, standard deviation pairs)  |
| `CHROME` | Chromosome name; used only for BED file labeling |
| `MAX_AXIS` | Maximum genome coordinate; the actual genome length may slightly exceed this value, as the last cluster is allowed to end naturally beyond the boundary. |
| `MAX_CLUSTER_SIZE` | Maximum allowed cluster size |
| `INIT_MIDDLE_AXIS` | Set to `"none"`; this command derived automatically from the input BED file |
| `MIN_PVALUE` | Set to `"none"`; this command derived automatically from the input BED file |
| `MAX_PVALUE` | Set to `"none"`; this command derived automatically from the input BED file |
| `FILTERING_OUT_MIN_GAP` | Minimum distance to represent non-clustered regions |
| `FILTERING_OUT_MAX_GAP` | Maximum distance to represent non-clustered regions |
| `MIDDLE_AXIS_TO_START_AXIS_DISTANCE` | Set to `"none"`; derived automatically from the input BED file |
| `MIDDLE_AXIS_TO_END_AXIS_DISTANCE` | Set to `"none"`; derived automatically from the input BED file |


### Command example:
    python3 MotifCluster/MotifCluster.py simulation_for_compare -output_name simulation_compare.fa -bed_file chr16.bed

### Output:
Produces a genome file (.fa), a BED file, a CSV file, and a TXT file, using the motifs provided in the input BED file. All outputs are stored in the MotifCluster/utility/utility_output folder.


* e.g. Genome file: simulation_compare.fa shown as below:   
 ```
>simulated_genome_reference
GGTCTTGGCCCCCTCCCAAAGATTCCAGGGACTCCTAGACTCATATTTACAGCATCTTCCGATTACTATCACCAACGCGGGGTAGTGGACATAGCGTGCTACGGAGACCCCTC...
 ```
* e.g. BED file: simulation_compare.bed shown as below:   
 ```
chr16	142	153	AGCCCAGGCCC		+		P-value=3.64e-06
chr16	276	287	GGCCCCGGCCC		+		P-value=1.53e-07
chr16	398	409	GGTCTGAGCCC		+		P-value=3.32e-05
...
 ```
* e.g. CSV file: simulation_compare.csv shown as below: Last column indicates the cluster id each motif belongs to.
 ```
142,153,AGCCCAGGCCC,+,1
276,287,GGCCCCGGCCC,+,1
398,409,GGTCTGAGCCC,+,1
...
 ```
* e.g. simulation statistics file: simulation_stat_for_compare.txt shown as below:
 ```
# binding site: 1438
# cluster: 131
cluster_size cluster_count
1 5
2 7
3 11
4 5
...
```
## Citation
If you use Motif-Cluster in your research, please cite: (APA style)
> Zhou, M., & Yao, Q. (2026). Motif-Cluster: Motif driven prioritization of transcription factor binding clusters. PLOS Computational Biology, 22(8), e1014639. https://doi.org/10.1371/journal.pcbi.1014639
