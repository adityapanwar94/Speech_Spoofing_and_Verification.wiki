# Theory

## CTC	
Connectionist Temporal Classification is an objective function that allows an RNN to be trained for sequence transcription tasks without requiring any prior alignment between the input and target sequences.

## Dense Prediction
Before starting with dilated convolution neural network one must know what dense prediction is. Consider an example of an image, we give label to each and every pixel of the image and this is called dense prediction. In speech these pixel are MFCC features, so every feature is labeled to some or the other alphabet(or space or a blank) and this is called dense prediction.

## Dilated Convolution
Convolution can be thought of as a process of feature extraction or even down sampling. Normal convolution cannot be used for dense prediction and the solution to this problem is dilated convolution. It is a rectangular prism of convolutional layers, with no pooling or subsampling. 

## LSTM
LSTM stands for long short-term memory. It is a type of recurrent neural network which is used to process sequence. Imagine the graph of a particular stock, lets consider the graph of its value change of past 5 years. We sample this graph and we get a sequence of numbers. We can train our LSTM based model for this data as 1st sample will be the input and 2nd sample will be the output then 2nd will be the input and so on till the last sample. At the end after the when the model is done training, when we give the last sample as input it will kind of predict the future of the stock price, this is why LSTM is useful. Speech is basically a sequence of numbers. In normal RNN the problem of vanishing/exploding weights is present which is removed completely by LSTM RNN. LSTM works of the basics of gates, it has input, output and forget gates which allows precise control over the weights while training to remove the drawbacks of normal RNN explained above. To know more about LSTM [Click Here](http://colah.github.io/posts/2015-08-Understanding-LSTMs/). To know more on how to go about implementing LSTM in tensorflow [Click Here](https://medium.com/towards-data-science/lstm-by-example-using-tensorflow-feb0c1968537)