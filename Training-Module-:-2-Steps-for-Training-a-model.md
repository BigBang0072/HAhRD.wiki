## Step 1: Defining the Model
Before running any training, we have to define the model architecture (obviously !, unless we want to use a pre-written model, in that case, jump directly to Step 2). For defining the model we have to use the special layers (both CNN and RNN) defined in CNN_Module. Read the full documentation for that purpose [here for CNN Module](https://github.com/BigBang0072/HAhRD/blob/master/GSOC18/Documentation/CNN%20Module%20Creation%20Guide.pdf) and
[here for RNN/LSTM Module](https://github.com/BigBang0072/HAhRD/blob/master/GSOC18/Documentation/RNN%2CLSTM%20Model%20Creation%20Guide.pdf).

1. **For using just the CNN layers in architecture:**  
One has to define the following important functions.
    * calculate_model_accuracy
    * calculate_total_loss
    * model_xyz
2. **For using the RNN layers in architecture:**  
One has to define the following important functions.
    * calculate_model_accuracy
    * calculate_total_loss
    * _conv2d_function_handle
    * model_xyz

This is the overall gist for defining the model and getting ready for training.

## Step 2: Starting the training
Once the model architecture is defined, we have to configure the **training_manager.py** script for training. More information for the configuration of the training_manager could be found [here: Training Manager Configuration](https://github.com/BigBang0072/HAhRD/blob/master/GSOC18/Documentation/Training%20Manager_%20Configuration.pdf).

Once the script is configured we are ready for launching the training. First, we have to navigate here:  
`cd HAhRD/GSOC18/`  

Now we can launch the training as follows:  
`python training_manager.py --mode=train --dataset_directory=path_to_the_dataset_directory`  
In the dataset directory argument just give the path of the folder and not the dataset name (the dataset name pattern is configured in the training_manager).

This will initiate the training and save the following things in the current directory:
1. tensorboard training graph  
2. tensorboard validation graph  
3. checkpoints (for resuming the training later)  
4. timeline (chrome trace for seeing the computation)

You can check out these files here:  
`cd HAhRD/GSOC18/tmp/hgcal/run_number` you have to give the run number as configured in training_manager.

If you want to see the tensorboard visualization of the training session run:  
`tensorboard --logdir=HAhRD/GSOC18/tmp/hgcal/run_number/` i.e give the path to the run folder.

## Step 3: (Optional) Making Inference
Now after the training is done, we could see the accuracy of the model and make **save the necessary files for the
visualization.**

For doing so first navigate to the same directory here:  
`cd HAhRD/GSOC18/` 

Now we can launch the inference by:  
`python training_manager.py --mode=infer --dataset_directory=path_of_dataset_direcotry`

This will print out the accuracy of the model on both the training and validation dataset.  
Additionally, it will also save the label and prediction of the model for visualization in the same **tmp/hgcal/run_number** directory. You could navigate to this directory by:  
`cd HAhRD/GSOC18/tmp/hgcal/run_number/results`

## Step 4: Result Visualization
Now, after training, we need to make the visualization of the training statistics along with the input and other special visualization. For doing so,

First, navigate the same directory:  
`cd HAhRD/GSOC18/` 

Then we could one by one see all the visualizations:
1. **Prediction Visualization:**  
This will include the training statistics like the error histogram, profile histogram, and prediction-label histograms.

    We can visualize this by:  
    `python training_manager.py --mode=pred_viz`

2. **Visualizing the Saliency/Gradient map:**  
This will give additional insight into the training process by giving the sense of what the Deep Learning model is watching to make predictions. But first we have to generate this map by calling this:  
`python training_manager.py --mode=map_gen` 
 
    After this, we could visualize this map by:  
    `python training_manager --mode=map_viz`  
    This will plot first the layer-wise gradient profile, then the visualization of the saliency map.
    Enjoy the view with this insight then !!


That's all the functionality available right now in the Software Pipeline.



