# Mapping

We need a way to map the source features to target features. This is done using RNNs.

## RNNs
Recurrent Neural Network is basically a neural network that can be used when your data is treated as a sequence, where the particular order of the data-points matter. More importantly, this sequence can be of arbitrary length.
Read more [here](https://medium.com/@erikhallstrm/hello-world-rnn-83cd7105b767).

## Finding Weights
Now, we have generated both source and target feature vectors. The process of finding the weights is called Mapping. For this, we created a RNN with 2 Hidden Layers using [pyrenn](https://pyrenn.readthedocs.io/en/latest/). We use the CreateNN() function to create a neural network. We use train_LM() function to train the created neural network. We save it using saveNN() function to save it to a .csv file. The documentation is relatively simple to read and use. This method of training is relatively very simple as there is not much control over which algorithm we can use and many other background settings.

### Implementation

#### Normalising Before Training

    norm = min(len(sourcemcepvectors), len(targetmcepvectors))
    transsourcemcepvectorsmod = np.transpose(sourcemcepvectors[0:norm])
    transtargetmcepvectorsmod = np.transpose(targetmcepvectors[0:norm])

#### Training & Storing

    net = pyrenn.CreateNN([order+1, order+5, order+5, order+1])
    net = pyrenn.train_LM(transsourcemcepvectorsmod, transtargetmcepvectorsmod, net, k_max=100, verbose=True, E_stop=5)
    pyrenn.saveNN(net, 'pyrennweights_2.csv')

## Converting Features

Now, in the mapping process, we first obtain features of the input file using the same process explained above. Then, we load our previously trained neural network using loadNN() function. Then we apply the NNout() function with input features as argument to get the new MCEP features.

### Implementation
    net = pyrenn.loadNN('pyrennweights_2.csv')
    mgc = pyrenn.NNOut(sourcemcepvectors.transpose(), net).transpose()

## Other Approaches

### Keras Model
An RNN model with keras can be built. It is a Sequential model with 2 Hidden Layers and One Time Distributed Dense Output Layer. This framework was suggested in the following [paper](http://www.inesc-id.pt/pt/indicadores/Ficheiros/11103.pdf).

### Sequence to Sequence Models
If one wishes not to perform DTW to non time aligned data, sequence to sequence models with attention mechanism is a good alternative. Please continue [here](http://www.inesc-id.pt/pt/indicadores/Ficheiros/11103.pdf)

## Issues
1. NN Architecture: Deciding the Neural Network Architecture was a challenge. We had to score various architectures before settling for 2 Hidden Layers.
2. Keras models were hard to build and debug since the input dimensions need to be satisfying certain requirements. It was solved by using efficient numpy functions like [reshape](https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.reshape.html)

