**Author**: Antonia Kaczkurkin  
**Date**: 05/04/2018   
**Replicator**: Sophia Park  
**Goal**: To generate brain images using Caret (a free, open-source, software package for structural and functional visualization of the cerebral and cerebellar cortex).

## Download the 64-bit version of Caret for Mac & Ted's smooth brain templates 
1. Download caret at http://brainvis.wustl.edu/wiki/index.php/Caret:Download   
2. Download the smooth brain templates that Ted uses:  
   `sftp {username}@chead.uphs.upenn.edu`  
   `cd /data/joy/BBL/tutorials/exampleData/CaretTemplates`  
   `get standard_mesh_atlases_TED`  
3. Next, put Ted's templates in the Caret folder:   
     1. On your local computer, go to `/Applications/caret/data_files/standard_mesh_atlases/`  
     2. Move the folder you downloaded ("standard_mesh_atlases_TED") into this directory, but don't overwrite the default templates ("standard_mesh_atlases").  
     3. You should now have Ted's templates for the left and right brain as well as the file "atlases.csv" in this folder.  
4. NOTE: You need to warp your .nii files into MNI space for Caret. See NMF tutorial for instructions.

## Configurations and settings in Caret   
1. Open Caret: `Applications/caret/bin_macosx64/caret5`    
2. If opening a spec file (brain template) for the first time:  
     1. Go to File -> Open Spec file...  
     `/Computer/Applications/caret/data_files/standard_mesh_atlases/standard_mesh_atlases_TED/Human.PALS.LEFT`  
     3. Open
     4. Load  
3. Or if you have already opened a spec file before:  
     1. File -> Open recent Spec file -> `/standard_mesh_atlases_TED/Human.PALS.LEFT`  
     2. Load  
4. Go to Attributes -> Map volume(s) to surface(s)  
     1. Data Mapping Type  
        a. Choose Metric  
        b. Next  
     2. Volume Selection  
        a. Click on "Add Volumes from disk"  
        b. Navigate to where you saved the image files on your local computer   
        c. Choose all the files you want to load   
        d. Open   
        e. Next   
     3. Spec File and Surface Selection  
        a. Click on "Map to Caret With Atlas" (Note: if this button cannot be selected, then you are probably missing the atlases.csv in the templates folder).  
        b. Space: Choose FLIRT  
        c. Atlas: Choose the hemisphere that matches the spec file you loaded (e.g., LEFT hemisphere).  
        d. Only select "Show Mapping to Average Fiducial Surface" (the first button).  
        e. Okay  
        f. Next  
     4. Data File naming  
        a. Don't change anything  
        b. Next  
     5. Mapping Algorithm  
        a. The user should determine which mapping algorithm to choose based on the goal of the projection (but for NMF we typically use METRIC_MAXIMUM_VOXEL)  
        b. Next  
        c. Finish  
        d. Wait for the summary box to appear. Close.  
5. To see the loaded image:  
     1. Click on D/C in the upper right hand corner of the image window. This will open the Display Control window.
        1. In the Primary Overlay section, under the Data Type drop down menu, choose Metric 
        2. At the top of the D/C window, change the Page Selection drop down menu to Metric Settings. Possible options:  
           a. Click on User scale, play with Pos Min/Max to get a good view of the results  
           b. Use the drop down Palette menu to change the color palette, if desired  
           c. Display mode = Positive, Negative, or Both (depends if you have positive and negative values)  
           d. You also have the option to check the box "Display color bar"  
     2. Back in the image window, use the M and L buttons at the top of the image window to switch between medial and lateral views  
       a. NOTE: If you click directly on the brain image, it will create small green squares which are difficult to get rid of. If you want to rotate the image without creating green squares, click and drag your cursor on the black background to rotate the brain.

## Optional: Custom color palettes in Caret  
1. Go to Attributes  
2. Palette  
3. Edit...  
4. New...  
5. Give it a name, then click on OK  
6. Choose either "New Empty Palette" for a blank palette or "Copy Palette" if you are adjusting an existing palette  
7. Click on the + sign to add rows or - to delete rows. 
8. Click on the color button (may say "missing" at first) to change colors  
9. NOTE: the numbers next to the palette color names define the range of the palette. Depending on the data you want to plot, you may need to do trial and error to get these numbers to cover the range of your data.  
10. When done adjusting colors, take a screen shot (command-shift-4) to document the palette colors and numbers to recreate later. The palette will not be saved when you close Caret or load a new spec file.  
11. To apply to your image:  
    a. Click on D/C  
    b. Change Page Selection to Metric Settings  
    c. Your palette should now appear in the Palette dropdown menu.  
    d. You may need to choose Positive only if your palette range only contains positive numbers.  

## Capture high resolution Caret images 
Once you are happy with the settings above:
1. Go to File -> Capture image of window
2. Check "Popup Dialogue to Adjust Captured Image Size"
3. Check "Save to File"
4. Click on "Name..."
5. Navigate to the folder where you want to save the image and name it. Choose Save to close window.
6. Click on "Capture"
7. When the image size box appears, change resolution to 300 Pixels/inch and choose OK.