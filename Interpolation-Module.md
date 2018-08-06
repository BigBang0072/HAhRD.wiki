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

After the completion, it will save the interpolation coefficient of each layer of detector (currently 40) in the same directory. Check the files at:  
`cd HAhRD/GSOC18/GeometryUtilities-master/interpolation/sq_cells_data`

## Task 2


