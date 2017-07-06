# Step By Step Tutorial

It is highly recommended that one must keep referring the [code](https://github.com/eYSIP-2017/eYSIP-2017_Speech_Spoofing_and_Verification/tree/master/Speech_to_text) while going through the steps to understand the steps properly and efficiently.

## Creating Dataset

So we cant just feed a speech file (.wav file) to our neural network and expect an output as text. Basically, the idea is to convert the wav files into numbers and also the we have to map texts into numbers. A separate stand-alone script has been written in order to create the dataset but the script can be integrated with the model script. Creating the data set means generating tensors to feed inputs and also creating label tensor for training. First we will see how the input tensor is created. 

### Speech Features
Python library "soundfile" is used to read wav files from the given directory, `sf.read(dir)` function is used where dir is the directory. For MFCC features, "python_speech_features" library is used which has the mfcc() function. We can follow a process similar to the one done [here](https://github.com/eYSIP-2017/eYSIP-2017_Speech_Spoofing_and_Verification/wiki/Feature-Extraction-for-Speaker-Recognition). So we go on appending these features inside a matrix. 

### Input Shapes
The input tensor is a 3D shaped tensor, (num_examples, time_step, mfcc_features). num_example will be the number of wav files that has been converted. time_step varies for every example depending upon the duration of the wav file. mfcc_features is the number of features that was extracted, usually its 13. Thus, at last we will have a 3D tensor to feed as input the shape will usually be (None, None, 13). Now we will see how the label dataset is created.

### Label Dataset
The generated input dataset should correspond to a label dataset in order to train our network. The corresponding transcripts for each wav file is opened inside python using the inbuilt `open()` function and for every line, the alphabets are converted into numbers. Space will be 0, 'a' will be 1 and so on. For this model, capital letters and special characters are ignored. So even in this case we get a 3D tensor with exactly the same num_examples as that of input tensor.

## Creating Model and Training
First we initialise three placeholders for input, targets and sequence length. These will be required by the functions we will use. The target will be a sparse_placeholder. We define all the shapes that will be required by the convolution functions. Shapes means the filter size, and the number of inputs and outputs of the filter. We then build the model using TensorFlow’s `tf.nn.conv1d()` and `tf.nn.convolution()` functions. `tf.nn.convolution()` function gives us a more low level user capability to give the dilation rates as well. After passing inputs in convolution layer we get the output. This output is given in the `tf.nn.ctc_loss()` to calculate the loss and cost. To reduce this cost we use adam optimiser by using `tf.train.AdamOptimizer()`. Finally to decode the CTC output we use `tf.nn.ctc_greedy_decoder()` which gives the decoded output by removing the blanks and repeated alphabets predicted. This model is made in reference to the [wavenet speech to text model](https://github.com/buriburisuri/speech-to-text-wavenet) where they have used sugartensor.

## Testing and Evaluating the Model 
Now that our model is ready, we only have to feed in data. Note that before feeding the input tensor we first pad it with zeros and make all the mfcc features of one maximum length. Then we normalise it by taking the mean of the whole matrix then subtracting the mean by every element and dividing it by standard deviation. Now that the pre-processing is done, we feed this into the model as follows.
Feeding the input and label tensor is done by running a session in TensorFlow. Running a session with inputs and targets takes care of training the model as well. The whole dataset is given in batches which is some pre initialised value (batch_size). In our case the dataset had around 44,000 examples and the batch size was 150 which means only 150 examples will be fed into the model at a time then the next 150 and so on until it reaches the end. After its completed with all the examples, the examples are randomised(swapped in random order) and the whole process is repeated again, this is called as epochs. We can take any number of epochs depending upon the model and cost to which it reduces. The cost and label error rate(ler) is printed at every epoch to check how the model has been doing well.

## Saving and Loading the Trained Model
Now we will have to save the model once everything is working fine. Saving models in TensorFlow is pretty easy, first we make a saver object as `saver=tf.train.Saver()`. We use `saver.save(your_session, 'path/to/save/model')` to save the model at the given location.
After the model is saved, for loading we make the same saver object and then we use `tf.train.import_meta_graph()` to load the meta graph i.e. our graph is loaded now we will have to restore all the value of trained weights. We do this by using `restore()` function in TensorFlow. Refer the code to understand the working of these functions properly. Once the session is restored you can run the session with new input data and predict the output for the same.
