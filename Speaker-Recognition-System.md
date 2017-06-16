Speaker Recognition System

STATUS : 100% Recognition for 10 speakers from ELSDSR Dataset.

This systems will be used to detect a speaker from a set of already trained speakers.

STEPS:

1. Feature Extraction : Using MFCC (Mel Frequency Ceptral Coeffecients
2. Vector Quantization : Using K-Means Clustering Algorithm.
3. Model Building : Hidden Markov Model or Combined GMM-HMM.
4. Classification : Forward Algorithm.
5. Evaluation.

MFCC:

Speech is a 1D time signal. Speech as such does not provide much valuable information for further processing. So, some features of speech need to be selected so that results are good.
MFCC is a method of feature extraction which models the way humans perceive the world. We are more sensitive to certain frequencies and less sensitive to certain other. MFCC takes that into account and generates a feature vector which will be used to train the Model.

Vector Quantisation:

The input to a HMM is of the form of observations which are a predefined set of Codewords. Whereas the output from MFCC is a set of real valued vectors. We need a mechanism to map this onto a discrete Codebook. So, we make use of some type of a Clustering Algorithm. We use K-Means clustering for this purpose as it has been proven to give good results.

Gaussian Mixture Models:
Instead of using K-Means to perform VQ, another viable to option is to use GMMs which create a mixture of Gaussian PDFs which are combined to model the input data more efficiently. Results showed GMM-HMM giving a much better accuracy than VQ-HMM based system. On the ELSDSR dataset, GMM-HMM gave 100% accuracy for 10 speakers whereas VQ-HMM gave around 85% accuracy for just 5 speakers.

Hidden Markov Model:

One Model is built per speaker. It is trained using Baum Welch Algorithm. It is an Expectation Maximisation (E-M)
Algorithm where the Estimation (E Step) is done using Forward Backward Algorithm. Parameters such as          lambda = (A,B,C) will be trained if this algorithm is used.

Classification:
When new data is available it is classified by applying Forward Algorithm to all the models and selecting the one with highest probability. There could be a threshold probability which decides if the input voice is new. If voice is new, we go to Step 3. 

Evaluation:

This program is used to evaluate a given model based on various parameters. This is done in order to find the
right values for certain parameters such as Number of States.

References:

http://www.wcsit.org/pub/2012/vol.2.no.6/Text-Independent%20Speaker%20Identification%20Using%20Hidden%20Markov%20Model.pdf
http://www.wcsit.org/pub/2012/vol.2.no.6/Text-Independent%20Speaker%20Identification%20Using%20Hidden%20Markov%20Model.pdf