Author: Antonia Kaczkurkin    |    Date: Dec. 13, 2017.     |     Replicator: Robert 

WORK IN PROGRESS

## Goal
 To 

## Published examples
1. Nassar,† R., Kaczkurkin,† A. N., Xia, C., Sotiras, A., Pehlivanova, M., Moore, T. M., Garcia de La Garza, A., Roalf, D. R., Rosen, A., Lorch, S., Ruparel, K., Shinohara, R. T., Davatzikos, C., Gur, R. C., Gur, R. E., & Satterthwaite, T. D. (under review). Gestational age is dimensionally associated with structural brain network abnormalities in adolescence. Manuscript under review at Cerebral Cortex. 
†Denotes shared first authorship and equal contribution


# T1 NMF Analysis Steps

## PREP DATA

1. Use the script "DataPrep.R" to preprocess the data. This script will:
   a. Load all data files
   b. Transform age from months to years
   c. Recode male as 0 and female as 1
   d. Merge the data files
   e. Exclude based on healthExcludev2 and t1Exclude (and calculate how many are missing at each step)
   f. Save the .rds subject level data file
   g. Save the list of the bblids and scanids for the final sample (n=1396)
   h. Exclude those on psychiatric psychotropic meds and save as a separate data file for sensitivity analyses.

## CREATE MODALITY-SPECIFIC MASKS

1. Use the scripts "MakeCtMask," "MakeRavensMask," and "MakeGmdMask" to create modality-specific masks.
   NOTE: For the Ravens and GMD masks, we decided not to include cerebellum.
2. The Ravens script will:
   a. Combine the cortical and subcortical priors (areas of coverage).
   b. Threshold at .01 and binarize to create a liberal mask with continuous coverage and few holes.
   NOTE: Tests revealed that the NMF components were cleaner with this liberal mask than with a mask that was created with Phil?s method.
3. The CT and GMD scripts will:
   a. Input the images that passed QA
   b. Based on Phil's note that values less than .1 (especially 0s) can be problematic for CT data in particular, create a coverage mask for each sub\
ject that removes <.1 values.
      1. Phils says "You want to avoid voxels where the data is all or mostly 0. That causes problems for any regression type model." Phil said this \
is mostly important for CT data.
   c. Average all individual subject masks together.
   d. Binarize and threshold the averaged mask.
      1. We decided to use a threshold of .9 for the CT mask, which is conservative but Ted liked the output.
      2. The GMD mask uses a threshold of .6 to achieve a balance between being as liberal as possible but not trying not to include white matter.
   e. For the GMD data only, mask the .6 threshold mask by a CorticalSubcortical mask to remove brainstem and cerebellum.
4. Look at the masks
   fslview /data/joy/BBL/studies/pnc/template/pnc_template_brain_2mm.nii.gz coverageMask.nii.gz n1396_gmdMask_thr6_2mm.nii.gz n1396_gmdMask_thr6_2mm_\
withCerebellumBrainstem.nii.gz &

## NMF ANALYSES

1. Look for missing data using the scripts, "FindMissingCt.sh," "FindMissingRavens.sh," "FindMissingGmd.sh".
   a. This script will output a file in subjectData only if missing data is found.
2. Smooth the data and save the filenames into text files for zipping the data using the scripts, "Smooth_Ct.sh" "Smooth_Ravens.sh" "Smooth_Gmd.sh"
   a. To check that the correct number of smoothed files are in the directory: ls -1 | wc -l
   NOTE: We settled on 4mm FWHM smoothing for CT and 8mm FWHM smoothing for Ravens and GMD.
3. Zip the files using the script "ZipFiles.sh".
4. Then copy them to CBICA
      ssh kaczkura@cbica-cluster.uphs.upenn.edu
      sudo -u pncnmf sudosh
      scp -r akaczkurkin@chead.uphs.upenn.edu:/data/joy/BBL/projects/pncNmf/images/n1396_CtData_smoothed4mm.tar.gz /cbica/projects/pncNmf/n1396_t1NMF\
/images/CT_smoothed4mm
      scp -r akaczkurkin@chead.uphs.upenn.edu:/data/joy/BBL/projects/pncNmf/images/n1396_RavensData_smoothed8mm.tar.gz /cbica/projects/pncNmf/n1396_t\
1NMF/images/Ravens_smoothed8mm
      scp -r akaczkurkin@chead.uphs.upenn.edu:/data/joy/BBL/projects/pncNmf/images/n1396_GmdData_smoothed8mm.tar.gz /cbica/projects/pncNmf/n1396_t1NM\
F/images/GMD_smoothed8mm
5. Extract the files (can also delete the tar file)
      tar -xvf n1396_CtData_smoothed4mm.tar.gz
      rm n1396_CtData_smoothed4mm.tar.gz
      ls -1 | wc -l
6. Permissions
      1. If you need to allow others permission to access the directory, use:
      chmod 777 CT_smoothed4mm/
7. Copy the list of bblids and scanids from chead to cbica.
      Full sample:
        scp -r akaczkurkin@chead.uphs.upenn.edu:/data/joy/BBL/projects/pncNmf/subjectData/n1396_T1_bblids_scanids.csv /cbica/projects/pncNmf/n1396_t1\
NMF/subjectData
      Train:
        scp -r akaczkurkin@chead.uphs.upenn.edu:/data/joy/BBL/projects/pncNmf/subjectData/n699_T1_train_bblids_scanids.csv /cbica/projects/pncNmf/n13\
