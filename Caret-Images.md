## Download Caret & Ted's Template 
1. Download caret: http://brainvis.wustl.edu/wiki/index.php/Caret:Download
2. Download the templates that Ted uses, then:   
   a. Go to /Applications/caret/data_files/standard_mesh_atlases/   
   b. Make a new folder called "standard_mesh_atlases_TED" in this directory, so that you don't overwrite the default templates.

## Configurations and Settings in Caret   
1. Open Caret (Applications/caret/bin_macosx64/caret5)   
2. If opening a spec file for the first time:   
   a. Go to File -> Open Spec file...   
   b. Computer/Applications/caret/data_files/standard_mesh_atlases/standard_mesh_atlases_TED /Human.PALS.LEFT   
   c. Load   
3. Or if you have already opened a spec file before:   
   a. File -> Open recent Spec file -> /standard_mesh_atlases_TED/Human.PALS.LEFT   
   b. Load   
4. Go to Attributes -> Map volume(s) to surface(s)    
   a. Choose Metric -> Next   
   b. Add Volume from disk    
        i. Navigate to where you saved the NMF nii files   
        ii. Choose all the *.nii files you want to load   
        iii. Open   
        iv. Next   
   c. Map to caret with atlas   
        i. Space: Choose FLIRT   
        ii. Atlas: Choose the hemisphere that matches the spec file you loaded (LEFT hemisphere).   
        iii. Only select "Show Mapping to Average Fiducial Surface" (the first button).   
        iv. Okay   
        v. Next   
   d. Data File naming   
        i. Don't change anything   
        ii. Next   
   e. Mapping Algorithm   
        i. Choose: METRIC_MAXIMUM_VOXEL   
        ii. Next   
        iii. Finish   
        iv. Wait for the summary box to appear. Close.   
5. On the caret diaglog box:   
   a. Click on D/C   
   b. Primary Overlay, Data type: Choose Metric.   
   c. Use the M and L buttons at the top of the screen to switch views quickly.   
   d At the top of the D/C page, change Page Selection to Metric Settings   
        i. Click on User scale, play with Pos Min/Max to get a good view of the results.   
        ii. Change color palette, if desired   
        iii. Display mode = Positive, Negative, or Both (depends if you have positive and negative results).   
        iv. Check the box "Display color bar"   
6. OPTIONAL: Custom color palettes in caret:   
   a. Go to Attributes   
   b. Palette    
   c. Edit...   
   d. New...   
   e. Give it a name, OK   
   f. Choose either "New Empty Palette" for a blank palette or "Copy Palette" if you are adjusting an existing palette   
   g. Click on the + sign to add rows or - to delete rows.   
   h. Click on the color button (may say "missing" at first) to change colors   
   * NOTE: the numbers next to the palette color names define the range of the palette. Depending on the data you want to plot, you may need to do trial and error to get these numbers to cover the range of your data.   
   j. When done adjusting colors, take a screen shot (command-shift-4) to document the palette colors and numbers to recreate later. The palette will not be saved when you close Caret or load a new spec file.   
   k. To apply to your image:   
         i. Click on D/C   
         ii. Change Page Selection to Metric Settings   
         iii. Your palette should now appear in the Palette dropdown menu.   
         iv. You may need to choose Positive only if your palette range only contains positive numbers.   

## Capture high resolution pictures
Once you are happy with the settings above:
1. go to File
1. Capture image of window
1. Check "Popup Dialogue to Adjust Captured Image Size"
1. Check "Save to File"
1. Click on "Name..."
1. Navigate to folder where you want to save the image and name it. Choose Save to close window.
1. Click on "Capture"
1. When the image size box appears, change resolution to 300 Pixels/inch and choose OK.
1. File should be saved in the folder you specified.
