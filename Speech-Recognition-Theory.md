# Theory

## CTC	
Connectionist Temporal Classification is an objective function that allows an RNN to be trained for sequence transcription tasks without requiring any prior alignment between the input and target sequences.

## Dense Prediction
Before starting with dilated convolution neural network one must know what dense prediction is. Consider an example of an image, we give label to each and every pixel of the image and this is called dense prediction. In speech these pixel are MFCC features, so every feature is labeled to some or the other alphabet(or space or a blank) and this is called dense prediction.

## Dilated Convolution
Convolution can be thought of as a process of feature extraction or even down sampling. Normal convolution cannot be used for dense prediction and the solution to this problem is dilated convolution. It is a rectangular prism of convolutional layers, with no pooling or subsampling. 

# Issues

1. The model is made in TensorFlow with reference to the wavenet model which was built on top of sugartensor (it is a high level library based on TensorFlow). When we trained it, the cost came down to around 34.6 which still is required to made less but the improvement is remarkable. To reduce the cost we only need to provide it with more data. Remember we are training it with 44k samples only and thats too less as compared to what wavenet model was trained on (around 2 lakh samples). So hopefully if you ever got access to a big dataset it will work. Because in VCTK dataset theres only 44k samples out of which only like 400 samples are "unique"(different sentences) and remaining its all repeated in different voice by different people.
2. Input Dimensions: Some functions need input arrays that are 2 Dimensions while others need data that is 3 Dimensions or a List of 2D Arrays. So, we have to take utmost care when converting and take full advantage of numpy documentation[]. It saves the trouble of loss of data in conversion. So, a modular approach is needed where each segment is tested separately and all variables’ shapes are verified every step using shape() method [].

# LSTM-RNN Based Speech Recognition System

First model tried for speech to text was LSTM based model with CTC as loss function, the model was created and it was training fine with only one example. For this we made a model with only one LSTM layer of 50 cells with an initial learning rate of 0.01. The problem came when the examples were increased and then it was giving random outputs. To overcome this issue we stacked more LSTM layers and now the model had 12 layers with 80 cells in each layer. Several customisations were made in the model for different number of layers and cells but the cost used to get saturated at some point (around 200) which is not desirable. Later on it was found that the problem is not providing enough data as the data had 44000 samples but only around 400 unique sentences along with different speakers to make it 44000. So we found a pre-trained dilated convolution based model (wavenet) which was built using sugartensor. They trained the model with 204,000 samples. The same model was also implemented in TensorFlow to check how it performs by training with our 44000 samples, turns out it trained better than LSTM based model but then results are still not too accurate. 