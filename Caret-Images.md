**Author**: Antonia Kaczkurkin
**Date**: 05/04/2018   
**Replicator**: Sophia Park
**Goal**: To generate brain images using Caret 

## Download Caret & Ted's Template 
1. Download caret: http://brainvis.wustl.edu/wiki/index.php/Caret:Download   
2. Download the templates that Ted uses, then:   
     1. Go to /Applications/caret/data_files/standard_mesh_atlases/  
     2. Make a new folder called "standard_mesh_atlases_TED" in this directory, so that you don't overwrite the default templates.  

## Configurations and Settings in Caret   
1. Open Caret (Applications/caret/bin_macosx64/caret5)    
2. If opening a spec file for the first time:  
     1. Go to File -> Open Spec file...  
     2. /Computer/Applications/caret/data_files/standard_mesh_atlases/standard_mesh_atlases_TED /Human.PALS.LEFT  
     3. Load  
3. Or if you have already opened a spec file before:  
     1. File -> Open recent Spec file -> /standard_mesh_atlases_TED/Human.PALS.LEFT  
     2. Load  
4. Go to Attributes -> Map volume(s) to surface(s)  
     1. Choose Metric -> Next  
     2. Click on "Add Volume from disk"    
        a. Navigate to where you saved the NMF nii files   
        b. Choose all the *.nii files you want to load   
        c. Open   
        d. Next   
     3. Click on "Map to caret with atlas"  
        a. Space: Choose FLIRT  
        b. Atlas: Choose the hemisphere that matches the spec file you loaded (LEFT hemisphere).  
        c. Only select "Show Mapping to Average Fiducial Surface" (the first button).  
        d. Okay  
        e. Next  
     4. Data File naming  
        a. Don't change anything  
        b. Next  
     5. Mapping Algorithm  
        a. Choose: METRIC_MAXIMUM_VOXEL  
        b. Next  
        c. Finish  
        d. Wait for the summary box to appear. Close.  
5. On the caret diaglog box:  
     1. Click on D/C  
     2. Primary Overlay, Data type: Choose Metric.  
     3. Use the M and L buttons at the top of the screen to switch views quickly.  
     4. At the top of the D/C page, change Page Selection to Metric Settings  
        a. Click on User scale, play with Pos Min/Max to get a good view of the results.  
        b. Change color palette, if desired  
        c. Display mode = Positive, Negative, or Both (depends if you have positive and negative results).  
        d. Check the box "Display color bar"  
6. OPTIONAL: Custom color palettes in caret:  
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

## Capture high resolution pictures
Once you are happy with the settings above:
1. go to File -> Capture image of window
1. Check "Popup Dialogue to Adjust Captured Image Size"
1. Check "Save to File"
1. Click on "Name..."
1. Navigate to folder where you want to save the image and name it. Choose Save to close window.
1. Click on "Capture"
1. When the image size box appears, change resolution to 300 Pixels/inch and choose OK.
1. File should be saved in the folder you specified.