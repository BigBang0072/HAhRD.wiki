It has been a very exciting journey to be a part of GSOC-2018, working for CERN on my favorite subjects  
Convolutional Neural Networks and Event Reconstruction in Particle Physics.  
The main goal of this project was to develop a software pipeline for the full Event Reconstruction Task,  
which could be easily used as another tool by Physicist for this task.  

This task was divided into smaller modules to help the overall development process. They included:

## Interpolation Module: 
The main aim of this module was to provide the functionality for the interpolation of events/"hit-image" from the Hexagonal Geometry of the CMS detector to a square grid compatible which any deep learning framework.
This was covered in the following two pull requests:  
1. https://github.com/grasseau/HAhRD/pull/1  
2. https://github.com/grasseau/HAhRD/pull/2  
3. https://github.com/grasseau/HAhRD/pull/3  
4. https://github.com/grasseau/HAhRD/pull/4  

As you can see a lot of pull request was made for this first module since this module was very critical for any good results from the Learning/CNN Modules.

2. CNN Module: Now, after our "image" of the events from the detector was ready for Input to the Deep Learning Pipeline, development of CNN Modules was necessary. For this task, Tesnsorflow was chosen as the deep learning framework for all the further development. Since we were planning for the muti-GPU training platform, hence the development was based on the following strategy:
a. Having a common copy of the parameters on the CPU which will act as a parameter server.
b.Then making a copy of the same model with the parameters shared, on all the GPUs, making the forward pass followed by backpropagation, and then finally taking the average gradient from all GPUs and updating the parameter on the CPU.
This was inspired from the model described on Tensorflow website https://www.tensorflow.org/tutorials/images/deep_cnn

We didn't go for distributed Tensorflow since we had Nvidia V100 GPUs, which could easily fit considerably large models on the same GPU. But this could be added later.

This module included the following works.
a. development of general 2D convolution, max-pooling layers (with the support for parameter sharing) and other more advanced layers like Residual and Inception Modules.
b.Since our detector images were 3D, a 3D counterpart of all the layers was also developed.
c.Using tf.data API for all our Input Pipeline, which reduced the IO latency by a huge factor(around 13 times). Still, a lot of optimization is left in this space in terms of IO performance.

3.Visualization Module: This included the visualization of the 3D input data and an addition of the training summaries and histograms to the tensorboard to keep track of learning. Later, Saliency Maps were also included in this module for visualizing the Learning Process in CNN.

Both the above Modules were coved in the following Pull Request (with the exception of the Saliency Map, which was covered in later pull request).
https://github.com/grasseau/HAhRD/pull/6

Also, later optimization was made to the slow performing IO-Pipeline, using the tips from the tensorflow website on the IO optimization process.
This is covered in the following pull request.
https://github.com/grasseau/HAhRD/pull/8

Finally, after testing on the smaller dataset and with a lot of iteration on trying on different CNN architecture, we went on for full-scale training on the dataset containing ~400,000 training images and ~20000 images for validation purpose. The final interface simplification of the overall Repository was made in this pull request:
https://github.com/grasseau/HAhRD/pull/9