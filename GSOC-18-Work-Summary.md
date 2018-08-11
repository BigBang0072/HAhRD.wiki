## Introduction
It has been a very exciting journey to be a part of GSOC-2018, working under the umbrella organization of CERN on [HAhRD](https://github.com/grasseau/HAhRD) (High-Performance Algorithm for High Resolution Detector) project run by LLR (Leprince-Ringuet Laboratory) under the CMS collaboration, on my favorite subjects Convolutional Neural Networks and Event Reconstruction in Particle Physics. I would like to give a vote of thanks to my mentors for guiding me through the project, without whose contribution none of this would have been possible. I would also like to thank my parents for everything they have done for me.  
The main goal of this project was to develop a software pipeline for the full Event Reconstruction Task,
which could be easily used as another tool by Physicist for this task.

## Making Test Training Run
One could make a small training run on current development. For this we have added the sample detector data to the repository and the code is already set up to run the training. Please follow these steps for starting the training.  
1. Clone the **official** HAhRD repository here by doing git clone:  
`git clone https://github.com/grasseau/HAhRD.git`  
2. Then install **tensorflow with version==1.8** (gpu version preferred but not mandatory)
3. Also, **python==2.7.x** is required.
4. Then install the **requirements.txt** in the official HAhRD repository in **HAhRD/GSOC18/** directory. 
5. Finally, go the **HAhRD/GSOC18/** directory.
6. Use the following command to run the training:  
`python training_manager.py --mode=train`

*Note:* The requirement mentioned above is just for running the training. It is not sufficient for running the interpolation module. Also, all the development are tested on a Linux machine, some features may be problematic for Windows user like the directory structure.


## Commit Summary
The full commit summary can be seen here on the final pull request in HAhRD repository:
1. https://github.com/grasseau/HAhRD/pull/10/commits

## Experience Log
In this log, I have tried to compile all the difficulties and the challenges faced during the coding
phase and all the solution and workaround I found.
Hope you will like it.
[Experience Log](https://github.com/BigBang0072/HAhRD/blob/master/GSOC18/Documentation/Problems%2CFaliure%20and%20Solutions_A%20Log.pdf)

***

This task was divided into smaller modules to help the overall development process. You could see the overall development and the File Organization in the following documentation:  
[File Organization](https://github.com/BigBang0072/HAhRD/blob/master/GSOC18/Documentation/File%20Organization.pdf)

## 1. Interpolation Module
#### Code
The main aim of this module was to provide the functionality for the interpolation of events/"hit-image" from the Hexagonal Geometry of the CMS detector to a square grid compatible which any deep learning framework.
This was covered in the following two pull requests:  
1. https://github.com/grasseau/HAhRD/pull/1  
2. https://github.com/grasseau/HAhRD/pull/2  
3. https://github.com/grasseau/HAhRD/pull/3  
4. https://github.com/grasseau/HAhRD/pull/4  

As you can see a lot of pull request was made for this first module since this module was very critical for any good results from the later Learning/CNN Modules.

#### Documentation
A quick start guide is present here for using the Interpolation Module:
[Interpolation Quick Start Guide](https://github.com/BigBang0072/HAhRD/wiki/Interpolation-Module)

***
***

## 2. CNN Module
#### Module Information
Now, after our "image" of the events from the detector was ready for Input to the Deep Learning Pipeline, development of CNN Modules was necessary.  
For this task, Tesnsorflow was chosen as the deep learning framework for all the further development. Since we were planning for the muti-GPU training platform, hence the development was based on the following strategy:  
1. Having a common copy of the parameters on the CPU which will act as a parameter server.  
2. Then making a copy of the same model with the parameters shared, on all the GPUs, making the forward pass followed by backpropagation, and then finally taking the average gradient from all GPUs and updating the parameter on the CPU.  
This was inspired from the model described on Tensorflow website https://www.tensorflow.org/tutorials/images/deep_cnn

We didn't go for distributed Tensorflow since we had Nvidia V100 GPUs, which could easily fit considerably large models on the same GPU. But this could be added later.

This module included the following works.  
1. development of general 2D convolution, max-pooling layers (with the support for parameter sharing) and other more advanced layers like Residual and Inception Modules.  
2. Since our detector images were 3D, a 3D counterpart of all the layers was also developed.  
3. Using tf.data API for all our Input Pipeline, which reduced the IO latency by a huge factor(around 13 times). Still, a lot of optimization is left in this space in terms of IO performance.  

#### Code
The development of this module is covered in the following pull request.
1. https://github.com/grasseau/HAhRD/pull/6

#### Documentation
Here is the Quick Start guide for starting the training.  
[CNN Module Quick Start Guide](https://github.com/BigBang0072/HAhRD/wiki/Training-Module-:-2-Steps-for-Training-a-model)  

Now, for developing the full CNN model, follow the Guide here:
[CNN Model Creation Guide](https://github.com/BigBang0072/HAhRD/blob/master/GSOC18/Documentation/CNN%20Module%20Creation%20Guide.pdf)



***
***
## 3. Visualization Module
#### Code
This included the visualization of the 3D input data and an addition of the training summaries and histograms to the tensorboard to keep track of learning. Later, Saliency Maps were also included in this module for visualizing the Learning Process in CNN.
The development of this module is covered in the following pull requests 
1. https://github.com/grasseau/HAhRD/pull/6
2. https://github.com/grasseau/HAhRD/pull/8

***
***
## 4. IO Optimization
#### Code
Also, later optimization was made to the slow performing IO-Pipeline, using the tips from the tensorflow website on the IO optimization process.
This is covered in the following pull request.  
1.https://github.com/grasseau/HAhRD/pull/8

***
***
## 5. Training and Interface Cleaning
#### Code
Finally, after testing on the smaller dataset and with a lot of iteration on trying on different CNN architecture, we went on for full-scale training on the dataset containing ~400,000 training images and ~20000 images for validation purpose. The final interface simplification of the overall Repository was made in this pull request:  
1. https://github.com/grasseau/HAhRD/pull/9
#### Documentation
The documentation for using the Current Training Manager Interface is here:
[Training Manager Configuration Guide](https://github.com/BigBang0072/HAhRD/blob/master/GSOC18/Documentation/Training%20Manager_%20Configuration.pdf)

***
***
## 6. RNN/LSTM Module
#### Code
The shower jets of the particle in the detector can be seen as a time evolution of trajectory. This module was added to capture this time-information in the shower jets in the detector image. 

This is added in the following pull request:
1. https://github.com/grasseau/HAhRD/pull/10

#### Documentation
You can find the guide to make an RNN model in current framework using the following documentation
[RNN Model Quick Start Guide](https://github.com/BigBang0072/HAhRD/blob/master/GSOC18/Documentation/RNN%2CLSTM%20Model%20Creation%20Guide.pdf)