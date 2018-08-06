##  Task 1: Interpolation Coefficient Generation
To interpolate the (energy) hits in HGCAL detector, which has a hexagonal geometry of cells to the simple square
geometry (grid of square cells) so that it could be adapted by any deep learning framework, we need to find the 
interpolation/mapping coefficient from the Hexagonal Geometry of Cell to Square Grid Geometry of the cells.

To perform this task, first of all, navigate to the project folder:  
`cd HAhRD/GSOC18/GeometryUtilities-master/interpolation/`  

Then call the **main.py** script with the following command line argument to start interpolation:  
`python main.py --mode=coef_gen --input_geometry=location_of_file --edge_length=0.7`  

The meaning of the arguments are:
1. **mode**: for specifying if we are generating coef or not
2. **input_geometry**: the location of the geometry file
3. **edge_length**: the edge length of the square cells in the square grid interpolation

After the completion, it will save the interpolation coefficient of each layer of the detector (currently 40) in the same directory. Check the files at:  
`cd HAhRD/GSOC18/GeometryUtilities-master/interpolation/sq_cells_data`

## Task 2: Hit-Image Generation from event file for Training
Now, after we have completed the calculation of the interpolation coefficients we can use them to make the interpolation of energy-hits on the hexagonal geometry of detector to the square grid for further Training Pipeline.

To perform this task again first navigate to this folder:  
`cd HAhRD/GSOC18/GeometryUtilities-master/interpolation/`

Now we could start the dataset generation process again from the **main.py** script in the following way:  
`python main.py --mode=dataset_gen   
                --data_file=location_of_event_root_file 
                --data_file_no=a_unique_number  
                --event_start_no=0  
                --event_stride=upto_end`

The meaning of the arguments are:  
1. **mode**: to specify that we are in dataset_generation mode  
2. **data_file**: the location of the event root file  
3. **data_file_no**: a unique number to label the dataset. Preferably the number on the event_file  
4. **event_start_no**: the event in the file from where we want to start. Useful when the file is big and we have to process in batches.  
5. **event_stride**: the number of events from the event_start_no we will process. Also, we could give upto_end to interpolate till the end of the event file.

The interpolation takes a while, you might want to grab a mug of coffee. After the completion of the interpolation, the dataset will be saved in the same directory. You could check them here at:  
`cd HAhRD/GSOC18/GeometryUtilities-master/interpolation/image_data`

After completion of these two tasks, you are ready for training the Machine Learning Model.  
Happy Training !!