96_t1NMF/subjectData
      Test:
        scp -r akaczkurkin@chead.uphs.upenn.edu:/data/joy/BBL/projects/pncNmf/subjectData/n696_T1_test_bblids_scanids.csv /cbica/projects/pncNmf/n139\
6_t1NMF/subjectData
8. Create a text file with the image paths on CBICA. See script "GetFilePaths.sh" on cbica.
9. Copy the mask from chead to cbica
      scp -r akaczkurkin@chead.uphs.upenn.edu:/data/joy/BBL/projects/pncNmf/masks/ctMask/n1396_ctMask_thr9_2mm.nii.gz /cbica/projects/pncNmf/n1396_t1\
NMF/masks
      scp -r akaczkurkin@chead.uphs.upenn.edu:/data/joy/BBL/projects/pncNmf/masks/ravensMask/n1396_ravensMask_thr01_2mm.nii.gz /cbica/projects/pncNmf\
/n1396_t1NMF/masks
      scp -r akaczkurkin@chead.uphs.upenn.edu:/data/joy/BBL/projects/pncNmf/masks/gmdMask/n1396_gmdMask_thr6_2mm.nii.gz /cbica/projects/pncNmf/n1396_\
t1NMF/masks
10. Run the sge commands for submit_script_extractBasesMT.sh using the "Run_NMF_*.sh" scripts to set up and run this script for multiple components.
    a. Be sure to check that the output directory for the error files is correctly specified in submit_script_extractBasesMT.sh.
11. Look at the results on cbica
    cd /cbica/projects/pncNmf/n1396_t1NMF/results/CT/
    fslview /cbica/projects/pncNmf/n1396_t1NMF/images/pnc_template_brain_2mm.nii.gz $(for i in {1..18}; do echo `ls NumBases18/OPNMF/niiImg/Basis_${i\
}.nii ` -b 0.004,0.04 -l Hot ; done) &
12. Calculate reconstruction error:
   a. After running a range of components (2-30, evens), you need to calculate the reconstruction error to help you to determine the ideal number of \
components to use.
         ssh kaczkura@cbica-cluster.uphs.upenn.edu
         sudo -u pncnmf sudosh
         cd /cbica/projects/pncNmf/n1396_t1NMF/scripts
         matlab -nodesktop
         addpath('/sbia/sbiasfw/external/matlab/extras/nifti/20130306/')
         calcRecError_CT
   b. The script will run for a few minutes and then the reconstruction error figures will be saved as .png files in the scripts folder.
   c. Move the gradient figures to chead (since sudo doesn't allow -Y to see figures and sftp on cbica doesn't seem to work):
        scp reconstructionError_CT.png akaczkurkin@chead.uphs.upenn.edu:/data/joy/BBL/projects/pncNmf/tablesFigures
        scp reconstructionErrorGradient_CT.png akaczkurkin@chead.uphs.upenn.edu:/data/joy/BBL/projects/pncNmf/tablesFigures
   d. Use firefox to view on chead and sftp to copy them to local computer.
   e. We calculate the reconstruction error as the Frobenius between the data and the estimated non-negative approximation.
      1. At the end, two figures are produced. The first gives the reconstruction error as a function of the estimated number of components, while th\
e second one gives its gradient.
      2. Look at the gradient plot (the one increasing): the aim is to find the "elbow" of the plot, i.e., when the change seems to saturate. This is\
 your ideal number of components.
   NOTE: We chose the following final components for each modality:
   a. CT: 18 (Aris preferred this over 22 because it is consistent with his PNAS paper)
   b. Ravens: 26 (Aris preferred 26 components over 22 components since more components are more distinguishable from each other)
   c. GMD: There may be problems applying NMF to GMD due to the very restrictive mask required to remove white matter.
13. Once you've decided on the ideal component number, update the script "formatNmfData.m" to convert the .mat output to .csv where each component eq\
uals one column (the output will be in results/NumBases26/OPNMF).
    cd /cbica/projects/pncNmf/n1396_t1NMF/scripts
    matlab -nodesktop
    formatNmfData_CT
    exit
14. Add bblid names to the .csv file
    a. Aris says it is safe to assume that the output file is in the exact same order as the bblid list used to run NMF.
       1. Use cbind to combine the bblids and results using the script "Add_bblids.R".
15. Copy to chead
      scp n1396_Nmf18Bases_CT_bblids.csv akaczkurkin@chead.uphs.upenn.edu:/data/joy/BBL/projects/pncNmf/subjectData
      scp n1396_Nmf26Bases_Ravens_bblids.csv akaczkurkin@chead.uphs.upenn.edu:/data/joy/BBL/projects/pncNmf/subjectData
16. Merge the NMF and subject data with the script on chead, "MergeNmfSubjData.R".
17. Run the gam models and FDR correct the p-values using the script "GamAnalyses.R".


 briefly describe the appropriate shape, class, and dimensionality of expected input data.

## Path to example input data
every tutorial should have a small example dataset-- no more than n=20. Example data should be placed here /data/joy/BBL/tutorials/exampleData.

## Code
code should be in this tutorials repo and in /data/joy/BBL/tutorials/code.

## Syntax
 how do you call the command(s)? In what sequence? Should provide an example of calling the code using the example data.

## Output
simple but comprehensive description of the output, again with examples from the example data. Output generally should not be stored in the tutorials folder. Users should test code in their home or project directory.