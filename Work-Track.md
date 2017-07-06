# Work Track

22/5/17

+ Allotment of Projects.

23/5/17

+ Meeting with mentors. Goals Discussed.
+ Basic Readings Started.

24/5/17

+ Document created after a literature survey.
+ Low Pass filter designed and Python Scipy, Numpy & Matplotlib functions familiarised.

25/5/17

+ Readings on Spectral Subtraction Method.
+ Band Pass Filter for Speech Signals designed and Uploaded to GitHub.

26/5/17

+ Implementation of Spectral Subtraction method.
+ All errors were corrected. Some tuning was made to adapt it to specific SNRs.

27/5/17

+ Survey to select best feature extraction method.
+ Learning About MFCC Method of Feature Extraction.
+ Improving the Noise Removal System.

29/5/17

+ Started readings on Hidden Markov Models.
+ Wrote a small program that gets the feature vectors, given an audio file using librosa package.
+ Started looking into LSTM recurrent neural networks which has to be used for speech to text.

30/5/17

+ Readings on HMM Algorithms & Implementations:
  1. Forward - Backward Algorithm.
  2. Baum - Welch Algorithm.
+ Looked into the implementation methods of LSTM in python(pybrain/keras).
+ New library for mfcc feature extraction found(python_speech_features).

31/5/17

+ Started implementation of HMM Algorithms.
+ Currently Making Forward Algorithm to compute Probability of Observation given a trained model.
+ Challenge: Scaling of forward parameter alpha, which will become numerically insignificant when observation is long.

1/6/17

+ Formulated Problem statement clearly.
+ Understood Vector Quantisation and Classification, given a model.
+ Made a simple Workflow chart.
+ Implementing the Mathematical Structure of a Hidden Markov Model in Python and maintaining consistency.

2/6/17

+ Understood the Working of K-Means algorithm and tested it on various data sets. Currently using the K-Means class from scikit-learn package.
+ LBG method is also considered to implement clustering.
+ Organised the coding a little bit. Created separate classes and Python files for various parts of the program.
+ Implemented the Classification Program using Forward Algorithm and Vector Quantisation.

3/6/17
+ Started Work on Training Algorithms. Experimenting with various methods including:
  1. Forward Backward.
  2. hmmlearn Package.

5/6/17
+ Continued work on Forward Backward Algorithm.
+ Implemented Scaling and Improved Modularity of overall code.
+ Working on Interfacing Training and Classifier Programs.
+ Started learning about tensorflow.

6/6/17
+ Project Presentations...

7/6/17
+ Going through some sample LSTM and CTC code(reference) on TensorFlow.

8/6/17 - 10/6/17
+ Worked on HMM Training.
+ Obtained ELSDSR Dataset for Speaker Identification.
+ Trying to use hmmlearn library. If it doesn't work, have to use HMM Forward Backward Implementation.
+ Obtained a little improvement on training and testing.
+ Obtaining new data sets.
+ Found a few bugs in the code. Found out how to tune a few parameters like Number of States, Number of Clusters etc...

12/6/17 - 13/6/17
+ Trained HMM for 3 speakers and obtained close to 100% accuracy. Number of States = 8 and Number of Clusters = 1024.
+ Trying to obtain more data so that the probability margins are not very close.
+ Looking at other options like GMMs to improve performance.

14/6/17
+ Incorporated Gaussian Mixture Models to the existing HMM framework.
+ Results improved drastically with 100%.
+ identification for 10 speakers.
+ Models have been built for 10 speakers (5 Female and 5 Male).

15/6/17
+ Minor improvements and changes to the GMM-HMM Code. On ELSDSR Dataset, the parameters used were:
  1. Number of states of HMM -> 3.
  2. Number of Gaussian Mixtures per state -> 128.
+ Training Data -> approx. 100 seconds per person.
+ Library used -> hmmlearn.
+ Wrote descriptions and comments to code and uploaded to GitHub.

16/6/17 - 17/6/17
+ Started Literature Survey on Speech Spoofing.
+ Reading on Voice Conversion (VC) Systems and Text-to-Speech (TTS) Systems.
+ Deciding on the methods: ANNs or GMMs or DNNs.

19/6/17
+ Started the basic ground work for the Python Program.
+ Debugging Multiple Layers in Speech to text Conversion.

20/6/17
+ Learning about SPTK Toolkit, TensorFlow and LSTM-RNNs.

21/6/17
+ Started Implementing the Speech Spoofing Training Program.
+ Reading on various implementation options for feature extraction, DTW and NNs.

22/6/17
+ Feature Extraction for Spoofing.
+ Found more material on Voice Conversion.

23/6/17 - 24/6/17
+ Started work on Neural Network for Mapping MCEP Features.
+ Working on MLSA Filter from SPTK Toolkit.

26/6/17 - 27/6/17
+ MLSA Filter did not work as expected. Produces noise.
+ Built a primitive speech reconstructor by back tracking the procedure used to obtain features. The synthesised speech sounds robotic.
+ Started implementing Keras Neural Network.
+ Made Poster for Project Demonstration.
+ Started work on Tutorial & Documentation.

28/6/17 - 29/6/17
+ Made Voice Conversion Program using pyrenn.
+ Debugged VC System.

30/6/17
+ Project Demonstration.

1/7/17 - 6/7/17
+ Tutorials, Documentation & Report Making.
+ Updated GitHub Codes & Readme Files.

7/7/17
+ End of Internship.