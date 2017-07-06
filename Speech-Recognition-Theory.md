# Theory

## CTC	
Connectionist Temporal Classification is an objective function that allows an RNN to be trained for sequence transcription tasks without requiring any prior alignment between the input and target sequences.

## Dense Prediction
Before starting with dilated convolution neural network one must know what dense prediction is. Consider an example of an image, we give label to each and every pixel of the image and this is called dense prediction. In speech these pixel are MFCC features, so every feature is labeled to some or the other alphabet(or space or a blank) and this is called dense prediction.

## Dilated Convolution
Convolution can be thought of as a process of feature extraction or even down sampling. Normal convolution cannot be used for dense prediction and the solution to this problem is dilated convolution. It is a rectangular prism of convolutional layers, with no pooling or subsampling. 

 