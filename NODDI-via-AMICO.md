Author: Adam Pines									
Date: 10/30/17
Replicator: TBD


Goal: To run Neurite Orientation Dispersion and Density Imaging (NODDI) using Accelerated Microstructure Imaging via Convex Optimization (AMICO). NODDI allows you to obtain an orientation dispersion index, isotropic volume fraction, and neurite density from multi-shell diffusion data1. AMICO uses a linear system to fit models to the diffusion, which produces negligibly different final results from the original NODDI method, and reduces the time taken to do so by several orders of magnitude2.

Input data: Input data should be a multi-shell diffusion imaged time series. This will include at least one .nii or .nii.gz file, a .bvec file, and a .bval file. 

Input data path: /data/joy/BBL/tutorials/exampleData/AMICO_NODDI

Input code path: /data/joy/BBL/tutorials/code/AMICO_NODDI

Syntax: If data is already fully processed, skip to the fourth paragraph. To prepare data for NODDI, you’ll need to preprocess the diffusion data. The first step is topup, for which you’ll need at least one volume acquired with a different phase encoding direction to allow topup to account for phase encoding direction dependent distortions to the primary time series. There should also be an acquisition parameters file with at least two rows of four numbers. These numbers indicate phase encoding direction, as well as a calculation based off of the echo spacing and epi factor. If you don’t have this file, fear not, as you can calculate it. A brief and better explanation is available at https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/topup/Faq. 
After running topup, you can feed the output into eddy. More thorough explanations of topup and eddy are available on FSL’s website.  Quality assurance is also recommended; Mark Elliot has dti_qa_v4 (or v3) available in his scripts bin. As NODDI output is in subject sequence space, you’ll also want to coregister it to structural and then template space. The initial NODDI/grmpy pipeline used antsApplyTransforms to do this. 
	In summary, before actually running AMICO (which runs NODDI in its own way), ideally you’ll run qa, topup, eddy, and calculate the needed affine and warping (.mat files) from antsApplyTransforms from a b0 image, the subjects structural image, and a template image.
At this point, most of your work is done. Run amioGlobalInitialize.m before running subjects, and change the script “generate_AmicoM.pl” to direct it to your inputs (final diffusion-weighted image, final bvecs and bvals, binary brain mask). Note you’ll need to change the variables starting about 20 lines down, but also the input to AMICO_SetSubject to match your directory structure (i.e., so that the first input is the folder containing all of your subjects). Using a mask generated from the subject’s structural image and using antsApplyTransforms to bring the mask into sequence space is recommended. The README in the example folder will provide more detail on AMICO commands and dependents.
	Note: You’ll need more than default RAM to run eddy and AMICO, which take about 4 and .5 hours, respectively. Be sure to request more with qlogin or qsub by using h_vmem=8G,s_vmem=7.8G!
	Other Note: Inconveniently, the bvals in grmpy (and the example dataset) often come out 5-10 off of their actual value (i.e., 1995, 2000, 2005, and 2010 are in reality the same b-value). You can quickly round these to the nearest bval using another one of Mark Elliot’s scripts, bval_rounder. This feature is built into his dti_qa_v4 script.

Output: After running AMICO/NODDI, you should have scalar maps for FIT_dir, FIT_ICVF, FIT_ISOVF, FIT_OD, and a config file. ICVF corresponds to neurite density, OD to orientation dispersion, ISOVF to isotropic diffusion volume fraction, and fit to the actual calculated directionality of the fibers.

1.	 Zhang, H., Schneider, T., Wheeler-Kingshott, C. A., & Alexander, D. C. (2012). NODDI: practical in vivo neurite orientation dispersion and density imaging of the human brain. NeuroImage, 61(4), 1000–1016. https://doi.org/10.1016/j.neuroimage.2012.03.072

2.	 Daducci, A., Canales-Rodríguez, E. J., Zhang, H., Dyrby, T. B., Alexander, D. C., & Thiran, J.-P. (2015). Accelerated Microstructure Imaging via Convex Optimization (AMICO) from diffusion MRI data. NeuroImage, 105(Supplement C), 32–44. https://doi.org/10.1016/j.neuroimage.2014.10.026
