Author: Antonia Kaczkurkin    |    Date: 05/09/2018     |     Replicator: Anup Sharma 

# T1 NMF Analysis Steps

## Goal
To implement non-negative matrix factorization (NMF), an advanced multivariate analysis technique for identifying brain regions that co-vary across individuals in a consistent way (Sotiras et al. 2015, 2017).

## Published examples
Nassar,† R., Kaczkurkin,† A. N., Xia, C., Sotiras, A., Pehlivanova, M., Moore, T. M., Garcia de La Garza, A., Roalf, D. R., Rosen, A., Lorch, S., Ruparel, K., Shinohara, R. T., Davatzikos, C., Gur, R. C., Gur, R. E., & Satterthwaite, T. D. (in press). Gestational age is dimensionally associated with structural brain network abnormalities across development. Cerebral Cortex.  
†Denotes shared first authorship and equal contribution

Pehlivanova, M., Wolf, D. H., Sotiras, A., Kaczkurkin, A. N., Moore, T. M., Ciric, R., Cook, P. A., Garcia de La Garza, A., Rosen, A., Ruparel, K., Sharma, A., Shinohara, R. T., Roalf, D. R., Gur, R. C., Davatzikos, C., Gur, R. E., Kable,^ J. W., & Satterthwaite,^ T. D. (in press). Diminished cortical thickness is associated with impulsive choice in adolescence. Journal of Neuroscience.  
^ Denotes shared last authorship

## Running NMF on CBICA

NOTE: NMF is run on CBICA because the scripts interface with programs developed by Aris Sotiras. The NMF project folder on CBICA (pncnmf) is only writable by those with read/write permission to pncnmf. To receive permission to write to this folder, see wiki: CBICA Group Access. 

*Input data*: NMF requires a .csv file with the paths to the smoothed brain images for each subject and a mask.  

*Path to example input data*: Example input file for 20 subjects is here: `/cbica/projects/pncNmf/NMFtutorial/subjectData/n20_CtPaths.csv`.

*Code*: The code to run NMF is in `/cbica/projects/pncNmf/NMFtutorial/scripts`.

*Syntax*: Follow these steps to run NMF:
```
ssh username@cbica-cluster.uphs.upenn.edu
```  
```
sudo -u pncnmf sudosh
```  
```
cd /cbica/projects/pncNmf/NMFtutorial/scripts
```  
1. First, check that the output directory for the error log files (lines 26 and 28) is correctly specified in `/cbica/projects/pncNmf/NMFtutorial/scripts/submit_script_extractBasesMT.sh`  
2. Second, make sure your email address is correctly specified in `submit_script_extractBasesMT.sh`.  On line 31, replace {YOUR EMAIL ADDRESS HERE} with the email address where you want to receive alerts about the script starting and finishing.  
3. The script `Run_NMF_CT.sh` will run NMF for multiple component solutions (2-30, evens). To run the script type:
```
./Run_NMF_CT.sh
```  
4. The system will email you when each job is started and finished. You can also use `qstat` to see the status of your jobs (`qw`=queued and waiting, `r`=running).  
5. The amount of time this will take depends on how busy the cluster is, how quickly each job can be started, how many subjects you have, and how many components NMF is producing. The simplest case (2 components) takes less time, while more computationally demanding cases (30 components) take more time.  

## Calculate the reconstruction error
  
1. After running a range of components (2-30, evens), you need to calculate the reconstruction error to help you to determine the ideal number of components to use.  
```
ssh username@cbica-cluster.uphs.upenn.edu
```  
```
sudo -u pncnmf sudosh  
```
```
cd /cbica/projects/pncNmf/n1396_t1NMF/scripts  
```  
```
matlab -nodesktop
```  
```
addpath('/sbia/sbiasfw/external/matlab/extras/nifti/20130306/')
```  
```
calcRecError_CT
```  
OR
```
calcRecError_Ravens
```  
2. The script will run for a few minutes and then the reconstruction error figures will be saved as .png files in the folder: `/cbica/projects/pncNmf/n1396_t1NMF/figures`  
3. Move the gradient figures to chead:  
```
scp reconstructionError_CT.png username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/tablesFigures
```  
```
scp reconstructionErrorGradient_CT.png username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/tablesFigures
```  
```
scp reconstructionError_Ravens.png username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/tablesFigures
```  
```
scp reconstructionErrorGradient_Ravens.png username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/tablesFigures
```  
4. Use firefox to view on chead and sftp to copy them to local computer (if desired).  
5. We calculate the reconstruction error as the Frobenius between the data and the estimated non-negative approximation. At the end, two figures are produced. The first gives the reconstruction error as a function of the estimated number of components, while the second one gives its gradient. Look at the gradient plot (the one increasing): the aim is to find the "elbow" of the plot, i.e., when the change seems to saturate. This is your ideal number of components.  
  NOTE: We chose the following final components for each modality:  
  CT: 18 (Aris preferred the 18-component solution based on the reconstruction error figures. It is also consistent with his PNAS paper).  
  Ravens: 26 (Aris preferred the 26-component solution based on the reconstruction error figures. It is also consistent with the pncPreterm paper).  

*Output*: simple but comprehensive description of the output, again with examples from the example data.  Output generally should _not_ be stored in the tutorials folder.  Users should test code in their home or project directory. 

## Format the output
1. Once you've decided on the ideal component number, use the scripts `/cbica/projects/pncNmf/n1396_t1NMF/scripts/formatNmfData_CT.m` and `/cbica/projects/pncNmf/n1396_t1NMF/scripts/formatNmfData_Ravens.m` to convert the .mat output to .csv where each component equals one column (the output will be in `/cbica/projects/pncNmf/n1396_t1NMF/results/CT/NumBases18/OPNMF` or `/cbica/projects/pncNmf/n1396_t1NMF/results/Ravens/NumBases26/OPNMF`).  
```
cd /cbica/projects/pncNmf/n1396_t1NMF/scripts
```  
```
matlab -nodesktop
```  
```
formatNmfData_CT
```  
OR
```
formatNmfData_Ravens
```  
```
exit
```  

2. Add bblid names to the .csv file  
  a. The subjects in the output file are in the exact same order as the bblid list used to run NMF.  
  b. Use cbind to combine the bblids and components using the script `/cbica/projects/pncNmf/n1396_t1NMF/scripts/Add_bblids.R`  

3. Copy to chead  
```
scp n1396_Nmf18Bases_CT_bblids.csv username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/subjectData
```  
```
scp n1396_Nmf26Bases_Ravens_bblids.csv username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/subjectData
```  
4. Merge the NMF components and subject-level data of interest for your individual project.
