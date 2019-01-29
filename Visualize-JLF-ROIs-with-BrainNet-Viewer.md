**Author**: Antonia Kaczkurkin  
**Date**: 12/8/2018   
**Replicator**: Zaixu Cui  
**Goal**: To generate brain images using BrainNet Viewer (a software application used to view structures in 3D).

NOTE: All code and data can be found here: `/data/joy/BBL/tutorials/code/BrainNetViewer/JLF_BrainNet`  

## Create a file with a list of the significant t-values and atlas index numbers  

Use the script [`GamAnalyses.R`](https://github.com/PennBBL/tutorials/blob/master/code/JLF_BrainNet_scripts/GamAnalyses.R) to:  
   a. Load the subject data and JLF atlas labels  
   b. Run GAM models with the JLF ROIs  
   c. Pull the FDR-corrected significant ROI names and t-values into a data frame  
   d. Merge with the JLF atlas file to add index numbers that correspond to the significant ROIs  
   e. Save just the t-values and index numbers as a .csv file  

## Create an image with t-values assigned to each significant region
Use the function [`AssignTValueToAtlas.m`](https://github.com/PennBBL/tutorials/blob/master/code/JLF_BrainNet_scripts/AssignTValueToAtlas.m) to assign the significant t-values to the JLF atlas for input into BrainNet Viewer.   

First, make sure your atlas is in .nii format (not .nii.gz).  
```
   cd /data/joy/BBL/tutorials/code/BrainNetViewer/JLF_BrainNet  
```  
```
   fslchfiletype NIFTI *.nii.gz  
```  
Run the function `AssignTValueToAtlas` using the script [`Run_AssignTValueToAtlas.m`](https://github.com/PennBBL/tutorials/blob/master/code/JLF_BrainNet_scripts/Run_AssignTValueToAtlas.m) but check that the paths are correctly specified before running  
```
   matlab -nodesktop
```  
```
   Run_AssignTValueToAtlas  
```  
This will output an image file (e.g. `JLFvol_signifROIs_mood.nii`) in the folder you specified.  

## Create a color palette  
Use the function [`SetColormap.m`](https://github.com/PennBBL/tutorials/blob/master/code/JLF_BrainNet_scripts/SetColormap.m) to create a custom color palette. Check that the paths are correctly specified before running  [`Run_SetColormap.m`](https://github.com/PennBBL/tutorials/blob/master/code/JLF_BrainNet_scripts/Run_SetColormap.m)  
```
   matlab -nodesktop
```  
```
   Run_SetColormap  
```  
This will output the colormap file (e.g. `autumn_colormap.txt`) in the folder you specified.  
NOTE: this colormap is specific to your results. If you run a new analysis, you will have to regenerate your colormap. 

## Adjust for identical t-values  
If there are identical t-values in two different regions, then the two regions will be treated as one large region. And if the two regions are in different hemispheres, one region will be moved to another hemisphere. For example, let's say region 115 in the left hemisphere and region 150 in the right hemisphere happen to have the same t-values. BrainNet will assume the two regions belong to the same hemisphere and plot them both on the right hemisphere. Then, we will find region 115 on the left hemisphere has disappeared.  

To correct for identical t-values, we need to slightly change the value of the region that disappears. If the t-value in region 115 is 8.95, we cant set it as 8.95+0.0001.  

Note: We cannot change the order of region 115. But changing the value of region slightly does not matter since we display the color according to the color.txt file we created, which is based on real values.  

Steps to correct for identical t-values:  
1. Create the colormap using real values as described in the previous steps.  
2. Then change the t-value of the region that disappears (e.g., region 115 in the example above), but keep its order the same.  
```
hdr=spm_vol('ct_signifROIs.nii');
ct_data=spm_read_vols(hdr);
atlas_hdr=spm_vol('mniJLF_LabelsWithWM.nii');
atlas_data=spm_read_vols(atlas_hdr);
Value = unique(ct_data(find(atlas_data==115)));
ct_data(find(atlas_data==115)) = Value + 0.0001; % May adjust this value (0.0001) for the specific situation, 
                                                 % We change the value, but cannot change the order
hdr.fname = '/data/jux/BBL/projects/ct_signifROIs_new.nii';
spm_write_vol(hdr, ct_data);
```  

## Visualize in BrainNet Viewer  
1. To open BrainNet Viewer on the server:  
```
   matlab -nodesktop
```  
```
   addpath(genpath('/data/joy/BBL/tutorials/code/BrainNetViewer/BrainNetViewer_20171031'))
```  
```
   BrainNet
```  
2. The BrainNet Viewer GUI will open.  
   a. File -> Load File  
   b. Surface: Select `/data/joy/BBL/tutorials/code/BrainNetViewer/BrainNetViewer_20171031/Data/SurfTemplate/BrainMesh_ICBM152.nv`  
   c. Mapping: Select `JLFvol_signifROIs_mood.nii` from the directory where you saved it  
   d. Ok  

3. The BrainNet Option box will open.  
   a. `Layout`: Choose Full View  
   b. `Volume`: ROI drawing  
   c. `Volume`: Next to "Color" click on the `Load` button and choose `autumn_colormap.txt` from the directory where you saved it  
   d. Ok  

4. Save image  
   a. File -> Save Image  
   b. File -> Exit  