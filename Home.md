# Train model with BACMMAN
* ## Prerequisites
* BACMMAN (See the installation right there : https://github.com/jeanollion/bacmman/wiki/Installation)
* Linux
* A GPU 
* A Docker installed (At the bottom of the pages https://github.com/jeanollion/bacmman/wiki/Installation)
* In my tests I used a series of 110 images (named xLaminin_MDA_Enzo2_s2_t001,xLaminin_MDA_Enzo2_s2_t002 etc) `.tif` on the same file `.tif` (named z.tif) . For making a single-file .tif I wrote `tiffcp x* z.tif` in the terminal.

* ## Launch BACMMAN

1. Launch Fiji

2. Go to `Plugin > BACMMAN > BACteria in Mother Machine Analyzer`

3. Put the directory you working on in the panel `Working Directory`

* ## Import Images and create object classes

1. Right-click on panel `Dataset > New Dataset` and write the name of your dataset

2. In the `Configuration tab`, right-click on `ImportMethod > single file`

3. Right-click on `Detection Channels > Add Element` 

4. In the `Home tab`, right click on the panel `Positions` and `Import/re-link images' and import your .tif single-file

5. Go to the `Configuration tab` and right click on `Object classes > Add`, rename your object classes (in my case it's named "Cells")

* ## Setup training

1. Click on `Run > Train Neural Network`

2. Set the working directory in the `Working Directory` menu 

3. On the left panel, right-click on `Module > DistNet2DTraining`

4. Click on `Set + Load` in the right panel

5. In the panel `Extract Dataset`, right-click on `Object Classes` and put the object you've create just before (here it's 'cells')

6. right-click on `Selection` and put `NEW`

7. Open the drop-down menu `Selection` and right-click on `Parent Object Class > Viewfield`

8. Put your images in the menu `Position`

* ## Create curated data

1. Go to tab `Data Browsing`, on the right panel, right-click on `Position #0 > Create Selection > Viewfield`

2. In the panel `Selection`, right-click on the `Viewfield` selection and select `Create Parent/Child Selection > "your object classes you want to be segmented"` and name this selection. Here it will be "cells_selections"

3. Right-click on `Position #0 > Open Kymograph > your object classes`

   - #### Quick-guide for curating your objects : 
      
      - You can create selection only with these tools : `Oval, elliptical, brush and freehand-lines selections`
     
      - For creating a selection, you need to hold `Shift + Ctrl` before releasing the selection. If you have successfully made a selection, you will be able to see it in orange just after you released the selection

      - You must link the same object on each frame. To do so : select the object (with `Rectangle or Freehand selection`) on frame N and frame N+1 (the outline should be pink) and press `Ctrl + L`, a line should appear

      - You can delete a selection by selecting an object and press `Ctrl + D`

      - Full guide of shortcut can be displayed by pressing `F1`

4. Select all the segmented object with the `Rectangle selection`, then in the panel `Selections` of the `Data Browsing` tab, right-click on the empty selection you've made (here it's "cells_selections") and click on `Add objects selected on active Kymograph`

* ## Extract .h5 files

1. Go back into the `Training Tab`

2. In the panel `Extract Dataset`, right-click on `Subset` and put the selection you've made (here it's "cells_selections")

3. Give a name to the file (Don't put any extensions)

4. Click on `Extract`. A `.h5` files should have been created in your file

* ## Launch Training

1. On the left panel `Configuration`, go to `Method > Training` and put a model name

2. Go to `Dataset List`, right-click on `Dataset` and put the `.h5` files. If this works correctly, the file path should just be the name of the `.h5` file in square brackets
  
3. You can adjust parameters of the training in the `Configuration` panel

4. In the `Training` panel, click on `Start`




