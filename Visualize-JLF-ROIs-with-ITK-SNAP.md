**Author**: Antonia Kaczkurkin  
**Date**: 06/04/2018   
**Replicator**: Adon Rosen  
**Goal**: To generate brain images using ITK-SNAP (a software application used to segment structures in 3D).

**NOTE: this approach is largely deprecated, and we suggest visualization with BrainNetViewer. Tutorial for that is pending from @zaixu.**

## Create a file with significant ROI names, p-values, and t-values

Example using data from the T1 Bifactors project:

1. Use the script `/data/jux/BBL/projects/pncT1AcrossDisorder/scripts/scripts_final/GamAnalyses_T1Bifactors_JLFct.R` to:  
   a. Load the subject data  
   b. Run GAM models with the JLF ROIs derived from cortical thickness data  
   c. Pull the FDR-corrected significant ROI names, p-values, and t-values into a data frame  
   d. Save as a .csv file  

## Create image
1. Clone the github folder:

```
   cd /data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures
```  
```
   git clone git@github.com:PennBBL/jlfVisualizer.git
```  
2. Load the functions in R (you don't need to change anything in this script)
```
   cd /data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/scripts/Rfunction
```  
```
   R
```  
```
   source("makeITKSnapColorTable.R")
```  
3. Load the .csv file with the significant ROI names, p-values, and t-values
```
   x <- read.csv("/data/jux/BBL/projects/pncT1AcrossDisorder/subjectData/n1394_T1_JLFforITK.csv", header=TRUE)
```  
4. Create the color table and key (tells you which colors go with which ROIs)
   These will be saved here: `/data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/scripts/Rfunction` and are named `T1Bifactors_jlf-ColorTable.txt` and `T1Bifactors_jlf-KEY.csv`  
   NOTE: minTmp refers to the range of the negative values you wan't to plot in blue (in this case, the negative t-values) and maxTmp is the range of the positive values to plot in yellow (the positive t-values). 
```
   writeColorTableandKey(x, 3, "T1Bifactors_jlf", minTmp=c(min(x[,3]), 0), maxTmp=c(0, max(x[,3])))
```  
5. Now make the color coordinated image using the script `makeZScoreJLFPNCTemplateImage.sh` (you don't need to change anything in this script). NOTE: the output is `outputImage.nii.gz` and will be in `/bash`  
```
   cd /data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/scripts/bash
```  
```
   ./makeZScoreJLFPNCTemplateImage.sh /data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/scripts/Rfunction/T1Bifactors_jlf-KEY.csv 4 1 Cortical
```  
6. Move the output to its own folder:
```
mv outputImage.nii.gz /data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/scripts/bash/JLF_lateral
```  
## Visualize JLF ROIs with ITK-SNAP
1. Now open up the image in ITK-SNAP (you may have to downgrade to XQuartz 2.7.8 to get this to work)
```
   ssh -Y {USERNAME}@chead.uphs.upenn.edu
```  
```
   cd /data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/scripts/bash/JLF_lateral
```  
```
   itksnap -g ../../../data/pnc_template_brain.nii.gz -s outputImage.nii.gz -l /data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/scripts/Rfunction/T1Bifactors_jlf-ColorTable.txt
```  
2. Change the appearance of the brain  
   a. In ITK-SNAP, click on Segmentation, Label Editor...  
   b. In the Available Labels box on the left, scroll to the bottom where it says "Label Nonsense"  
   c. Click on Label Nonsense and move the Opacity slide bar all the way to the right (Opacity: 255)  
   d. Click Close  
   e. On the main console window, click on Update in the lower left  

3. Take screen shot of the 3d brain image  
   a. Click and drag the image to the desired position (use two fingers to click and drag to zoom in)  
   b. Remove the crosshairs: Go to Tools -> Preferences -> Appearance -> 3D View -> Crosshair -> uncheck Visible -> Okay  
   c. Click on the camera icon on the lower part of the main console window (near Update).  
   d. Name the screenshot and save. It will be saved in: `/data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/data`  

## Make an medial image of just one hemisphere  
1. First create new JLF cortical lookup files with just one hemisphere or the other:  
```
    cd /data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/data
```  
```
    cat jlf_lookupCortical.csv | grep R_ > jlf_lookupCorticalR.csv
```  
```
    cat jlf_lookupCortical.csv | grep L_ > jlf_lookupCorticalL.csv
```  
2. Make the color coordinated image (the output is `outputImage.nii.gz` in `/bash` and will overwrite prior output images so move any previously created outputImage files to its own folder before running this code)  
```
    cd /data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/scripts/bash
```  
```
    ./makeZScoreJLFPNCTemplateImage.sh /data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/scripts/Rfunction/T1Bifactors_jlf-KEY.csv 4 1 CorticalR
```  
```
    mv outputImage.nii.gz /data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/scripts/bash/JLF_medial_R
```  
```
    ./makeZScoreJLFPNCTemplateImage.sh /data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/scripts/Rfunction/T1Bifactors_jlf-KEY.csv 4 1 CorticalL
```  
```
    mv outputImage.nii.gz /data/jux/BBL/projects/pncT1AcrossDisorder/TablesFigures/jlfVisualizer/scripts/bash/JLF_medial_L
```  
3. Open the image in ITK-SNAP, change the brain to opaque, and take a screen shot same as before.  
